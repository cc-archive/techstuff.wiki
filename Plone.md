Installing Plone
================

There aren't any Debian packages. So we install using the unified installer.

Download:

https://plone.org/products/plone/releases/4.3.6

And install for development:

http://docs.plone.org/manage/installing/installation.html#installing-plone-using-the-unified-unix-installer

Or for release:

http://docs.plone.org/manage/deploying/index.html

To Create A Dexterity Project
=============================

    cd src
    ../bin/zopeskel dexterity example.conference

Make sure you don't choose Grok, it's not there:

    Grok-Based? (True/False: Use grok conventions to simplify coding?) [True]: False

There will be an error about eggs. To work around this:

    cd example.conference
    ../../bin/buildout

Then WAIT FOREVER (10min?) WHILE THE INSTALL LOOPS AND CHURNS.  
FIXME: better workaround.

Once that's finished:

    cd ../..

Then add the project and source to configure.cfg as usual and:

    bin/buildout

To add content, use the project's version of paster (see FIXME: better workaround, above):

    cd src/example.project
    bin/paster addcontent # whatever commands

    emacs ./example/conference/program.py

Remove , IImageScaleTraversable from Interface class definitions

e.g.:

       class IProgram(model.Schema , IImageScaleTraversable):
    -> class IProgram(model.Schema):

Don't remove    from plone.dexterity.content import Container  
or              from Products.Five import BrowserView

In the xml for a class where you provide different names for title & desc,

    <!--<element value="plone.app.dexterity.behaviors.metadata.IBasic"/>-->

Otherwise you'll get two fields for title & summary rendered in the form

Once you've created your types, start plone:

    bin/plonectl fg

Then install the product using quickinstaller:

    http://127.0.0.1:8080/Plone/portal_quickinstaller/manage_installProductsForm

Changed the product? MAKE SURE TO REINSTALL IN QUICKINSTALLER or you won't see the changes.
