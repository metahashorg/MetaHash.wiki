## ProductionNetwork

ProductionNetwork (or **net-main**) is the main network in MetaHash.

The entire digital transaction register can be found in explorer  [http://venus.mhscan.com](http://venus.mhscan.com). For the convenience of users, there is possibility provided in explorer to search by address, hash transaction and block number in blockchain. 

Net-main network works with a large number of various servers playing different roles: 

* peer node (proxy), 
* verifier (verif), 
* core (core)
* torrent (tor). 

In brackets you see shorthands for each role accepted in the network. 

Torrent servers in MetaHash network respond to port 5795. Proxy servers respond to port 9999.

## Request in net-main network

Torrent servers in the network respond to the main requests as follows:
* fetch-balance
* fetch-history
* get-tx
* get-count-blocks
* get-block-by-number
* get-block-by-hash
* get-dump-block-by-number
* get-dump-block-by-hash


Proxy servers in the network respond to the main requests as follows: 
* mhc_send




