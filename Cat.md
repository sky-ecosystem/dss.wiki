The Cat is responsible for confiscating unsafe Urns (`bite`) and sending seized collateral to auction (`flip`).

When an Urn is below its liquidation ratio (unsafe), `bite` will confiscate collateral, up to the designated auction lot size `lump`. A CDP with an `ink` balance less than the auction lot size will have its balances zeroed. Unsafe CDPs with `ink` balances greater thank the auction lot size may be 'bitten' several times in order to return to a safe liquidation ratio.

The seized debt (`art`) is added to the [Vow](https://github.com/makerdao/dss/wiki/Vow) sin-queue and the locked collateral (`ink`) is moved to the Cat

The Cat calls `kick`, which creates a new `Bid`, and pulls the seized collateral to the [Flipper](https://github.com/makerdao/dss/wiki/Auctions) contract where it can be auctioned to the highest bidder. 

[![Vow](https://user-images.githubusercontent.com/5028/58221786-e5ae0000-7d67-11e9-819b-25cdf09c6bc8.png)](https://user-images.githubusercontent.com/5028/58221786-e5ae0000-7d67-11e9-819b-25cdf09c6bc8.png)