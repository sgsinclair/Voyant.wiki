The instructions below pertain to setting up a workspace in Eclipse Kepler on Mac for working with the Voyant Notebooks codebase.

**Working with Github**

1. The Voyant Notebooks code consists of the 'trombone' and 'Voyant' projects under github user [@sgsinclair](https://github.com/sgsinclair?source=cc).  In order to work with them, sign up for an account on [github.com](https://github.com/), and download the Github desktop client from [mac.github.com](http://mac.github.com/).
1. Create a 'git' folder in your the root folder of the user your are currently logged in as.  The easiest way to navigate to this root folder is to open up the Terminal app.  The initial directory when Terminal opens should be this directory.  Simply type 'mkdir git'.

**Eclipse Downloads**

1. Download [Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/), unzip the download and add the resultant 'eclipse' folder to your Applications directory.
1. Download [Apache Tomcat 7](http://tomcat.apache.org/download-70.cgi), listed under the heading 'Core'.  Unzip the download and copy the resultant directory 'apache-tomcat-7.0.47' into your '/usr/local' directory. (Note: The 'usr' directory is hidden.  You can navigate to it via the Terminal App.)
1. Download the [Sysdeo Eclipse Tomcat Launcher plugin](http://www.eclipsetotale.com/tomcatPlugin.html), version 3.3.  Unzip the download and place the 'com.sysdeo.eclipse.tomcat_3.3.0' folder under 'plugins' in the 'eclipse' folder you just placed in Applications.
1. Open the 'com.sysdeo.eclipse.tomcat_3.3.0' folder and copy the 'DevLoaderTomcat7.jar' to the '/usr/local/apache-tomcat-7.0.47/lib' folder

**Eclipse Workspace Setup**

1. Open Eclipse, and select either the default or your preferred workspace folder. Go to 'Eclipse->Preferences'. [[images/eclipse-setup/1 - Eclipse Tomcat Preferences.png]] [[images/eclipse-setup/2 - Eclipse Preferences - Open Window.png]]
1. Select 'Tomcat' in the Preferences window, select 'Tomcat version 7.x', and set 'Tomcat home' to '/usr/local/apache-tomcat-7.0.47'.  ('Configuration file' and 'Contexts directory' will be automatically filled in.)  Click OK. [[images/eclipse-setup/3 - Eclipse-Tomcat Setup.png]]
1. Go to 'File->Import'.  In the Import window select 'Git->Projects from Git' and Click Next. [[images/eclipse-setup/5 - Import trombone 1.png]] [[images/eclipse-setup/6 - Import trombone 2.png]]
1. Select 'Clone URI', and then click Next again. [[images/eclipse-setup/7 - Import trombone 3.png]]
1. In the Location box, for 'URI' type 'https://github.com/sgsinclair/trombone.git', ('Host' and 'Repository Path' will be automatically filled in) and click Next. [[images/eclipse-setup/8 - Import trombone 4.png]]
1. Select the 'master' branch, click Next. [[images/eclipse-setup/9 - Import trombone 5.png]]
1. In the 'Local Destination' window, 'Directory' should be set to '/Users/[your mac login username]/git/trombone'. Click Next. [[images/eclipse-setup/10 - Import trombone 6.png]]
1. The 'trombone' project will be imported from github. Select 'Import as general project', click Next, and click Finish on the next 'Import Projects' window. [[images/eclipse-setup/11 - Import trombone 7.png]] [[images/eclipse-setup/12 - Import trombone 8.png]]
1. If not already so, open the Eclipse Project Explorer by going to 'Window->Show View->Project Explorer' ('Package Explorer' works too).  Context click (a.k.a. 'right-click') the 'trombone' project, select 'Configure' and 'Convert to Maven Project'. [[images/eclipse-setup/20 - Open Project Explorer.png]] [[images/eclipse-setup/13 - Convert trombone to Maven.png]]
1. Repeat the project import process above for 'Voyant', substituting 'Voyant.git' for 'trombone.git' in step 6, keeping in mind the capital 'V' in the project name.
1. Convert the 'Voyant' project to a Maven project as you did in step 9 for 'trombone'.
1. Context click on the 'Voyant' project and click on 'Properties'.  Click on 'Java Build Path' on the left and then click on the 'Projects' tab. [[images/eclipse-setup/14 - Post Voyant import - Link trombone to Voyant 1.png]]
1. Click 'Add' and select the trombone project, and click OK. [[images/eclipse-setup/15 - Post Voyant import - Link trombone to Voyant 2.png]] 
1. Click on 'Tomcat' on the left and check 'Is a Tomcat Project' in the 'General' tab. Set 'Context name' to '/voyant', and set 'Subdirectory to set as web application root' to '/src/main/webapp'.  [[images/eclipse-setup/16 - Voyant is Tomcat Project.png]]
1. Then click on the 'DevLoader Classpath' tab, check 'Activate DevLoader', and click 'Check All'.
1. Uncheck the following items in the DevLoader list and click OK:
  *  .m2/repository/javax/servlet/servlet-api/3.0-alpha-1/servlet-api-3.0-alpha-1.jar
  *  Everything under .m2/repository/org/eclipse/jetty/
  *  /trombone/target/test-classes
  *  org.eclipse.m2e.MAVEN2_CLASSPATH_CONTAINER [[images/eclipse-setup/17 - DevLoader Checklist.png]]

**Starting up Voyant Notebooks**

1. To start Voyant Notebooks, click on the Apache Tomcat button in the Eclipse toolbar, which will start up the server for the webapp. (The button looks like a cat - the one without the X or curved arrow.)<br> [[images/eclipse-setup/18 - Tomcat Buttons.png]]
1. Once you see the message, 'INFO: Server startup in X ms', you can go to your browser and find Voyant Notebooks running at 'localhost:8080/voyant/notebook/'. [[images/eclipse-setup/19 - Voyant Notebooks Browser View.png]]