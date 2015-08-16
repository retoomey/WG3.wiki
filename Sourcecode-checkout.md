1. Install a RCP version of Eclipse.  You need to possibly add Git support as well.
2. Choose the File menu and Import...  This will bring up the following sequence of dialogs.
3. **Select dialog**.  Open the Git folder and choose the _Projects from git_.  You should have a folder in the list called "Git" and also one called "Plug-in Development".  If you don't, you need to add Eclipse GIT support and get an RCP version of Eclipse installed or setup.
4. **Select Repository Source**.  Choose 'Clone URL' and hit next. 
5. **Source Git Repository**. For the URI enter https://github.com/retoomey/wg3.git.  Add your GITHUB user/password at bottom if you want.
6. **Branch selection**.  If the git link works you'll see a 'master' with a checked box next to it.  Hit next.
7. **Local Destination**.  You need a directory for the GIT repository.  Pick a path and hit next.
8. **Select a wizard to use for importing projects**  Use the Import existing Eclipse projects.  All of the WG3 OSGI plugins come together.  Click next.
9. **Import Projects**.  You'll see a list of multiple projects.  Each of these is a unique OSGI plugin.  You can optionally add them all to a working set at this moment in time, such as WG3-plugins.  I'd recommend this especially if you're bringing this into a AWIIPS2 source build.  Hit finish.

- Standalone running.

You should now have a list of plugins showing in your Package Explorer.  To run the standalone test, open up org.wg3.gui and open up the plugin.xml.  You should see the Version, Name, Vendor information such as "WDSS2 Standalone GUI".  On the right side there is the "Testing" area with a link "Launch an Eclipse Application".  Click this link and if everything is working you will get the demo application.  After you click this once, Eclipse will add a run configuration so you can rerun using the debug and run in the toolbar at the top of the development environment.

- AWIIPS2 running.
I'll update this in a bit.  There's a couple of things I have to add in the check-in for this to work directly.
