Let's install Etherpad Lite!

Ethepad is a Node application, which we'll use with a MariaDB database. We'll then proxy it via Apache (to take care of CCID), Varnish (to take care of caching) and Pound (to take care of ssl). We'll be forcing ssl, so only Pound will be exposed to the outside world.

We assume that you are using Debian Jessie and systemd. This requires the following dependencies:

```
apt-get install apache2 apache2-dev mariadb-server nodejs npm mod_auth_cas varnish pound
```

# Etherpad

Create a system user for etherpad:

```
sudo adduser --system --home=/opt/etherpad --group etherpad
```

Set up the database for etherpad:
```
mysql -u root -p
create database `etherpad-lite`;
grant all privileges on `etherpad-lite`.* to 'etherpad'@'localhost' identified by 'yourpassword';
ctrl-c
```

Log in as the etherpad user and set up etherpad-lite:
```
sudo -s
su etherpad -s /bin/bash
cd /opt/etherpad
git clone git://github.com/ether/etherpad-lite.git
cd etherpad-lite
npm install ep_sotauth
cp settings.json.template settings.json
emacs settings.json
```
add the database details (describe it as a mysql database) then make the following further changes in settings json:
```
"title": "CC Etherpad",
"ip": "127.0.0.1",
"requireAuthorization" : true,
"trustProxy" : true,
```

We set the ip to localhost so the instance cannot be accessed without going through the proxy.

We set requireAuthorization in order to work with ep_sotauth.

ep_sotauth requires a change to work with modern node.js:

```
ep_sotauth.js
57c57
<       var express_sid = context.client.manager.handshaken[client_id].sessionID;
---
>       var express_sid = context.client.client.request.sessionID;

```

