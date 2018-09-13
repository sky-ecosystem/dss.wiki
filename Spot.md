Spotters are configured with `pip`, a medianized price feed address, and `mat`, a liquidation ratio. Poking the spotter will read the latest price `val` from the `pip` and update the `spot` (`val / mat`) for the corresponding Ilk. 

* `mat` - liquidation ratio
* `pip` - medianizer address

[![Spot](https://user-images.githubusercontent.com/5028/45477155-05326900-b795-11e8-8c1c-3dc308f13158.png)](https://user-images.githubusercontent.com/5028/45477155-05326900-b795-11e8-8c1c-3dc308f13158.png)