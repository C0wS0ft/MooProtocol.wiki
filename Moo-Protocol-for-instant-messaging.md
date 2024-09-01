Moo basics.
* MooProtocol is about transferring data packets between users

1. Moo nodes are interconnected
 * Can be any amount of nodes
 * Anyone can add a node
 * All nodes share the same data
 * Client can connect to any node

2. Moo clients are fully protected
 * Each client is identified with his public key

3. Data stored on servers only for delivery time to reduce storage usage
 * On delivery user send confirmation to delete data from servers
 * Each message has TTL, if user didn't request the message its going to be deleted
 * Message size is limited

4. Nodes are storing
 * Groups (list if user ids)
 * Messages (delivery time only)
  
