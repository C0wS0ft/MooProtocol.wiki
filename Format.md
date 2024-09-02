Binary message format

* 4b total length
* 4b server data length
* server encrypted data
* user encrypted data

if server is unable to decrypt server data - it returns own public key