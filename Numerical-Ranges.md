# Background

As a consequence of using finite-precision arithmetic, the contracts in this repository will only work well if the magnitudes of various values are within reasonable bounds. This document defines what these boundaries are _intended_ to be; i.e. any contract that performs incorrectly (for example, reverting due to an overflow or arriving at an inaccurate result due to round-off error) for input values that are all within the ranges given here should be considered flawed. These values are subject to revision and may be overly-conservative (i.e. the system may in fact function correctly even when some values stray from these ranges).

# Notation
Ranges are given in the form:
```
Lower_Bound <= Quantity <= Upper_Bound
```
Rarely, strict inequality (`<` instead of `<=`) may apply to one or both of the bounds.

Some ranges will depend wholly or partially on the upper and/or lower bounds of other quantities. The notation `L(Quantity)` will denote the lower bound of `Quantity`, and the notation `U(Quantity)` will denote the upper bound of `Quantity`.

Constants:
```
WAD = 10^18
RAY = 10^27
RAD = 10^45
```

# Bounds

## 1. Implementation-Independent Values

These are quantities that would exist regardless of the implementation of the system, and are expressed 18 decimal fixed-point notation for convenience.

### 1.1 Total DAI Market Cap (US Dollars)
```
10^-2 <= Total_DAI_MC_Dollars <= 10^14
```

### 1.2 Per-Token Collateral Price (in US Dollars)
```
10^-6 <= PerToken_Collateral_Price_Dollars <= 10^12
```

### 1.3 DAI Price (in US Dollars)
This is the actual price DAI trades at on the open market, and determines the value reported by any oracle 
```
0.5 <= DAI_Price_Dollars <= 2
```

### 1.4 Total DAI Supply
```
L(Total_DAI_MC_Dollars) / U(DAI_Price_Dollars) <= Total_DAI_Supply <= U(Total_DAI_MC_Dollars) / L(DAI_Price_Dollars)
```
Substituting values, we obtain:
```
0.005 <= Total_DAI_Supply <= 2 * 10^14
```

### 1.5 ERC20 totalSupply
```
0 <= ERC20_totalSupply <= 10^20 * WAD
```

## 2. Implementation-Dependent Values

These are quantities defined in the specific smart contracts found in this repository. Most of the bounds are at least partially derived from the system-independent values, and all non-integer expressions should be assumed to be truncated to the nearest integer.

### 2.1 Spotter

#### 2.1.1 `Spotter.par`
Currently, we are not interested in considering values of `Spotter.par` that deviate from unity (in fixed-point representation).
```
10^27 <= Spotter.par <= 10^27
```

#### 2.1.2 `Spotter.Ilk.mat`
```
10^27 <= Spotter.Ilk.mat <= 10^31
```

### 2.2 Vat

#### 2.2.1 `Vat.debt`
```
L(Total_DAI_Supply) * 10^45 <= Vat.debt <= U(Total_DAI_Supply) * 10^45
```
Substituting values, we obtain:
```
5 * 10^42 <= Vat.debt <= 2 * 10^69
```

#### 2.2.2 `Vat.vice`
```
0 <= Vat.vice <= Vat.debt
```

#### 2.2.3 `Vat.Line`
```
0 <= Vat.Line <= 2^256 - 1
```

#### 2.2.4 `Vat.Ilk.rate`
Upper bound derived by assuming a 50% APY for 50 years.
```
10^27 <= Vat.Ilk.rate <= 6.4 * 10^35
```

#### 2.2.5 `Vat.Ilk.Art`
```
0 <= Vat.Ilk.Art <= U(Vat.debt) / L(Vat.Ilk.rate)
```
Substituting values, we obtain:
```
0 <= Vat.Ilk.Art <= 2 * 10^42
```

#### 2.2.6 `Vat.Ilk.spot`
```
( 10^81 * L(PerToken_Collateral_Price_Dollars) ) / ( U(Spotter.par) * U(Spotter.Ilk.mat) )
<=
Vat.Ilk.spot
<=
( 10^81 * U(PerToken_Collateral_Price_Dollars) ) / ( L(Spotter.par) * L(Spotter.Ilk.mat) )
```
Substituting values:
```
10^17 <= Vat.Ilk.spot <= 10^39
```

#### 2.2.7 `Vat.Ilk.line`
```
0 <= Vat.Ilk.line <= 2^256 - 1
```

#### 2.2.8 `Vat.Ilk.dust`
Strict inequality on lower bound is intentional.
```
0 < Vat.Ilk.dust <= 10^5 / L(DAI_Price_Dollars)
```
Substituting values:
```
0 < Vat.Ilk.dust <= 2 * 10^5
```

#### 2.2.9 `Vat.Urn.ink`
```
0 <= Vat.Urn.ink <= ERC20_totalSupply
```
Substituting:
```
0 <= Vat.Urn.ink <= 10^20 * WAD
```

#### 2.2.10 `Vat.Urn.art`
```
0 <= Vat.Urn.art <= U(Vat.Ilk.Art)
```
Substituting:
```
0 <= Vat.Urn.art <= 2 * 10^42
```

### 2.3 `Jug`

#### 