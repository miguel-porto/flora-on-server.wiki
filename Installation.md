# Server installation
1. Install Tomcat
2. Install ArangoDB
3. Create two folders in the `webapps` folder, e.g. `/var/lib/tomcat9/webapps` and name them, for example,
  `floraon-folder` and `floraon-images`
4. Change the owner of these two folders to `tomcat:tomcat`
5. Create the file `floraon.properties` in the Tomcat's `webapps` folder, e.g. in `/var/lib/tomcat9/webapps`

At least the following properties are required:
```
arango.database=<THE DB NAME TO CREATE>
arango.user=root
arango.password=<YOUR ARANGODB ADMIN PASSWORD>

folder=/var/lib/tomcat9/webapps/floraon-folder
imageFolder=/var/lib/tomcat9/webapps/floraon-images
```

6. Deploy Flora-On WAR file (e.g. copy `ROOT.war` to the `webapps` root and restart tomcat). The new database should be created and set up.

7. Look for the Flora-On admin password in the Tomcat log. E.g.:
`grep /var/log/tomcat9/catalina.out -e "Flora-On admin password:"`
