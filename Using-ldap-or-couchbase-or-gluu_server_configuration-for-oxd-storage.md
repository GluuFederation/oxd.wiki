## using (standalone) ldap for oxd storage

1. Create `gluu.properties`, `gluu-ldap.properties` and `salt` files (same as gluu server persistance configuration files)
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

2. Add the following storage configuration in oxd-server.yml along with path configuration file created in step 1.

```
storage: ldap
storage_configuration:
  baseDn: o=gluu
  type: /oxd/conf/gluu.properties
  connection: /oxd/conf/gluu-ldap.properties
  salt: /oxd/conf/salt

```

3. Add following ldif in `${OPENDJ_HOME}/config/schema` 
https://github.com/GluuFederation/oxd/blob/issue%23477/oxd-server/src/main/resources/ldap/05-oxd.ldif

4. Add following ldif in baseDN of opendj
https://github.com/GluuFederation/oxd/blob/issue%23477/oxd-server/src/main/resources/ldap/base-entries.ldif

5. oxd can now use `ldap` persistance.

## using (standalone) `couchbase` for oxd storage

1. Install couchbase from https://www.couchbase.com/downloads

2. Follow the steps to configure couchbase and create the required buckets. https://gluu.org/docs/cb/#remote-installation

3. Create `gluu.properties`, `gluu-couchbase .properties` and `salt` files (same as gluu server persistance configuration files)

 **sample gluu.properties**
```
persistence.type=couchbase
oxd_ConfigurationEntryDN=ou=oxd,ou=configuration,o=gluu
```
**sample gluu-couchbase .properties**
```
servers: localhost

connection.connect-timeout:10000
connection.connection-max-wait-time: 20000
connection.operation-tracing-enabled: false

# If mutation tokens are enabled, they can be used for advanced durability requirements,
# as well as optimized RYOW consistency.
connection.mutation-tokens-enabled: false

# Sets the pool size (number of threads to use) for all non blocking operations in the core and clients
# (default value is the number of CPUs).
#connection.computation-pool-size: 5

# Default scan consistency. Possible values are: not_bounded, request_plus, statement_plus
connection.scan-consistency: not_bounded

# Enable scopes support. Default value: false
# connection.enable-scope-support: true

# Disable mapping to short attribute names. Default value: false
# connection.disable-attribute-mapping: true

auth.userName: admin
auth.userPassword: hgkFiETsheVR5i8gSCCI4g==

buckets: gluu_token, gluu_cache, gluu_user, gluu_site

bucket.default: gluu
bucket.gluu_user.mapping: people, groups, authorizations
bucket.gluu_cache.mapping: cache
bucket.gluu_site.mapping: cache-refresh
bucket.gluu_token.mapping: tokens

password.encryption.method: SSHA-256

ssl.trustStore.enable: false
#ssl.trustStore.file: /etc/certs/couchbase.pkcs12
#ssl.trustStore.pin: DezZMeZmgBfFDJ5H0kuc3g==
#ssl.trustStore.format: pkcs12

binaryAttributes=objectGUID
certificateAttributes=userCertificate

```
**sample salt**
similar to ldap

4. Add the following storage configuration in oxd-server.yml along with path configuration file created in step 3.

```
storage: couchbase
storage_configuration:
  baseDn: o=gluu
  type: /oxd/conf/gluu.properties
  connection: /oxd/conf/gluu-couchbase.properties
  salt: /oxd/conf/salt

```

5. oxd is ready to use couchbase.

## using `gluu_server_configuration` (i.e. ldap and couchbase from Gluu server) for oxd storage

1. Just set storage to `gluu_server_configuration` and provide path of gluu persistence config files in `oxd-server.yml`. oxd will read persistance.type from config files.

```
storage: gluu_server_configuration
storage_configuration:
  baseDn: o=gluu
  type: /etc/gluu/conf/gluu.properties
  connection: /etc/gluu/conf/gluu-couchbase.properties
  salt: /etc/gluu/conf/salt

```

