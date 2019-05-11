Welcome to the kademlia wiki!

# Resources

## Kademlia

Overviews
- https://en.wikipedia.org/wiki/Kademlia
- http://xlattice.sourceforge.net/components/protocol/kademlia/specs.html
- http://gleamly.com/article/introduction-kademlia-dht-how-it-works

Read through these, together with the Kademlia whitepaper
- http://blog.notdot.net/2009/11/Implementing-a-DHT-in-Go-part-1
- http://blog.notdot.net/2009/11/Implementing-a-DHT-in-Go-part-2

Check this out too
- https://github.com/prettymuchbryce/kademlia

Incomplete resource, don't use this...
- http://tutorials.jenkov.com/p2p/index.html

Good problem descriptions without explicit solutions
- https://wkr.io/courses/2018/spring/cs6740/problems/dht/
- https://wkr.io/courses/2018/spring/cs6740/problems/sts/

## General

- https://m4rc.us/2017/09/06/the-ultimate-p2p-backup-software-or-the-definition-of-insanity/
- https://en.wikipedia.org/wiki/Distributed_hash_table
- https://en.wikibooks.org/wiki/The_World_of_Peer-to-Peer_(P2P)/Building_a_P2P_System
- https://softwareengineering.stackexchange.com/questions/208177/how-to-architect-a-p2p-application
- http://cs.berry.edu/~nhamid/p2p/btpeer.py
- http://cs.berry.edu/~nhamid/p2p/index.html
- https://github.com/pedrettin/P2PChat/blob/master/P2PChat.go


# To do

- ctrl-d/c/z handlers
- check all pointer values etc
- make a local store for FILES, use Reader / Writer interfaces instead of []byte.
  basically make Store more abstract so it can accept files or whatever.


# Notes

- STORE instructs a node to store a file ID together with the contact of the node that shares the file.
- FIND-NODE takes an ID as argument and the recipient returns the contacts of the k nodes it knows about closest to the target ID.
- FIND-VALUE takes an ID as argument. If the recipient has information about the argument, it returns the contact of the node that shares the file, otherwise, it returns a list of the k contacts it knows about closest to the target.