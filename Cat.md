The Cat is responsible for confiscating unsafe Urns (`bite`) and processing seized collateral via auction (`flip`).

When an Urn is below its liquidation ratio (unsafe), `bite` will zero CDP balances. The outstanding debt (`art`) is added to the [Vow](https://github.com/makerdao/dss/wiki/Vow) sin-queue and the locked collateral (`ink`) is moved to the Cat.

The Cat calls `kick`, which creates a new `Bid`, and pulls the seized collateral to the Flipper contract where it can be auctioned to the highest bidder. 

[![Vow](https://user-images.githubusercontent.com/5028/58221786-e5ae0000-7d67-11e9-819b-25cdf09c6bc8.png)](https://user-images.githubusercontent.com/5028/58221786-e5ae0000-7d67-11e9-819b-25cdf09c6bc8.png)