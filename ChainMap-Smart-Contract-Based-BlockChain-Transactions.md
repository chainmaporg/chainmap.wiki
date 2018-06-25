[Smart Contract Design](https://github.com/lianran/ChainMap_SmartContract)

# Token allocation
* What type of token - NRC20
* The community shall take 1B-50% of the tokens (for all developers) Other portions are for investors and teams.
* Where does the token come from - Self issued (from community pool) fixed number (2B).
* How to earn token - Post/Answer/Vote
  * var Diamond = new BigNumber(200); - 200 tokens.
  * var Gold = new BigNumber(100);
  * var Silver = new BigNumber(50);
  * var Brozen = new  BigNumber(25);

  Each level of question shall earn different level of tokens. All posters, Answers(based on ranking) and Voters may get tokens.

* How to buy token - TODO (exchange)
* How to sell token - TODO (exchange)
* How to use the token - Buy training materials, reward helpers, get event discounts etc.

# ChainMap Wallet (CMAP)
* ChainMap Community Pool Wallet - Pre set wallet (fixed admin address)
* User Account Wallet - Dynamically created (from ChainMap web)

# Smart Contract Execution
* Way to call - NebPay
* Cost to call - TODO (gas price)
* How to validate - (use web wallet)
* How to upgrade - TOKNOW (upgrade)
* What is the limitation - TOKNOW

# Way to invoke Smart Contract
* curl
* NebPay
===
register: function() {
        if (this.registerAddress != "") {
          var to = "n1xVREuGzJUbUosWv43xcpSeBXcVdPkePC6"
          var value = 0
          var callFunction = "register"
          var callArgs = JSON.stringify([this.registerAddress])
          var options = {

          }
          var serial = this.nebPay.call(to, value, callFunction, callArgs, options)
        } else {
          alert("Input a valid token address!")
        }

      }
====
* What is the limitation

# Chainmap Logic
* Post Challenge
* Post Answer
* Post Vote
* Close the deal - Poster accepts the answer(rewards all)
Contracts defined here: https://github.com/lianran/ChainMap_SmartContract





