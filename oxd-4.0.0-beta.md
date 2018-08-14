# oxd 4.0.0 beta

As of 14 August our oxd 4.0.0 is in beta state.

Major changes are:
* socket transport is remove from oxd-server
* https transport is made as main transport 
* oxd-https-extension module is completely removed. Now oxd-server starts https transport.
* all configuration is now in one single yaml file, see: https://github.com/GluuFederation/oxd/blob/version_4.0.0/oxd-server/src/main/resources/oxd-server.yml

All client code can be generated from swagger spec file:
https://github.com/GluuFederation/oxd/blob/version_4.0.0/oxd-server/src/main/resources/swagger.yaml

You can easily generate appropriate client with swagger gen or via https://app.swaggerhub.com GUI:


Latest 4.0.0 is located here:
http://ox.gluu.org/maven/org/xdi/oxd-server/4.0.0-SNAPSHOT/oxd-server-4.0.0-SNAPSHOT.jar