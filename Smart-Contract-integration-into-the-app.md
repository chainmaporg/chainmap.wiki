### Smart Contract interaction overview

First the Smart Contract should be deployed to the net. The net could be local, TestNet or MainNet. Each contract is assigned with a unique address after the deployment. The application must have access this address to make calls - the address should be hard-coded into some config file or stored in DB.

Interaction with a Smart Contract requires a transaction. The app needs to create a transaction object, submit it to the net and track the transaction execution status. Every transaction has its own unique hash assigned.

Every user who has an address (account) within the net can make calls to a Smart Contract if it allows to. So either an application or particular user must have its own account.

### Deploy smart contract

