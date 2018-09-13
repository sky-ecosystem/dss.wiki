The Cat is responsible for confiscating unsafe Urns (`bite`) and processing sized collateral via auction (`flip`).

When an Urn is below its liquidation ratio (unsafe), `bite` will zero CDP balances. The outstanding debt (`art`) is added to the [Vow](https://github.com/makerdao/dss/wiki/Vow) sin-queue and the locked collateral (`ink`) is [moved](https://github.com/makerdao/dss/wiki/Gem) to the Cat.

Once an Urn has been 'bitten' a collateral auction can be triggered via `flip`. The amount of collateral which is sent to auction may not exceed `lump` - the designated Ilk lot size. In cases where seized `ink` exceeds `lump`, multiple flips will be required. 

Kicking off a collateral auction via `flip` releases `lot` amount of collateral to the [Flipper](https://github.com/makerdao/dss/wiki/Auctions) auction contract and decrements `flips[id]` balances. 

[![Vow](https://user-images.githubusercontent.com/5028/45413837-36943180-b6ce-11e8-8932-49949d305c20.png)](https://user-images.githubusercontent.com/5028/45413837-36943180-b6ce-11e8-8932-49949d305c20.png)