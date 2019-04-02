There is a Supply method in the MetaHash network that allows to get info about all the coins in the network. This method returns the current number of #MHC that are in circulation, total amount of all coins emitted as of today, the maximum possible amount of coins that can be emitted and other useful info.

## Вызов метода

Для совершения данного запроса (request) необходимо указать в качестве get-параметра `method=supply`

The response returns as JSON as follows:
```shell
{
  "circulating_supply": "470676182",
  "circulating_supply_cmc": "391287347",
  "total_supply": "2863652445",
  "total_supply_decimals": "2863652445000000",
  "max_supply": "9200000000",
  "decimals": 6,
  "name": "MHC"
}
```
where

`circulating_supply` - Number of coins in circulation

`circulating_supply_cmc` - Number of coins in circulation (by CoinMarketCap)

`total_supply` - Number of all coins emitted

`total_supply_decimals` - Number of all coins emitted in micro units

`max_supply` - Maximum possible number of coins

`decimals` - Number of decimal places

`name` - Name of the currency

## Вызов метода с указанием поля

Если Вы хотите вернуть значение конкретного поля, то в get-параметрах помимо `method=supply` необходимо указать название данного поля, например:

Request:
```shell
URL/?method=supply&field=circulating_supply_cmc  
```
Return:
```
391287347
```

где `391287347` - значение запрашиваемого поля circulating_supply_cmc