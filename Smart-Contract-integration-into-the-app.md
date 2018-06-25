### Smart Contract interaction overview

First the Smart Contract should be deployed to the net. The net could be local, TestNet or MainNet. Each contract is assigned with a unique address after the deployment. The application must have access this address to make calls - the address should be hard-coded into some config file or stored in DB.

Interaction with a Smart Contract requires a transaction. The app needs to create a transaction object, submit it to the net and track the transaction execution status. Every transaction has its own unique hash assigned.

Every user who has an address (account) within the net can make calls to a Smart Contract if it allows to. So either an application or particular user must have its own account.

### Call Smart Contract function

```javascript
var NebPay = require("nebpay");
var nebPay = new NebPay();

var to = SMART_CONTRACT_ADDRESS;
var value = AMOUNT_OF_GAS_TO_PAY_FOR_TRANSACTION;
var callFunction = SMART_CONTRACT_FUNCTION_NAME;
var callArgs = SMART_CONTRACT_FUNCTION_ARGUMENTS_ARRAY;
var options = OPTIONS_TO_SUPPLY;

var txSerialNumber = nebPay.call(to, value, callFunction, callArgs, options);
```

Example:

```javascript
var NebPay = require("nebpay");
var nebPay = new NebPay();

var challengeId = 'ChallengeId';
var answerId = 'AnswerId';
var answer = 'Answer';

var txSerialNumber = nebPay.call(
    'n1SQe5d1NKHYFMKtJ5sNHPsSPVavGzW71Wy',
    0, // Needs to be reviewed
    'AnswerChallenge',
    JSON.stringify([challengeId, answerId, answer]),
    { listener: txCallback(scope) }
);

function txCallback(scope) {
    return function (data) {
        console.log('tx callback', data);
        console.log('tx callback hash', data.txhash);
    }
}
```

The options structure is described [here](https://github.com/nebulasio/nebPay/blob/master/doc/NebPay_Introduction.md#call).