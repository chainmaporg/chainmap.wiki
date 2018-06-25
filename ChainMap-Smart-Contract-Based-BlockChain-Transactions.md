[Smart Contract Design](https://github.com/lianran/ChainMap_SmartContract)

# Rules of ChainMap Smart Contracts
Smart Contract gives storage(distributed ledger) and functions for support customer's immutable record needs. Also we got a chance to rank our system.

# Token allocation
* What type of token - NRC20, supported in Nebulas Smart Contract Network.
* Total 2billion utility CMAP tokens
* The community shall take 50% of the total tokens (for all developers) Other portions are for investors and teams.
* Where does the token come from - Self issued (from community pool) fixed number (2B).
* How to earn token - Post/Answer/Vote
  * var Diamond = new BigNumber(200); (200 tokens)
  * var Gold = new BigNumber(100);
  * var Silver = new BigNumber(50);
  * var Brozen = new  BigNumber(25);

  Each level of question shall earn different level of tokens. All posters, Answers(based on ranking) and Voters may get tokens.

* How to buy token - TODO (exchange)
* How to sell token - TODO (exchange)
* How to use the token - Buy training materials, reward helpers, get event discounts etc.
![Token Economics](https://github.com/chainmaporg/cmp/blob/master/cmap_token.png)
# ChainMap Wallet (CMAP)
* ChainMap Community Pool Wallet - Pre set wallet (fixed admin address)
* User Account Wallet - Dynamically created (from ChainMap web)

# Smart Contract Execution

Smart Contract enabled transactions include 4 functions. Only the reward-all transaction triggers the payment. Others shall be called through API and store in BlockChain data structure (of Smart Contract).

In ChainMap the main business logic is in the JavaScript file which can be executed by node.js.

* Way to call - NebPay
* Cost to call - TODO (gas price)
* How to validate - (use web wallet)



# Way to invoke Smart Contract
1. https://medium.com/nebulasio/how-to-build-a-dapp-on-nebulas-part-1-da4eaf9399bc
2. http://nebulearn.com/official-docs/smart-contracts/
3. NebPay call: https://github.com/nebulasio/nebPay/blob/master/doc/NebPay_Introduction.md#call



* What is the limitation

# Chainmap Logic
* Post Challenge
* Post Answer
* Post Vote
* Close the deal - Poster accepts the answer(rewards all)
Contracts defined here: https://github.com/lianran/ChainMap_SmartContract





