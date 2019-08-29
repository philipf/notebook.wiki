# Open SSL cheat sheet

## Simple encryption & decryption
A quick way to encrypt a string by specifying a password.

**Encrypt:**

`echo Hello World | openssl enc -aes-256-cbc -salt | base64`

Add -pbkdf2 on newer versions of _openssl_

**Decrypt:**

` echo <base64> | base64 -di | openssl enc -aes-256-cbc -d`

Add -pbkdf2 on newer versions of _openssl_