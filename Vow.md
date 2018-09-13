The Vow reconciles _system surplus_, which is accumulated from the [Vat](https://github.com/makerdao/dss/wiki/Vat) via `fold`, _dai proceeds_ from [collateral auctions](https://github.com/makerdao/dss/wiki/Auctions), and _bad debt_, which is added to the sin queue when CDP's are [liquidated](https://github.com/makerdao/dss/wiki/Cat) via `fess`.

* `Sin` - total queued debt
* `Woe` - pre-auction (bad) debt
* `Ash` - on-auction debt
* `Joy` - vow Dai balance
* `Awe` - total bad debt, Sin + Woe + Ash
* `wait` - sin queue delay
* `sump` - flop lot size
* `bump` - flap lot size

Bad debt can be moved out of the sin queue via `flog` once `wait` time has expired. `Flap` and `Flop` will trigger surplus and debt auctions when there are sufficient amounts of `Joy` and `Woe` respectively.

`Kiss` and `Heal` reconcile amounts of bad debt and surplus so that amounts auctioned via `flap` and `flop` are not larger than necessary.

[![Vow](https://user-images.githubusercontent.com/5028/45413451-5d059d00-b6cd-11e8-937c-43a05fb00b41.png)](https://user-images.githubusercontent.com/5028/45413451-5d059d00-b6cd-11e8-937c-43a05fb00b41.png)