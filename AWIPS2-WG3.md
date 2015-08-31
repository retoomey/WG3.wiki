### Running WG3 as a AWIPS2 feature plugin.

Lots of ways to do this. You could add **all** of the WG3 OSGI plugins, but then if we make another plugin you might not know about it.  So we use a **feature** to keep all the needed plugins packaged for you.   You can think of a feature as a list of OSGI plugins.   If you include the org.wg3.awips2.feature into AWIPS2, then all the menus/toolbars etc. will be loaded into AWIPS2.<br>

1.  Open the **com.raytheon.viz.product.awips** plugin in eclipse.  Under META-INF you will find the **developer.product** file that defines the AWIPS2 product.  Products have lists of features (or plugins).
1.  Under the **dependencies** tab, add org.wg3.awips2.feature.
1.  Go to the **overview** tab and click _synchronize_.

The next time you run AWIPS2 you should get the WG3 feature added like so:

####First run of WG2 test plugin (August 30, 2015)
[[ images/awips-001.png ]]