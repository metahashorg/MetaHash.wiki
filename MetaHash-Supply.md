There is a Supply method in the MetaHash network that allows to get info about all the coins in the network. This method returns the current number of #MHC that are in circulation, total amount of all coins emitted as of today, the maximum possible amount of coins that can be emitted and other useful info.

The response returns as JSON as follows:
```shell
{
  "circulating_supply": "470676182", // Number of coins in circulation
  "total_supply": "2863652445", // Number of coins emitted
  "total_supply_decimals": "2863652445000000", // Number of all coins emitted in micro units
  "max_supply": "9200000000", // Maximum possible number of coins
  "decimals": 6, // Number of decimal places
  "name": "MHC" // Name of the currency
}
```