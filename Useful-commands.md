In eclipse/sts to run package and run the web app in embedded tomcat use

Run As > Maven Build
In pop up in 'Goals' give following
package tomcat:run-war
In profiles give values such as 'test'