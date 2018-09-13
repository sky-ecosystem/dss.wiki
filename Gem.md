Users can add and remove collateral (`Gem`) to and from the system via an appropriate GemJoin adapter. 

`Join` moves collateral from a user to the adapter and increments the users `gem` balance for the corresponding Ilk. `Exit` returns collateral to the user and decrements the users `gem` balance.

GemMove adapters provide a mechanism for permissioned modules to manipulate gem balances via the protected `flux` method. Move adapters are the mechanism by which the [Cat](https://github.com/makerdao/dss/wiki/Cat) sends seized collateral to the [Flipper](https://github.com/makerdao/dss/wiki/Auctions) for auction.

[![Gem](https://user-images.githubusercontent.com/5028/45415274-61cc5000-b6d1-11e8-8c88-af31668f344c.png)](https://user-images.githubusercontent.com/5028/45415274-61cc5000-b6d1-11e8-8c88-af31668f344c.png)