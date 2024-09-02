Binary message format

* 4b total length
* 4b server data length
* server encrypted data
* user encrypted data

if server is unable to decrypt server data - it returns own public key


server command format:
1 byte - command code
4 bytes - length

server commands:

0x01 - get my messages since last date?
0x02 - send a message to user
0x03 - send received notification for the message
0x04 - server sync since date
