We use the salt [Salt](http://saltstack.com/) system to configure our servers.

A quick introduction to Salt can be found here:

http://docs.saltstack.com/en/latest/topics/tutorials/walkthrough.html

The comprehensive tutorials are here:

http://docs.saltstack.com/en/latest/topics/tutorials/index.html

# The Salt Master

The salt master is `salt.creativecommons.org`

You need root permission to run salt tools or change the configuration files.

## Configuration Files

Salt configuration files go in /srv/salt/ on the Salt Master.

### Users

Users are described using files in /srv/salt/user .

To create a new user, copy another user file and change:
* The user and group ID numbers. Set these one higher than the highest existing highest user/group (e.g. if the highest user/group number is currently 1016, set the new user's ones to 1017).
* The encrypted password.
* The ssh key value. This is the user's public key, e.g. cat ~/.ssh/id_rsa.pub

### Software

Software packages such as the web and ssh daemons have their own .sls files in /srv/salt/ .

They may also have additional config files in /srv/salt that are to be copied onto machines that support them by Salt.

### Machines

Machines are described in /srv/salt/top.sls .

The '*' entry adds admin users and standard software to every machine.

Machine entries list the additional users and software packages that should be installed on that particular machine.

## Applying Changes

Always perform a dry run before actually changing anything. `test=True` is your friend.

e.g.:

    salt '*' state.highstate test=True

### Single Machine

    salt '<machinename>.*' state.highstate

#### All Machines

    salt '*' state hightstate

# Salt Minions

You can list the minions from the master by running:

    salt-key -L

## Salt Minion Setup

### First, On The Minion

    sudo apt-get install salt-minion
    sudo nano /etc/salt
    # In nano, edit the file to point to ${ADD_MACHINE_NAME_HERE} as master, then save and quit.
    service salt-minion restart

## Then, On The Master

List all the available salt keys:

    sudo salt-key -L

Make sure we're adding the right minion:

    salt-key -f <minion-id>

Then accept that key:

    sudo salt-key -a <minion-id>

If you have several minions to add and all the keys look good, use:

    sudo salt-key -A

But remember that this will add all pending keys, so do make sure that all the keys look good before doing this.

## Making Sure Minions Are Running

When you add new minions, or if you want to check the state of all minions quickly, just run:

    salt '*' test.ping

# Upgrading Salt

If it is decided that we should upgrade to a new version of Salt, the following commands should be run on the Salt Master:

    sudo apt-get update
    sudo apt-get install salt-master
    
    salt '*' cmd.run "apt-get update"
    sudo salt '*' pkg.install salt-minion
    sudo salt '*' service.restart salt-minion
    sudo salt '*' test.version```
