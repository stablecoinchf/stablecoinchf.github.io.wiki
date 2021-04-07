## Introduction 

bitCHF is a proof of concept for Swiss Franc based algorithmically crypto-collateralized stablecoin. The aim of bitCHF is to provide easy accessible, exchangeable and tradable crypto-currency which replicates the value of Swiss Franc. 

The stability of the exchange rate is provided with crypto-collateralization and trading methods triggered algorithmically. The system is based on three types of financial instruments. The main token bitCHF is the crypto-currency. Share and convertible bond are designed to provide investors with revenues and to control the price of the bitCHF currency on the other hand. The price spread between buy and sell prices and small transaction fees will provide additional collaterals to the system.

Collaterals backing up the value of the stable coin are collected with Ether. The productive version would transfer some amount of collaterals to another USD, EUR, gold, … backed stablecoins in order to reduce the risk of price drops of cryptocurrencies and the danger of under-collateralization. 

The prototype for bitCHF has been implemented in Solidity programming language as ERC20 token and launched on Ethereum Rinkeby test Blockchain. It is accessible for everyone and ready for evaluation.

***

## System Architecture

### Financial instruments

*  bitCHF currency - crypto-currency which replicates the value of the Swiss Franc currency.
> Implemented as exchangable and tradable ERC20 token
* bitCHF share - token for investors which periodically distributes dividends
> The productive version will be implemented as exchangeable and tradable ERC20 token. Shares will be sold during ICO. The holder of the share will periodically get right to collect dividends. The amount of dividend is dependent to the collateralization level. 
* bitCHF convertible bond - asset designed to help controlling the price of the cryptocurrency
> The productive version will be implemented as exchangeable and tradable ERC20 token. In case of significant price drop the contract is selling bonds with discount price payed in bitCHF. Collected bitCHF's are destroyed. When the price is back to the target value of 100% the holder of the bond is can convert the bond to bitCHF with the nominal value of 100% plus some amount of shares.

### Money pools
* Collaterals : 90% of all incomes
> Financial resources backing up the value of the stable coin. 
* Investments
> Financial Resources collected during the ICO (Initial Coin Offering). 
* Operations : 5% of all incomes
> Financial Resources securing the system manitenance and development
* Dividends : 5% of all incomes
> Financial Resources payed back to the shareholders


### Financial Incomes
* Selling, buying bitCHF with spread
> The System is constantly selling bitCHF with a price of 102% of CHF. On the other hand the system will be buying back bitCHF with a price lower than 98% of CHF. The spread between buy and sell price provides added financial value to the system.
* Transaction fee 0.2%
> A small transaction fees of around 0.2 % will provided additional financial resources to the system.
For example if the bitCHF holder is selling 1000 bitCHF, 2 CHF (0.002 * 1000) will be collected by the system in Ether.
* Tax on dividends 20%
> Dividends will be payed in bitCHF, but collecting dividends will be taxed with Ether (20% in the demo version).
For example. The dividend money pool is not empty and dividends will be distributed (once a week in the demo version). Let's say the share holder is allegeable for getting 100 bitCHF of dividends. He will have to pay 20 CHF (0.2 * 100) in Ether in order to collect the dividend. 
* Tax on Bonds conversion 20% of the gain
> In case the price came back to 100% after a drop and the holder of a dividend is allegeable for converting the Bond to bitCHF and share, the tax of 20% in Ether will be payed during the conversion process. For Example if the Price drops to 90% and the user buys a Bond with a discount Price of 70% which is 63% (0.7*90%). In case the price comes back to 100% the bond holder earns 37%. The win is taxed with 7.4% (0.2 *37%) during the conversion process. The tax is to be payed in Ether.

### External Interfaces

* Exchange rates
> ETH/USD and CHF/USD echange rates are provided by the chainlink:
https://docs.chain.link/docs/ethereum-addresses#mainnet
* Price of bitCHF
> The current price will be provided by the trading platform. In the demo version we have implemented a price simulator which moves the price from 97% to 103% of CHF and back during one hour.

## Price stabilisation methods

* Increasing price
> The system is constantly selling bitCHF with a price of 102% CHF. Arbitrage possibilities will assure that the price will not significantly exceed the level of 102%.
* Falling price
> Based on the Quantity Theory of Money which ties long-run price levels to the supply and demand for money the system is reducing the amount of bitCHF in case of price drops. The system is monitoring not only the price but also the trading volume. In case of price drops, under 98% of CHF and relatively small trading volume System buys bitCHF with a price  5% higher than the current market price using its collaterals. In case of price drops accompanied with relatively big trading volume, the system is additionally selling convertible bonds. All bitCHF's collected by the system are being destroyed and so the supply of bitCHF is reduced which will cause 
the raise of the price. Trend monitoring methods from technical analysis like MACD (Moving Average Convergence Divergence), RSI (Relative Strength Index) or  VPT (Volume Price Trend Indicator) will be used to find the optimal number of coins to buy,  number of offered convertible bonds and related price discounts. In a long-run when historical data are available AI (Artificial Intelligence) algorithms can be implemented in order to find the best parameters.    
