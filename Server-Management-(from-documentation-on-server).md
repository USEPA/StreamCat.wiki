Reminder: 

When using admin credentials, make sure it finds the security device (virtual smart card)


Steps to update Java:

1. Download OpenJDK 8 from adoptopenjdk.net (not from the server)
2. Copy OpenJDK 8 to a folder on \\aa\ord\ORD\DATA\ORD Short Term (30 day) Network Storage
3. Connect to the server
4. Open services and stop Apache Tomcat
5. Run OpenJDK installer and make sure it's adding the address to PATH and setting JAVA_HOME (these should be the default values)
6. Since we are now using the %JAVA_HOME% variable for the Java Virtual Machine property, you shouldn't need to update any variables in Apache Tomcat properties. But sometimes you do, so if so run tomcatVERSIONw.exe
7. Start Apache Tomcat service


Steps to update Tomcat:

There are two ways to do this: a 'quick' method where settings and files are copied over, and a more detailed method to fall back on if this is inadequate.

Detailed Method:

1. Download Tomcat from https://tomcat.apache.org/ We used the Windows Service Installer for the latest available Tomcat version.
2. Copy to folder on \\aa\ord\ORD\DATA\ORD Short Term (30 day) Network Storage and connect to server
3. Open services and stop Apache Tomcat
4. Use the installer to install Apache Tomcat as a service; point to a folder under Documents (untick everything)
- Set shutdown port to 8005
- Rename service to full thing (ex Tomcat9056)
- Set the default path to a location on the D: drive (for simplicity, we rename the drive letter only)
5. For David's app: copy the folder conf\Catalina\localhost (three items)
6. Update JAVA_OPTS using Tomcat#w.exe (copy from previous instance)
- set Startup type to Automatic (Delayed start). This will be necessary to avoid conflicts with port 80 upon server restart.
7. Copy ssl-certificates folder and contents, and create a new streamcat_logs folder.
8. Remove everything under webapps\ROOT (and if anything else got installed in webapps, probably remove all that as well)
9. Copy 404.html, error.html, index.html to webapps\ROOT
10. Copy conf\web.xml -> web_old.xml
11. Modify web.xml
- Scroll to the end of the file and add the following:
    <error-page>
	<error-code>404</error-code>
        <location>/404.html</location>
    </error-page>
    <error-page>
        <exception-type>java.lang.Throwable</exception-type>
        <location>/error.html</location>
    </error-page>
12. Remove tomcat version string from catalina.jar
cd lib
jar xf catalina.jar org/apache/catalina/util/ServerInfo.properties
- Open ServerInfo.properties in WordPad and remove the version number from server.info
- Repackage the jar with
jar uf catalina.jar org/apache/catalina/util/ServerInfo.properties
- Delete the org folder that was created with the unpackaging
13. Copy conf/server.xml -> conf/server_old.xml
14. Modify conf/server.xml 
- Remove comments

- Remove the default connectors

- Specify the following connectors:

    <Connector port="80" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="443" />

    <Connector port="443" protocol="org.apache.coyote.http11.Http11NioProtocol"
               maxThreads="150" SSLEnabled="true"
               scheme="https"
	       secure="true" 
               keystoreFile="ssl-certificates/V26267MCPK506.pfx"
	       keystorePass="Certificate123"
               clientAuth="false"
	       sslProtocol="TLS" sslEnabledProtocols="TLSv1.2"/>

15. After testing successfully, uninstall the old version of tomcat. Navigate to the old tomcat's bin\ and service.bat remove tomcat8556

Reference:
https://wiki.owasp.org/index.php/Securing_tomcat

Troubleshooting:

If you look in the logs and see the "Caused by java.net.BindException: Address already in use: bind" error, that means another service is using port 80.  Typically that has been BranchCache.  To disable: BranchCache -> Properties -> set startup type to Disabled -> Apply. Click Stop. Then restart Apache Tomcat.

Quick Migration: