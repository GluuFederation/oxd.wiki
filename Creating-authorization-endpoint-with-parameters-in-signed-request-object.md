1. To signed/encyrpted `request object` on the client-side we need to generate client-jwks. In oxd we have using `org.gluu.oxauth.model.crypto.OxAuthCryptoProvider` (from oxauth) to generate jwks.

> a. Create an instance of `OxAuthCryptoProvider` using Keystore-Path, Keystore-password, and CryptProvider-name as parameters.

```
this.cryptoProvider = new OxAuthCryptoProvider(configuration.getCryptProviderKeyStorePath(), configuration.getCryptProviderKeyStorePassword(), configuration.getCryptProviderDnName());
```
> b. Later generating keys using `generateKey` method of `OxAuthCryptoProvider`

```
JSONObject result = this.cryptoProvider.generateKey(algorithm, calendar.getTimeInMillis(), Use.SIGNATURE);
```

Please follow https://github.com/GluuFederation/oxd/blob/master/oxd-server/src/main/java/org/gluu/oxd/server/service/KeyGeneratorService.java for details
