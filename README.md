# Arbitrage Market Protocol — Blue Paper

> The original Alkemi blue paper (2017) describing the Arbitrage Market Protocol, with supporting architecture diagrams.

**About this repo:** The founding design document for Alkemi, written by me in December 2017. The architecture diagram is in `Alkemi - AMP Diagram.pdf`.

---

<details open>
<summary><b>Original README</b></summary>

# Alkemi Blue Paper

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



# 
![](https://lh3.googleusercontent.com/ZEulr-5C9xE1fC35Xft2bSzKqM6qTPtREk7oIxtYXnV4YMyhLU-hZH7sgN-ekZEJObr_R27-JrUdaq2-uRF_eBWcv1V7B8My_0K3x_H-lyFNAsvNKDA3_rIGG1mkj_goKx8eTlnM)


## **Crowdsourcing Funds**

**Bitcoin Funder 1:**
Adam has 5 Bitcoins in his wallet. 

![](https://lh3.googleusercontent.com/Ef65eIn4GwtCVqvsHG9mbPDB1nSKEraQTUZ43SAjZJnp-HOaGKvMKUdEbPMbVzWniZvqMYRG8FYokYwRu3xiV_sjqX3NLjeCuuW6_TgjGGv_AbPHke-mZMMQbg9YXuXdHrtsOBYn)


Adam sends his 5 Bitcoins to the Alkemi Protocol from his wallet.

![](https://lh4.googleusercontent.com/KIzgZuDNikDHTxU-vw95TuFsVvwuA9rBhmcim5btNZWYlK-um5Uj3_Q5WlQo_f8DAVRnMQlnV_81S6hiS7EqEuiug-dAgjBiOExnrjseXNdUOW_ICo0Nix6tYipp_jnUjE64JqZA)


The Alkemi Protocol verifies the validity of Adam’s Bitcoins on the blockchain ledger, if the coins are valid, it creates 5 new proof of asset (POA) tokens called aBTC.

![](https://lh3.googleusercontent.com/gklyxAHCtPtPNC0xidpW9bvw-A7R9J3goNQGerm0TP_A4oFR4_LKQ0vWsP2bTfdFcxn_x6_pdG8cXrQRS50_RPOarr5IDcaxQYxgyDS1AFEITZA2smMUP7tkC4bJIRXJ381MF7v0)


Adam receives 5 aBTC which represent he has a balance of 5 Bitcoin in the Alkemi Protocol. 

![](https://lh5.googleusercontent.com/Ga41ODA6SCQkdLNI0ldPbZE8RkRy45JoYU48rOxiR2SEj4FuKgrKpuMtXVGfKzLAk0Aqacr8D0CqnYXA3VotMDCC7Nlblt_QzcTT4ynuf0RTrCkN6p3EJmMEA5ZSS0iE95Bk9CSs)


The 5 aBTC Adam has in his wallet, will be how the protocol identifies where to send BTC dividends to, by checking the wallet for its balance on a periodic basis. 

![](https://lh4.googleusercontent.com/rZeD3DlkGhJ2PwX8gL6C240kcEs7AiJekHVczO_axY8iwg5DisFCVlNKJ0Up3BLLWazCnn5_RQK__NEk3QXjxGqir8SLUAVvK368TFfCKBpsY8DW5cQj6HSGLrxStosxN9rjbixX)



## Ethereum Funder 2:

Emily has 10 Ethereum in her wallet

![](https://lh6.googleusercontent.com/F6vjaOhkKE3IeZCO9lW1t_ZV1gerOi0NMwuD33xiziEnDhPOvG-eSkIkdUMP3hX0aE7NvSABc0Qn0j4OAx-N6V_Gps1ke0m7t1R3b6oNi3oYRGghy84mflByw5ZbbeWQq8hqXLjZ)


Emily sends her 10 Ethereum to the Alkemi protocol from her wallet.

![](https://lh3.googleusercontent.com/5HumxijAufHO_vWtKH2GO7UHAZC2LMdcaTosU6BvkiA1983fLup2_ogMdP723VpwRA0J3aN0QuQkS-Lk6dL0az73TSZBif6W5YkaRCKrhsPWUyCVw9iG_ftlczgaO17JmM6Oiirl)


The Alkemi smart contract verifies the validity of Emily’s Ethereum on the blockchain ledger,  if the coins are valid, it creates 10 new proof of asset (POA) tokens called aETH.

![](https://lh4.googleusercontent.com/ctYpn5ZU9Z5K6o5sXO5UJ1SbbVZhw1iEWRbFCjV8l0IH6xpxgGb6mJNULD07NOzGyxK9I66rAwPoWPPURZHPV-AAGg2floBzG7OpSZ7rZ3EB87khj9MUY5Hc8pko9TwlKign_fst)


Emily receives 10 aETH tokens which represent she has a balance of 10 Ethereum in the Alkemi protocol. 

![](https://lh4.googleusercontent.com/j7jBNnt1h2R3_96bW068OclnroE5KFDTY8tazfdkunT857wSXtQsx-ZlQZuARCL5ENnlj76M3akLXg4SDAPoxkUVUgWqgUBOnYT9e4qRiAdbiYjten1H5m6k2luhuMExjJpZYp5u)


The 10 aETH Emily has in her wallet, will be how the protocol identifies where to send ETH dividends to, by checking the wallet for its POA balance on a periodic basis. 


![](https://lh5.googleusercontent.com/PbjLyDOMMWFDrP6dFUD1aYixqV_WgccRXyy-dKBEZ-rVneiDpd19zxc9G1NIxA7j2WvJaY5_6tgTdD018TP9cKxHaDSPpoLmKu0k9_pe4TgQUCiFBifYRXG51XQbksJx-yHIOLV4)



## **Step 1: Balance Management**

The Alkemi Protocol takes Adam’s 5 BTC and Emily’s 10 ETH and distributes them through their respective blockchain networks to various decentralized exchange wallets. The wallet destination addresses are hard-coded and white-listed on the Alkemi Protocol.

![](https://lh3.googleusercontent.com/ObKWGGTC2yHstVZUoI7V2ReyLP4Ap3m1IRIatNKTvvWcZ0TjjDKqZkdnleF7swTsQm9kCXY8nfmelzS3_3L1ye-gEt7v_riqIquVACls836SrZ5NBKrxqArsK9WDsDiISnx7H7NU)


It is not possible for the protocol's wallet addresses to be changed without a passing majority vote from the Alkemi token holders.  

![](https://lh6.googleusercontent.com/CA8xkQ6elG6if8w8ZehY_44NTxuKpDGKssGsNdIh_RoWj6wkDpABJS0nGYD3qicKI-Z7NxfIInfyKG96xeRkEpSAiwzBIpQWAEWCHFLST6FT7JS-E4S0WmNVdAS4Lo59NqjHkIF1)



## **Step 2: The Matching Engine** 

The Alkemi matching engine is an off-chain market monitor and order execution engine that watches for price differences across different crypto exchanges. 
In this example the matching engine queries each of the crypto exchange wallets inside the Alkemi protocol, and discovers that it contains 2.5 BTC and 5 ETH on exchange A, and 2.5 BTC and 5 ETH on exchange B.

![](https://lh4.googleusercontent.com/XO5AEYlWBNWPCm3PJvYVpWW95nja__OyWwsLgdrxpQvcYiy88V35tkHuMYzzJiIK3FwyJqzjnt3zMkj9JrZojALUXF5l20FxuPUfdE0ggfrkEdXYWlXgm-PmeVNCuS6ouwqPS4vs)


In this example, the matching engine finds a 2% price difference for the amount of 2 ETH present between exchanges A & B. 

![](https://lh5.googleusercontent.com/o9oItw95c88k0NhtoR3q_9N0VnZ5SYv92SesCKS3dIwx4YLwXrPpIiX4Sk-_XPvj5Cm3YG1CvoCTrljkJ0G2dr5Ivq2PJLJGSQ5tTp4JO9cwmi4AlZqlnJ0ZCgMs-evBla_SZTxr)


When the matching engine finds that the ETH/BTC market pair contains a price difference greater than the trading fee costs between exchange A & B for ETH, it issues the following orders:


1. Buy 2 ETH with .5 BTC order to the lower priced ETH exchange A, 

while simultaneously issuing


2. Sell 2 ETH for .500161 BTC order to the higher priced ETH exchange B.

The matching engine verifies that both orders have successfully completed on each exchange, before continuing to Step 3. 

![](https://lh6.googleusercontent.com/yQUGNQZ6wpwEhp6Sy8mxXQ9GM5vujLhw0YfvyH8pOEtghFRk_-w_avfyYLzpM-R8G_bNHFXdh0VRn7YCom3nyyaArMndwVX4c3MO0iI5fAjAXMDwGkD8vWIVIpX-JEiS7CPdG4Zu)



## **Step 3: The Book Keeper**

The resulting trade execution orders from step 2 nets a trade surplus of an additional  .00161 BTC realized gain, or approximately $12.12 USD. 

**Current Portfolio Balance**

| **Total Protocol BTC** | **Total Protocol ETH** |
| ---------------------- | ---------------------- |
| 5.00161 BTC            | 10 ETH                 |

![](https://lh4.googleusercontent.com/MH3n3QzbAcyWmi5Wb-1HzuEB02GS4Yq8LxFj9MkoX0D2tfqzxDF_3RE9cr7cyyfRv-XEVpfF9YPeLqKdggMeSXXU2KHluEL18nMUaN08mmcp06Sbf5KdIh7FiwyqejRvoWFRG4uG)


The protocol then takes the BTC equivalent profit of $12 and immediately sells $6 or 50% worth of the surplus back for ETH on the higher priced ETH exchange. 






**Updated Portfolio Balance ( 50 -50 )**

| **Total Protocol BTC** | **Total Protocol ETH** |
| ---------------------- | ---------------------- |
| 5.00085 BTC            | 10.0114 ETH            |


**Initial Profit Balance**

| **Profit in BTC ( USD Equivalent )** | **Profit in ETH ( USD Equivalent )** |           |        |
| ------------------------------------ | ------------------------------------ | --------- | ------ |
| .00085 BTC                           | $6 USD                               | .0114 ETH | $6 USD |


**Scheduled Profit Distributions Balances:**

|                | Alkemi Transaction Reserve ETH | Alkemi Transaction Reserve BTC | Funders BTC Balance Equiv | Funders ETH Balance Equiv | Alkemi Token
BTC Balance Equiv | Alkemi Token
ETH Balance Equiv |
| -------------- | ------------------------------ | ------------------------------ | ------------------------- | ------------------------- | ------------------------------ | ------------------------------ |
| Crypto         | .000114 
ETH                   | 8.5 e-6 
BTC                   | 0.000561 
BTC             | 0.007524 
ETH             | 0.0002805 BTC                  | 0.003762 
ETH                  |
| USD
Equivalent | $.06 USD                       | $.06 USD                       | $4 USD                    | $4 USD                    | $2 USD                         | $2 USD                         |
|                | 1%                             | 33%                            | 33%                       | 33%                       |                                |                                |



## **Step 4: Funder Dividends** 
![](https://lh5.googleusercontent.com/e_lics-WoF6g3vHYeaavYmlBSP6cDtR0iIcqvM8bJGGsh9h5daI0HAszm8ayC7EKZiR62mCF-fhy6NDZw8C252tJR7Czz2KHCVh5hrVBwZNBO_KdHGbSE28buFh78uIN-5CUt2vh)


* Reference Protocol Diagram Attachment To visually follow remaining steps below
** Solid Lines = On-Chain Activity
***   Dotted Lines = Off-Chain Activity 


After the daily dividend period has completed, the Alkemi smart contract issues the profit balances for BTC equally to all wallets that still currently hold an equal or greater aBTC amount that they contained in the previous 24 hr balance snapshot period. 

![](https://lh5.googleusercontent.com/QkSpF9Ak3FkiKAo3C2CVOkO99ImeKRO8jvVPNRQ6Qof10zwsa4GGohUOIpDG11l5DOjz4Y6NyPqH5ZSQ-O3qbPUv6naY6h9cQyHpkNIf86EakWqwE6oFG-t6z2p8BmCyRS___EzO)



- Since Adam’s wallet had 5 aBTC balance at the last 24 hr snapshot and still has a balance of 5 aBTC at time of the daily dividend distribution he is awarded a dividend. 


- Since Adam is currently the only user who holds **5 aBTC** POA tokens, he receives 100% of the $4 equiv daily profits of real .000561 BTC. 


- Since Emily's wallet had 10 aETH balance at the last 24 hr snapshot and still has a balance of 10 aETH at time of the daily dividend distribution she is awarded a dividend. 


- Since Emily is currently the only user who holds **5 aETH** POA tokens, she receives 100% of the $4 equiv daily profits of real .007524 ETH.


## **Step 5: Alkemi Token holder Dividends**

The Alkemi shareholders receive the $2 equiv of ETH and $2 equiv of BTC. 
The credits are then issued to Alkemi token holders as follows: 


![](https://lh5.googleusercontent.com/d8Zdy-2TDEVBJix1rRmgJK-H2f0VLgjloXqcl2BxoRrrGawtMLSknXq7F9zREA4F0zgsPON2abqICgyMptVdXqhx6kTkf96Z9atJLdB_37TC4ntNhe4378pThufCYKkAZcn2-3Pd)


Alex owns **20 Alkemi tokens** which equate to **50%** of the Total Token Supply, and receives a dividend of **$2 USD**, in the equivalent of $1 USD in ETH and $1 USD in BTC.

Britney owns **15 Alkemi tokens** which equate to **37.5%** of the Total Token Supply, and receives a dividend of **$1.5 USD**, in the equivalent of $0.75 USD in ETH and $0.75 USD in BTC.

Charlie owns **5 Alkemi tokens** which equate to **12.5%** of the Total Token Supply, and receives a dividend of **$0.50 USD**, in the equivalent of $0.25 USD in ETH and $0.25 USD in BTC.

## 
## **Step 6: Return of Funds** 

Adam is worried the price of Bitcoin is going to drop so he submits his balance of 5 aBTC to the Alkemi smart contract. 

The Alkemi smart contract receives a balance of 5 aBTC, and after the appropriate confirmations this triggers the Alkemi off-chain engine to analyze the Alkemi Wallet balances for Bitcoin across its exchange wallet network. 

The protocol selects the best exchange wallet based on current BTC balance to withdrawal the balance from, and executes a withdrawal action from the exchange wallet of 5 BTC and sends it to the Alkemi smart contract (which is the only wallet it can send to ).

Upon receiving the amount of 5 BTC from the whitelisted Alkemi exchange wallet, Alkemi looks for a matching balance of 5 aBTC received transaction on it’s past transaction ledger, and creates a send order of 5 BTC to the corresponding wallet address that submitted the amount of 5 aBTC. 

Before the outgoing BTC order is confirmed, the balance of 5 aBTC are first destroyed. Once the POA tokens are destroyed, it proceeds to complete the send order of 5 BTC back to Adam’s Bitcoin wallet.

## **Summary of What Happened.**  

Adam **wins** because he received a profit of 33% from the daily profits generated from Bitcoin Arbitrage Transactions on the Alkemi Protocol in exchange for use of his 5 Bitcoin. 

Since Adam submitted Bitcoins, he received his profit in Bitcoins.

Emily **wins** because she received a profit of 33% from the daily profits from the Ethereum Arbitrage Transactions on the Alkemi Protocol in exchange for use of her 10 Ethereum.

Since Emily submitted Ethereum, she received her profit in Ethereum.

Alex, Britney and Charlie **win** because they each received a collective 33% from the total daily generated profits Alkemi generated, since they bought and held tokens from the Alkemi ICO sale, which funded the creation of the protocol. 

The token holders are also happy with their investment, because they received regular dividends that often increase in size and volume as the protocol activity grows, across all coin pairs. 

The value of their dividends will increase over time, since the supply of Alkemi tokens cannot increase after the final public ICO round completed. 



# Integration with Centralized Exchanges
## **Step 1 - Enable User Deposits**

Exchange Users Participate in the Alkemi Protocol

Like an individual user’s wallet, the exchange’s hot wallet works in the same way. The difference however is that sending funds to the Alkemi Protocol is initiated by individual users on the exchange platform, rather than exclusively the exchange itself. 

![](https://lh3.googleusercontent.com/be7knnNf-z1CScVAG9bQoU24gd6_0lqBYT2Gg1MKlRJ3-dOOH3P2TJGFM5KTP1mQqun6O1N0THo6iFP4ZhHnTAqjWxIgmYlhCyUUFeGb_TixZzwdi8XOYcRUskjg_YfZ8vCop-4g)


The exchange receives POA tokens from the Alkemi Protocol just like any other wallet participant in the system. 


## **Step 2 - Enable Credit System** 

A decentralized credit based system for centralized exchanges powered by Ethereum’s Token Allowance Function, and a multi-consensus Oracle.

![](https://lh4.googleusercontent.com/WdZEkpEjfJCJ8xk43zSEH2wxjrNZBtOxUnrO9ObRAN0ME4yxn6nXNcTX1mNnUDPrCQehnkgI9dIUUZazpssT5a1a4bYxskfmzdfdOdmowR--oeSwX7II0APcz86HgxjoQ59RSzBR)


Consider 2 real world examples of how this system works. 

Take the Gemini Exchange for example. 

When you authorize an ETF transfer from your US bank account, Gemini instantly credits your account on their system so you can start trading even though the funds have not technically cleared. However, Gemini is ok with doing this because they’ve received an electronic guarantee from your bank that the funds have been reserved and will be credited to Gemini’s bank account in a couple of days. The only rule here of course, is that you cannot withdraw your funds or crypto from Gemini until your ETF transfer actually clears the banking system. 

The token allowance feature based on Ethereum essentially works in the same way. The Alkemi protocol utilizes the token allowance function and grants a smart contract authorization to withdraw a token balance from its liquidity pool to the exchange's hot wallet. The exchange then in turn grants Alkemi an instant credit on its books via their internal exchange API so Alkemi can begin trading. The difference here though is that funds do not leave the wallet until they are approved by a smart contract powered by a multi-consensus oracle after it’s time to settle up with the exchange. 

Think of that last step like a pre-authorization when you swipe your credit card at the gas pump. When you swipe your card it checks with your bank to preauthorize an amount of typically $100. It’s not until after you pump your gas which ends up only being $73 that your credit card company actually settles the exact balance with the gas station. 


</details>
