# ProductionNetwork

ProductionNetwork (or **net-main**) is the main network in MetaHash.

The entire digital transaction register can be found in explorer  [http://venus.mhscan.com](http://venus.mhscan.com). For the convenience of users, there is possibility provided in explorer to search by address, hash transaction and block number in blockchain. 

Net-main network works with a large number of various servers playing different roles: 

* peer node (proxy), 
* verifier (verif), 
* core (core)
* torrent (tor). 

In brackets you see shorthands for each role accepted in the network. 

Torrent servers in MetaHash network respond to port 5795. Proxy servers respond to port 9999.

# Request in net-main network

## Torrent servers

**Torrent servers** in the network respond to the main requests as follows:
* fetch-balance
* fetch-history
* get-tx
* get-count-blocks
* get-block-by-number
* get-block-by-hash
* get-dump-block-by-number
* get-dump-block-by-hash

Получить информацию как вызывать и использовать данные методы в сети MetaHash можно узнать из наших статей. 

* Если Вы хотите использовать metahash-fullnode-client, то установите его себе согласно инструкции: [metahash-fullnode-client/wiki/Create-docker-file](https://github.com/metahashorg/metahash-fullnode-client/wiki/Create-docker-file). А затем, можете выполнять все перечисленные методы на основе примеров, описанных в данном разделе: [metahash-fullnode-client/wiki/Usage](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage).

* Если Вы хотите на прямую обращаться с торрент-серверами, вы можете прочесть статью с некоторыми примерами выполнения перечисленных выше методов: [Operations-with-MetaHash-address](https://developers.metahash.org/hc/en-us/articles/360008382213-Operations-with-MetaHash-address), и далее выполнять свои методы по аналогичной схеме.

## Proxy servers

**Proxy servers** in the network respond to the main requests as follows: 
* mhc_send

Общение с прокси-серверами нашей сети также возможно несколькими способами.

* Используя metahash-fullnode-client вам необходимо сперва изучить метод: [send-tx](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#send-tx), именно данный метод позволяет отправлять транзакции через нашего клиента (это внутренне именование метода mhc_send внутри клиента).

* Для совершения транзакций на прямую через запросы, пожалуйста внимательно изучите наши статьи: [Creating-transactions](https://developers.metahash.org/hc/en-us/articles/360003271694-Creating-transactions) и [Creating-transactions-with-data-field](https://developers.metahash.org/hc/en-us/articles/360009404794-Creating-transactions-with-data-field).



