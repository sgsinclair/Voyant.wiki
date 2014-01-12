The instructions below pertain to setting up a workspace in Eclipse Kepler on Mac for working with the Voyant Notebooks codebase.

**Working with Github**

1. The Voyant Notebooks code consists of the 'trombone' and 'Voyant' projects under github user [@sgsinclair](https://github.com/sgsinclair?source=cc).  In order to work with them, sign up for an account on [github.com](https://github.com/), and download the Github desktop client from [mac.github.com](http://mac.github.com/).

**Eclipse Downloads**

1. Download [Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/), unzip the download and add the resultant 'eclipse' folder to your Applications directory.
1. Download [Apache Tomcat 7](http://tomcat.apache.org/download-70.cgi), listed under the heading 'Core'.  Unzip the download and copy the resultant directory 'apache-tomcat-7.0.47' into your '/usr/local' directory. (Note: The 'usr' directory is hidden.  You can navigate to it via the Terminal App.)
1. Download the [Sysdeo Eclipse Tomcat Launcher plugin](http://www.eclipsetotale.com/tomcatPlugin.html), version 3.3.  Unzip the download and place the 'com.sysdeo.eclipse.tomcat_3.3.0' folder under 'plugins' in the 'eclipse' folder you just placed in Applications.
1. Open the 'com.sysdeo.eclipse.tomcat_3.3.0' folder and copy the 'DevLoaderTomcat7.jar' to the '/usr/local/apache-tomcat-7.0.47/lib' folder

**Eclipse Workspace Setup**

1. Open Eclipse, and select either the default or your preferred workspace folder. Go to 'Eclipse->Preferences'. [screenshot]
1. Select 'Tomcat' in the Preferences window, select 'Tomcat version 7.x', and set 'Tomcat home' to '/usr/local/tomcat'.  Click OK. [screenshot]
1. Go to 'File->Import'. [screenshot]
1. In the Import window select 'Git->Projects from Git' and Click Next. [screenshot]
1. Select 'Clone URI', and then click Next again. [screenshot]
1. In the Location box, for 'URI' type 'https://github.com/sgsinclair/trombone.git', ('Host' and 'Repository Path' will be automatically filled in) and click Next. [screenshot]
1. Select the 'master' branch, click Next, and click Next again in the Local Destination window. [screenshots]
1. The 'trombone' project will be imported from github. Select 'Import as general project', click Next, and click Finish on the next screen. [screenshots]
1. Open the Eclipse Project Explorer by clicking on the icon on the left.  Context click (a.k.a. 'right-click') the 'trombone' project, select 'Configure' and 'Convert to Maven Project'. [screenshot]
1. Repeat the project import process above for 'Voyant', substituting 'Voyant.git' for 'trombone.git' in step 6, keeping in mind the capital 'V' in the project name.
1. Convert the 'Voyant' project to a Maven project as you did in step 9 for 'trombone', keeping in mind the capital 'V' in the project name.
1. Context click on the 'Voyant' project and click on 'Properties'.  Click on 'Java Build Path' on the left and then click on the 'Projects' tab. [screenshot]
1. Click 'Add' and select the trombone project, and click OK. [screenshot] 
1. Click on 'Tomcat' on the left and check 'Is a Tomcat Project' in the 'General' tab. Set 'Context name' to '/voyant', and set 'Subdirectory to set as web application root' to '/src/main/webapp'.  [screenshot]
1. Then click on the 'DevLoader Classpath' tab, check 'Activate DevLoader', and click 'Check All'.
1. Uncheck the following items in the DevLoader list and click OK:
  *  .m2/repository/javax/servlet/servlet-api/3.0-alpha-1/servlet-api-3.0-alpha-1.jar
  *  Everything under .m2/repository/org/eclipse/jetty/
  *  /trombone/target/test-classes
  *  org.eclipse.m2e.MAVEN2_CLASSPATH_CONTAINER [screenshot]

**Starting up Voyant Notebooks**

1. To start Voyant Notebooks, click on the Apache Tomcat button in the Eclipse toolbar (which looks like a cat). [screenshot]
1. Once you see the message, 'INFO: Server startup in X ms', you can go to your browser and find Voyant Notebooks running at 'localhost:8080/voyant/notebook/'. [screenshot]