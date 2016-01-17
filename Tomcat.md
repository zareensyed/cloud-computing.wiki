### Enable Remote Debugging
- http://blog.trifork.com/2014/07/14/how-to-remotely-debug-application-running-on-tomcat-from-within-intellij-idea/

### Setting up tomcat 8 in eclipse mars
- Add your tomcat 8 reference to Server runtime environment and add your project sources to the runtime environment
    - windows -> preferences -> servers -> runtime environments
- Create Debug Configurations
    - Debug Configurations -> Apache Tomcat -> (Select your runtime environment that you created in prev. step)
    - Edit "source" tab to include your project sources
- Go to Servers tab in Eclipse (next to console) and start your tomcat server
- Right click on your webapp project and click "Debug on Server"
- check tomcat/webapps folder if the war has been extracted, if not, clean tomcat (webapp, work, conf/Catalina) and drop the war manually

### Issues
- Resolve 404 Error in Tomcat running from Eclipse
- If app does not get deployed try the following:
-- clean restart: remove app ref from webapps, conf/Catalina, work and restart
- start tomcat in eclipse and then drop the war into the webapps directory, it will enable app startup debugging

