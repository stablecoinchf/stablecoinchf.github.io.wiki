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
> The productive version will be implemented as exchangable and tradable ERC20 token. Shares will be sold during ICO. The holder of the share will periodically get right to collect dividends. The amount of dividend is dependent to the colleterization level. 
* bitCHF convertible bond - asset designed to help controlling the price of the cryptocurrency
> The productive version will be implemented as exchangable and tradable ERC20 token. In case of signifficant price drop the contract is selling bonds with discount price payed in bitCHF. Collected bitCHF's are destroyed. When the price is back to the target value of 100% the holder of the bond is getting back the nominal value of 100% plus some amount of shares.

### Money pools
* Collaterals
> blablabla
* Investments
> blablabla
* Operations
> blablabla
* Dividends
> blablabla

### External Interfaces

* Exchange rates
> blablabla
* Price
> blablabla

## Price stabilisation methods

* Increasing price
> blablabla
* Falling price
> blablabla

