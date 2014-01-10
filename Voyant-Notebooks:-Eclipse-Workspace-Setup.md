The instructions below pertain to setting up a workspace in Eclipse Kepler on Mac for working with the Voyant Notebooks codebase.

**Working with Github**

1. The Voyant Notebooks code consists of the 'trombone' and 'Voyant' projects under github user [@sgsinclair](https://github.com/sgsinclair?source=cc).  In order to work with them, sign up for an account on [github.com](https://github.com/), and download the Github desktop client from [mac.github.com](http://mac.github.com/).

**Directory/File Placement**

1. In your root directory create a directory called 'git' (if not already present). 
1. Download the 'trombone' and 'Voyant' projects' code from their respective github pages by clicking 'Clone in Desktop.'  This will bring up the Github desktop app.  Direct it to download the projects as 'trombone' and 'Voyant' in the 'git' directory you just created.

**Eclipse Setup**

1. Download [Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/), unzip the download and add the resultant 'eclipse' folder to your Applications directory.
1. Download Apache Tomcat 7, listed under the heading 'Core', [here](http://tomcat.apache.org/download-70.cgi).  Unzip the download and copy the resultant directory 'apache-tomcat-7.0.47' into your '~/usr/local' directory.  Note: This directory is hidden. To navigate to it, use the 'Terminal' app.
1. Download the Sysdeo Eclipse Tomcat Launcher plugin, version 3.3, from [here](http://www.eclipsetotale.com/tomcatPlugin.html).  Unzip the download and place the 'com.sysdeo.eclipse.tomcat_3.3.0' folder under your Eclipse directory.
1. Open the 'com.sysdeo.eclipse.tomcat_3.3.0' folder and copy the 'DevLoaderTomcat7.jar' to the '~/usr/local/apache-tomcat-7.0.47/lib' folder