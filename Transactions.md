Transaction means transferring cryptocurrency between two addresses. Transaction must be confirmed by a digital signature and a public key. This [info](https://developers.metahash.org/hc/en-us/articles/360003271694-Creating-transactions) will get you familiar with how to perform transaction in the MetaHash network. 

Each transaction performed in the MetaHash network has its own status. 

## status
There are the following transaction status:

**ok** - transaction has been performed successfully,

**error** - transaction failed with an error,

**pending** -  the first status: transaction is pending,

**module_not_set** - appropriate module that can process this transaction, this status is only for JacaScript transactions.

Request via `get-tx` method allows to find out the transaction status by transaction hash in the `status` field.  Learn more about [get-tx](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#get-tx) method.

Besides, this request returns `IntStatus` field containing description of transaction type in the number format applicable in the MetaHash network. There are the following transaction types: 

## intStatus

TX STATE
```
TX_STATE_APPROVE = 1; // block approve transaction
TX_STATE_FEE = 2; // комиссия в текущем блоке (помимо размерной)
TX_STATE_ACCEPT = 20; // transaction accepted (data & move)
TX_STATE_WRONG_DATA = 40; // transaction completed, but data method rejected
TX_STATE_FORGING = 100; // forging transaction
TX_STATE_FORGING_W = 101; // wallet reward forging transaction
TX_STATE_FORGING_N = 102; // node reward forging transaction
TX_STATE_FORGING_C = 103; // coin reward forging transaction
TX_STATE_FORGING_R = 104; // random reward forging transaction
TX_STATE_FORGING_DAPP = 110; // distributed applications reward forging transaction
TX_STATE_FORGING_TEAM = 127; // team reward transaction
TX_STATE_FORGING_FOUNDER = 128; // founder round B
TX_STATE_STATE = 200; // state block transaction
TX_STATE_TECH_NODE_STAT = 0x1101; // node statistic
```

TX REJECT REASON
```
TX_REJECT_ZERO = 0xff01; // попытка совершить транзакцию с нулевого кошелька
TX_REJECT_INSUFFICIENT_FEE = 0xff02; // размер комиссии не достаточен для отправки транзакции
TX_REJECT_INSUFFICIENT_FUNDS = 0xff03; // недостаточно средств на кошельке для осуществления транзакции
TX_REJECT_INVALID_NONCE = 0xff04; // неверный nonce
TX_REJECT_INSUFFICIENT_FUNDS_EXT = 0xff05; // недостаточно средств на кошельке для осуществления транзакции (с учетом делегированных средств)
TX_REJECT_FOUNDER_LIMIT = 0xff06; // превышен доступный лимит на перевод founder-ов
TX_REJECT_INVALID_WALLET = 0x0404; // неверный формат адреса отправителя или получателя
```