Now follow the insturctions here for creating a startup script for your chosen init system:
[https://github.com/ether/etherpad-lite/wiki/How-to-deploy-Etherpad-Lite-as-a-service](https://github.com/ether/etherpad-lite/wiki/How-to-deploy-Etherpad-Lite-as-a-service)

Then start Etherpad Lite running and check the logs for problems.

# Apache

We'll proxy Etherpad Lite through Apache so we can use mod_auth_cas to require people to log in with CCID, and mod-proxy-add-user to make sure the login information is forwarded to Etherpad.

To install mod-proxy-add-user:

```
git clone https://github.com/aimxhaisse/mod-proxy-add-user.git
make
# Fix any make errors
DESTDIR=/usr/lib/apache2/modules/ make install
```

Don't a2enmod proxy_add_user! Instead, add the following to /etc/apache2/apache2.conf *before* the section that loads the other modules:

```
LoadModule proxy_add_user_module /usr/lib/apache2/modules/proxy_add_user.so
```

We only want to respond to requests from localhost, so change /etc/apache2/ports.conf:

```
# If you just change the port or add more ports here, you will likely also
# have to change the VirtualHost statement in
# /etc/apache2/sites-enabled/000-default.conf

Listen 127.0.0.1:8080

#<IfModule ssl_module>
#	Listen 443
#</IfModule>
#
#<IfModule mod_gnutls.c>
#	Listen 443
#</IfModule>

```

Then change /etc/apache2/sites-available/000-default.conf to set up proxying and authentication:

```
<VirtualHost *:8080>

  ServerName pad.creativecommons.org

  ProxyVia              On
  ProxyRequests         Off
  ProxyPreserveHost     On

  <Proxy *>
    Order               deny,allow
    Allow               from all
    ProxyAddUser         On
  </Proxy>

  <Location />
    ProxyPass http://127.0.0.1:9001/
    ProxyPassReverse http://127.0.0.1:9001/
  </Location>

  <IfModule mod_auth_cas.c>
    CASLoginURL           https://login.creativecommons.org/login
    CASValidateURL        https://login.creativecommons.org/serviceValidate
    #CASProxyValidateURL   https://login.creativecommons.org/proxyValidate
    CASCookiePath         /var/cache/apache2/mod_auth_cas/
    CASRootProxiedAs      https://pad.creativecommons.org
    <Location />
      AuthType CAS
      Require valid-user
      #Order deny,allow
      #Allow from all
    </Location> 
  </IfModule>

  ServerAdmin webmaster@localhost
  DocumentRoot /var/www/html

  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

Run apachectl restart and check for errors (particularly the lack of any modules this guide neglected to mention you should a2enmod).

# Varnish

Place the following in /etc/systemd/system/varnish.service:

```
[Unit]
Description=Varnish HTTP accelerator

[Service]
Type=forking
LimitNOFILE=131072
LimitMEMLOCK=82000
ExecStartPre=/usr/sbin/varnishd -C -f /etc/varnish/default.vcl
ExecStart=/usr/sbin/varnishd -a localhost:80 -T localhost:6082 -f /etc/varnish/default.vc
l -S /etc/varnish/secret -s malloc,256m
ExecReload=/usr/share/varnish/reload-vcl

[Install]
WantedBy=multi-user.target

```

And edit /etc/varnish/default.cfg to look like this:

```
#
# This is an example VCL file for Varnish.
#
# It does not do anything by default, delegating control to the
# builtin VCL. The builtin VCL is called when there is no explicit
# return statement.
#
# See the VCL chapters in the Users Guide at https://www.varnish-cache.org/docs/
# and http://varnish-cache.org/trac/wiki/VCLExamples for more examples.

# Marker to tell the VCL compiler that this VCL has been adapted to the
# new 4.0 format.
vcl 4.0;


backend etherpad {
  .host = "localhost";
  .port = "8080";
}

sub vcl_recv{
  set req.backend_hint = etherpad;
  return (pipe);
}

sub vcl_backend_response {
    # Happens after we have read the response headers from the backend.
    # 
    # Here you clean the response headers, removing silly Set-Cookie headers
    # and other mistakes your backend does.
}

sub vcl_deliver {
    # Happens when we have all the pieces we need, and are about to send the
    # response to the client.
    # 
    # You can do accounting or modifying the final object here.
}

```

Then update systemd's view of its files, and start varnish:

```
systemctl daemon-reload
service varnish start
```

# Pound

Install the cc.pem certificate in /etc/pound, then edit /etc/pound/pound.cfg to look like this (change certificate, address and other settings as required):

```
## Minimal sample pound.cfg                                                     
##                                                                              
## see pound(8) for details                                                     


######################################################################          
## global options:                                                              

User            "www-data"
Group           "www-data"
#RootJail       "/chroot/pound"                                                 

## Logging: (goes to syslog by default)                                         
##      0       no logging                                                      
##      1       normal                                                          
##      2       extended                                                        
##      3       Apache-style (common log format)                                
LogLevel        1

## check backend every X secs:                                                  
Alive           30

## use hardware-accelleration card supported by openssl(1):                     
#SSLEngine      "<hw>"                                                          

# poundctl control socket                                                       
Control "/var/run/pound/poundctl.socket"


######################################################################          
## listen, redirect and ... to:                                                 

## redirect all requests on port 8080 ("ListenHTTP") to the local webserver (see "Service" below):
ListenHTTPS
    Address 213.138.111.147
    Port    443

    Cert "/etc/pound/cc.pem"

    AddHeader "X-Forwarded-Proto: https"
    HeadRemove "X-Forwarded-Proto"
    SSLAllowClientRenegotiation     0
    SSLHonorCipherOrder 1

    Ciphers "EECDH+ECDSA+AESGCM EECDH+aRSA+AESGCM EECDH+ECDSA+SHA384 EECDH+ECDSA+SHA256 EECDH+aRSA+SHA384 EECDH+aRSA+SHA256 EECDH+aRSA+RC4 EECDH EDH+aRSA RC4 !aNULL !eNULL !LOW !3DES !MD5 !EXP !PSK !SRP !DSS !RC4"

    Disable SSLv3

    Service
        BackEnd
	    Address 127.0.0.1
	    Port 80
	End
    End
End

ListenHTTP
    Address 213.138.111.147
    Port    80
    Service
        Redirect "https://pad.creativecommons.org/"
    End
End
```

Then make sure Pound knows you are serious about running it by editing /etc/default/pound , then start pound:

```
service pound start
```

# Using Etherpad Lite

Now you should be able to go to the server running Etherpad Lite in a web browser and be redirected to login.creativecommons.org for authentication. After authentication you should be able to access Etherpad Lite.