Transaction means transferring cryptocurrency between two addresses. Transaction must be confirmed by a digital signature and a public key. Приведенная в данной [статье](https://developers.metahash.org/hc/en-us/articles/360003271694-Creating-transactions) информация поможет вам узнать, как создать транзакцию в сети Metahash.

У каждой совершённой транзакции в сети MetaHash есть свой статус. 

### status
Существуют следующие статусы транзакции:

**ok** - транзакция завершилась успешно,

**error** - транзакция завершилась с ошибкой,

**pending** -  начальный статус - транзакция находится в обработке,

**module_not_set** - соответствующий модуль, который может обработать данную транзакцию, данный статус может быть только у транзакций яваскрипта.

В результате выполнения запроса с методом `get-tx` можно узнать статус транзакции по ее hash-у в поле `status`. Подробнее о методе [get-tx](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#get-tx). Также в ответе на данный запрос возвращается поле `IntStatus`, которое содержит описания вида данной транзакwии в числовом эквиваленте принятом в сети MetaHash. Таким образом, существуют следующие виды транзакций:

### intStatus

**TX_STATE_APPROVE **     = 1;  // block approve transaction

**TX_STATE_ACCEPT **      = 20; // transaction accepted (data & move)

**TX_STATE_WRONG_DATA **  = 40; // transaction not accepted (data method rejected)

**TX_STATE_FORGING **      = 100; // forging transaction

**TX_STATE_FORGING_W **    = 101; // wallet reward forging transaction

**TX_STATE_FORGING_N **   = 102; // node reward forging transaction

**TX_STATE_FORGING_C **    = 103; // coin reward forging transaction

**TX_STATE_FORGING_R **   = 104; // random reward forging transaction

**TX_STATE_STATE **       = 200; // state block transaction
