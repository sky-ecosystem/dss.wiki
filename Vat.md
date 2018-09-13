The core CDP, Dai, and collateral state is kept in the Vat. The Vat has no external dependencies and maintains the central "Accounting Invariants" of Dai. It is unsuitable for use by untrusted actors. 

[![Vow](https://user-images.githubusercontent.com/5028/45478386-ed101900-b797-11e8-98c1-182e7a4a2da8.png)](https://user-images.githubusercontent.com/5028/45478386-ed101900-b797-11e8-98c1-182e7a4a2da8.png)

External users interact with the system via trusted modules which apply encapsulated business logic before accessing vat functions:

* [Pit](https://github.com/makerdao/dss/wiki/Pit)  - `tune`
* [Cat](https://github.com/makerdao/dss/wiki/Cat)  - `grab`
* [Vow](https://github.com/makerdao/dss/wiki/Vow)  - `heal`
* [Gem](https://github.com/makerdao/dss/wiki/Gem)  - `slip` `flux`
* [Dai](https://github.com/makerdao/dss/wiki/Dai)  - `move`
* [Drip](https://github.com/makerdao/dss/wiki/Drip) - `fold`