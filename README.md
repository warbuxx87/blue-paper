# Arbitrage Market Protocol

### High Level Conceptual Overview

Ryan Breen
November 5, 2017

## Key Points
* A trust-less open protocol designed to monetize coin-price inefficiencies among fragmented centralized & decentralized exchanges.

* Seamless - node to node – decentralized arbitrage to make low-risk returns on more than 1700 tokens and growing. 

* An inversion of the traditional hedge fund model from crowdsourced liquidity - distributed economics  with no need to hedge returns to fiat.

* The Arbitrage Market  Protocol injects liquidity at the public and private node exchange level without taking custody of users funds. 

* Harness proprietary off-chain trading technology to facilitate high-frequency transactions on rapidly expanding decentralized networks with 1.8m pairwise combinations.

* Alkemi's token value derives from the frictionless enablement of hyper scaled liquidity to earn pass-through arbitrage economics to the community.


## How it Works

**User 1:**

* Adam has 5 Bitcoins in his wallet.

* Adam sends his 5 Bitcoins to the AMP smart contract from his wallet.

* The AMP smart contract verifies the validity of Adam’s Bitcoins on the blockchain ledger, if the coins are valid, it creates 5 new proof of asset (POA) tokens called aBTC.

* Adam receives 5 aBTC which represent he has a balance of 5 Bitcoin in the AMP protocol.

* The 5 aBTC Adam has in his wallet, will be how the protocol identifies where to send BTC dividends to, by checking the wallet for its balance on a periodic basis.

**User 2:**

* Emily has 10 Ethereum in her wallet

* Emily sends her 10 Ethereum to the AMP smart contract from her wallet

* The AMP smart contract verifies the validity of Emily’s Ethereum on the blockchain ledger, if the coins are valid, it creates 10 new proof of asset (POA) tokens called aETH.

* Emily receives 10 aETH tokens which represent she has a balance of 10 Ethereum in the AMP protocol.

* The 10 aETH Emily has in her wallet, will be how the protocol identifies where to send ETH dividends to, by checking the wallet for its POA balance on a periodic basis.

### The AMP Protocol - Step 1 Balance Management

* The AMP Protocol takes Adam’s 5 BTC and Emily’s 10 ETH and distributes them through their respective blockchain networks to various decentralized exchange wallets. The wallet destination addresses are hard-coded and white-listed on the AMP smart contract.

* It is not possible for the smart contract’s wallet addresses to be changed without a passing majority vote from the Alkemi token holders.

### The AMP Protocol - Step 2 The Matching Engine

* The AMP matching engine is an off-chain market monitor and order execution engine that watches for price differences across different crypto exchanges.

* In this example the trading engine queries each of the crypto exchange wallets inside the AMP protocol, and discovers that it contains 2.5 BTC and 5 ETH on exchange A, and 2.5 BTC and 5 ETH on exchange B.

* In this example, the matching engine finds a 2% price difference for the amount of 2 ETH present between exchanges A & B.

* When the matching engine finds that the ETH/BTC market pair contains a price difference greater than the trading fee costs between exchange A & B for ETH, it issues:

* buy 2 ETH with BTC order to the lower priced ETH exchange,

* while simultaneously issuing

* sell 2 ETH with BTC order to the higher priced ETH exchange.

* The matching engine verifies that both orders have successfully completed on each exchange, before continuing to Step 3.

### The AMP Protocol - Step 3 The Book Keeper

* The resulting trade execution orders from step 2 nets a trade surplus of an additional .00161 BTC realized gain, or approximately $12.12 USD.

* The protocol then takes the BTC equivalent profit of $12 and immediately sells $6 or 50% worth of the surplus back for ETH on the higher priced ETH exchange.

* The AMP Protocol then takes 33% or $2 worth of both the ETH and BTC profit balances and stores them in Alkemi token shareholders account.

Current Profit Distributions Balances USD equiv:

| AMP Transaction Reserve ETH | AMP Transaction Reserve BTC | Funders BTC Balance Equiv | Funders ETH Balance Equiv | Alkemi Token BTC Balance Equiv | Alkemi Token ETH Balance Equiv |
| --- | --- | --- | --- | --- | --- |
| $.06 USDT | $.06 USDT | $4 USDT | $4 USDT | $2 USDT | $2 USDT |
| 0.5% | 0.5% | 33% | 33% | 16.5% | 16.5% |

### The AMP Protocol Step 4 - Funder Dividends

* After the daily dividend period has completed, the AMP smart contract issues the profit balances for BTC equally to all cryptocurrency wallets that still currently hold an equal or greater aBTC amount that they contained in the previous 24 hr balance snapshot period.

* Since Adam’s wallet had 5 aBTC balance at the last 24 hr snapshot and still has a balance of 5 aBTC at time of the daily dividend distribution he is awarded a dividend.

* Since Adam is currently the only user who holds 5 aBTC POA tokens, he receives 100% of the $4 equiv daily profits of real BTC

* Since Emily is currently the only user who holds 5 aETH POA tokens, she receives the $4 USD equiv daily profits of real ETH.

### The AMP Protocol Step 5 - Alkemi Token holder Dividends

* The Alkemi token holders receive the $2 equiv of ETH and $2 equiv of BTC.

Here’s a rough example of how this works for demonstration purposes.

* The AMP smart contract converts the $2 equiv of ETH and $2 equiv of BTC to $4 USDT

The credits are then issued to Alkemi token holders as follows:

* Alex owns 2 Alkemi Tokens, and receives a dividend of $2 USDT

* Britney owns 1.5 Alkemi Tokens, and receives a dividend of $1.5 USDT

* Charlie owns .5 Alkemi Tokens, and receives a dividend of $0.50 USDT

### Summary of What Happened.

* Adam wins because he received a profit of 33% from the daily profits generated from Bitcoin Arbitrage Transactions in exchange for use of his 5 Bitcoin.

* Since Adam submitted Bitcoins, he received his profit in Bitcoins.

* Emily wins because she received a profit of 33% from the daily profits from the Ethereum arbitrage transactions in exchange for use of her 10 Ethereum.

* Since Emily submitted Ethereum, she received her profit in Ethereum

* Alex, Britney and Charlie win because they each received a collective 33% from the total daily generated profits Alkemi generated, since they bought and held tokens from the Alkemi ICO sale, which funded the creation of the protocol.

* The shareholders are also happy with their investment, because they received regular dividends that often increase in size and volume as the protocol activity grows, across all coin pairs.

* The value of their dividends will increase over time, since the supply of Alkemi tokens cannot increase after the final public ICO round completed.

### The AMP Protocol Step 6 - Return of Funds

* Adam is worried the price of Bitcoin is going to drop so he submits his balance of 5 aBTC to the AMP smart contract.

* The Alkemi smart contract receives a balance of 5 aBTC, and after the appropriate confirmations this triggers the AMP off-chain engine to analyze the AMP Wallet balances for Bitcoin across its exchange wallet network. The protocol selects the best exchange wallet based on current BTC balance to withdrawal the balance from, and executes a withdrawal action from the exchange wallet of 5 BTC and sends it to the AMP smart contract (which is the only wallet it can send to ).

* Upon receiving the amount of 5 BTC from the whitelisted AMP exchange wallet, AMP looks for a matching balance of 5 aBTC received transaction on it’s past transaction ledger, and creates a send order of 5 BTC to the corresponding wallet address that submitted the amount of 5 aBTC.

* Before the outgoing BTC order is confirmed, the balance of 5 aBTC are first destroyed. Once the POA tokens are destroyed, it proceeds to complete the send order of 5 BTC back to Adam’s Bitcoin wallet.
