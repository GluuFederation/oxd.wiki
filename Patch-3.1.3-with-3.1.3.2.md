3.1.3.2 is same as 3.1.3.1 plus contains following fixes:

oxd-server
* [Removed client expiration check from oxd](https://github.com/GluuFederation/oxd/issues/229)

oxd-https-extension
* [oxd-https-extension fails with IllegalArgumentException if 403 error occured](https://github.com/GluuFederation/oxd/issues/212)

Existing 3.1.3 or 3.1.3.1 version can be patched as following:

oxd-server
```
service oxd-server stop 
cd /opt/oxd-server/lib
cp oxd-server-jar-with-dependencies.jar oxd-server-jar-with-dependencies.jar.bk
rm oxd-server-jar-with-dependencies.jar
wget http://ox.gluu.org/maven/org/xdi/oxd-server/3.1.3.2-SNAPSHOT/oxd-server-3.1.3.2-SNAPSHOT-jar-with-dependencies.jar -O oxd-server-jar-with-dependencies.jar
service oxd-server start
```

oxd-https-extension
```
service oxd-https-extension stop 
cd /opt/oxd-https-extension/lib
cp oxd-https-extension-jar-with-dependencies.jar oxd-https-extension-jar-with-dependencies.jar.bk
rm oxd-https-extension-jar-with-dependencies.jar
wget http://ox.gluu.org/maven/org/xdi/oxd-https-extension/3.1.3.2-SNAPSHOT/oxd-https-extension-3.1.3.2-SNAPSHOT.jar -O oxd-https-extension-jar-with-dependencies.jar
service oxd-https-extension start
```