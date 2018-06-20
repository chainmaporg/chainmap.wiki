# Introduction
Blockchain is making a biggest revolution since the invention of internet. It is enabling the value network over the internet. And Blockchain is changing almost all industry. We have seen that Blockchain developer demand is high(in the millions globally) while the talents are lacking. Deveelopers need a road for success with learning, contribution and rewards. ChainMap tried to fulfil the gap and provide unique services for:
*  Personalised learning
*  Industry use case solution map
*  Talent match and engagement

![Job Demand](https://github.com/chainmaporg/chainmap/blob/master/design/job-demand.jpg)
ChainMap.org - the Blockchain developer community, is has entities (such as developer and event) and transactions among entities. The design goal for ChainMap service is to have 100% developer focus, with the guidance for their freedom. The community shall be more valuable by encouraging as many entity transactions as possible. If we treat the community as the forest, then the transactions are breaths of the trees and the circulation of nutrition, and from these there come the green forest. 

# Entity and Entity Transactions

**Entity** is the most important concept in the Chainmap community design and the **Developer** entity is the most important entity we care. All the activities are designed around **Developer** entity. We want the entity to generate positive transactions (with other entities) and see the progress (to the freedom) of the growth and see the rank higher and rewards better.

![ChainMap Entities](https://github.com/chainmaporg/chainmap/blob/master/design/chainmap-entities.jpg)

And transactions are recorded in ChainMap distributed ledger. Each transaction shall invoke a smart contract execution for the value transferring to be done. The example transaction and reward flow for a Job posting:
1. Company entity(A) posts a Job posting entity(B)
2. Entity A was rewarded by x1 CMAP token when the post was done
3. Developer entity(C) starts to see the Job Posting(B), for each view, B gets x2 CMAP token
4. Developer entity(C) takes the job, B get x3 CMAP tokens and C gets x4 CMAP tokens

So in the example above all the transactions happened which are positive for the community, the entity gets some incentive tokens x1/x2/x3/x4. Some contributes bigger, for example x4 shall be bigger than x2.

![ChainMap Ledger](https://github.com/chainmaporg/chainmap/blob/master/design/chainmap-ledger.jpg)

## Example of transactions
* Developer open the training materials to learn how to do dAPP build.
* Developer post a link for certain blockchain use case solution.
* Company Post a job
* etc.

## Type of transactions
Reward Types
* Community sponsored transactions such as an event was like by the developer
* Individual sponsored transactions such as an developer takes one class and pay token to the teacher

Community sponsored token pool
* Every x mins(e.g. 10 mins) community shall certain amount of tokens
* The token shall reward to all the contributors during this time window
* We can use the similar way of BitCoin token reduction mechanism

Individual sponsor tokens
* Individual pay the other party when the individual get direct benefit from that party
* The pay is defined in the smart contract based on categories of the trabsactions (e.g. take a course etc.)

Usage of the transactions
* Transactions are timestamped and immutable.
* These transactions shall contribute to the ranking of the system entities.


# Smart Ranking
The ChainMap shall define in a separated documentation for its ranking algorithm, we like to make it patterned.

# System Design Architecture

There shall be a few layers for the system. The chainmap.org web UI shall generate entity transactions and the backend shall include ChainMap backend data and logic plus the blockchain framework ChainMap shall rely on.

**UI** - This layer shall act as dAPP layer and token client (wallet) and shall enable the user experience (UI) of the transactions. For example, it shall allow a company to post the job in the community. And also reward the job taker (developer) the token when the job is done. dApp Browser interact with the backend services.

**Services** - This layer shall act as the backend logic controller and shall enable the backend transactions and smart contract integration including record transactions in the distributed ledger. For example the job posting transaction shall be handled by smart contract and record in BlockChain. The service layer is the query layer for backend objects. The service shall handle content storages - this should not be confused with BlockChain transaction storage (distributed ledger).

**Smart Contract** - This is the core of the BlockChain. Based on the framework we shall be using (e.g. Nebulas). We shall be using the language (e.g. Javascript) and write the smart contract variables and functions and record in blockchain to be executed within the framework when the trigger happens. The consensus rules shall depends on the smart contract framework(e.g. Nebulas or Etherum) we shall be using. The Services shall use Smart Contract API to interact with the BlockChain. All the Smart Contracts can be queried at later stage from the network explorer.

**Storage and P2P Network** - BlockChain storage shall depends on the blockchain framework. These are for distributed ledger transactions.

# Incentive
ChainMap shall issue its own utility tokens. Using Nebulas token wallet, users can create tokens based on NRC 20 protocol only by filling in some basic information, and users can also add all NRC 20 tokens to the wallet, check the balance and transfer to others. (Example: http://nastokenwallet.com/). The [Article](http://www.nasforce.io/index.php?c=read&id=59&page=1) Explains the NRC20 token and the usage in Nebulas network.

Principals

* Fixed number of tokens (1billion)
* Each time slot (10 mins) have a pool of tokens to be rewarded to the transactions
* Encourage early adoption by offering free tokens to users (such as developers)
* Reward more on top quality contents (based on smart ranking)
* Non-human entities also gets rewards (for example search engine)

# Sequence for components

One typical workflow can be described using the example of job posting.
![Job Posting Flow](https://github.com/chainmaporg/chainmap/blob/master/design/job-posting-sequence.jpg)

### (Step-1) Site->Site: company post jobs
The site UI shall allow the registered company (actually, one special type of developer entity) post their jobs using the format defined by the DB schema. The site shall use POST command to post the message into the Job Service.

### (Step-2) Site->JobService: store contents
The backend service, to be specific, the JobService shall get the request and do the service part of the work which is validate the request and store the data into the content DB.

### (Step-3) JobService->DB: store job in DB
Store the data into the database (MySQL) for query later by services.

### (Step-4) JobService->SmartContract: transaction accounting
The entity transaction (developer->post) shall be recorded in the blockchain.

### (Step-5) SmartContract->Entity: reward token for the company
The smart contract shall trigger the execution of the reward logic. And the smart contract can be seen publicly in the Chain infrastructure we are building up (Nebulas). And it is immutable.

# Token and Wallet operation
To enable the dAPP through browser which is essentially the wallet operation on tokens, we may need to leverage the wallet enabled plugin to send transactions. 

# References

**General**
* [https://incentive.nebulas.io/dapps-board.html#1](Nebulas Challenge Dashboard)
* [Article on smart contract comparison](https://medium.com/tooploox/nebulas-javascript-meets-smart-contracts-b3e318e3bd18)

**Nebulas training**
* [Nebulas Learn](http://nebulearn.com/)
* [Tutorial - send transaction over Nebulas Network](https://github.com/nebulasio/wiki/blob/master/tutorials/%5B%E4%B8%AD%E6%96%87%5D%20Nebulas%20101%20-%2002%20%E5%8F%91%E9%80%81%E4%BA%A4%E6%98%93.md)
* [Nebulas wallet extension](https://github.com/nebulasio/WebExtensionWallet/blob/master/resources/download-from-fithub.png)
* [Nebulas developer info](https://nebulas.io/developers.html)
* [Install Nebulas](https://github.com/nebulasio/wiki/blob/master/tutorials/%5BEnglish%5D%20Nebulas%20101%20-%2001%20Installation.md)
* [Netbulas Integration](https://github.com/nebulasio/wiki/blob/master/tutorials/%5BEnglish%5D%20Nebulas%20101%20-%2005%20Interacting%20with%20Nebulas%20by%20RPC%20API.md)
[Nebulas JavaScript Integration](http://nebulearn.com/official-docs/neb-js/)

[Netbulas Docs, about smart contract] (https://github.com/chainmaporg/cmp/wiki/Docs-about-Nebulas)


**Examples**
* [Nebulas - Share song dAPP](https://nebulasound.github.io/)
* [Example of Nebulas dAPP for red-packets](https://github.com/Xuxue1/red-packets)
* [Example of Nebulas dAPP for job-offering](https://app.fair-contracts.com/#/pages/offers)
* [Example of Smart Contract lookup](https://explorer.nebulas.io/#/tx/04222aa816c36a7895efd59256f4f2844fae253064ebc40c155266e3d6cc5220)
* [Example of netpay dAPP - super-dictionary](https://github.com/15010159959/super-dictionary)






 