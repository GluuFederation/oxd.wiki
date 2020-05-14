## using ldap for oxd storage

1. Add `gluu.properties`, `gluu-ldap.properties` and `salt` files (same as gluu server persistance configuration files) in `${OXD_HOME}/conf/`  directory

 **sample `gluu.properties`**

 ```
 persistence.type=ldap
 oxd_ConfigurationEntryDN=ou=oxd,ou=configuration,o=gluu
 ```

 **sample gluu-ldap.properties**

 ```
 bindDN: cn=directory manager
 bindPassword: 4yqtfzZZR1Tx4CWnrk2v1w==

 servers: localhost:1636

 useSSL: true
 ssl.trustStoreFile: /etc/certs/opendj.pkcs12
 ssl.trustStorePin: 2zd9VlamCXh5V+aqCS97rQ==
 ssl.trustStoreFormat: pkcs12

 maxconnections: 10
 
 # Max wait 20 seconds
 connection.max-wait-time-millis=20000

 # Force to recreate polled connections after 30 minutes
 connection.max-age-time-millis=1800000

 # Invoke connection health check after checkout it from pool
 connection-pool.health-check.on-checkout.enabled=false

 # Interval to check connections in pool. Value is 3 minutes. Not used when onnection-pool.health-check.on- 
 checkout.enabled=true
 connection-pool.health-check.interval-millis=180000

 # How long to wait during connection health check. Max wait 20 seconds
 connection-pool.health-check.max-response-time-millis=20000

 binaryAttributes=objectGUID
 certificateAttributes=userCertificate
 ```

 **sample gluu-ldap.properties**

 ```
 encodeSalt = 9TV2qmqTcFjK7trbjtFqaSmz
 ```

2. Add the following storage configuration in oxd-server.yml

```
storage: ldap
storage_configuration:
  configFileLocation: '/opt/oxd-server/conf'
```

3. Add following ldif in `${OPENDJ_HOME}/config/schema` 
https://github.com/GluuFederation/oxd/blob/issue%23477/oxd-server/src/main/resources/ldap/05-oxd.ldif

4. Add following ldif in baseDN of opendj
https://github.com/GluuFederation/oxd/blob/issue%23477/oxd-server/src/main/resources/ldap/base-entries.ldif

5. oxd can now use `ldap` persistance.

