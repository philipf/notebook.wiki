## Simple encryption & decryption
A quick way to encrypt a string using [OpenSSL](https://www.openssl.org/) by specifying a password.

**Encrypt:**

``` bash
echo Hello World | openssl enc -aes-256-cbc -salt | base64
```
Add `-pbkdf2` on newer versions of _openssl_

**Decrypt:**
Use the base64 encrypted output from the previous command as input.
``` bash
echo <base64> | base64 -di | openssl enc -aes-256-cbc -d`
```

Add `-pbkdf2` on newer versions of _openssl_