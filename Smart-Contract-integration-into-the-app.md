### Smart Contract interaction overview

First the Smart Contract should be deployed to the net. The net could be local, TestNet or MainNet. Each contract is assigned with a unique address after the deployment. The application must have access this address to make calls - the address should be hard-coded into some config file or stored in DB.

Interaction with a Smart Contract requires a transaction. The app needs to create a transaction object, submit it to the net and track the transaction execution status. Every transaction has its own unique hash assigned.

Every user who has an address (account) within the net can make calls to a Smart Contract if it allows to. So either an application or particular user must have its own account.

### Call Smart Contract function

Ans abstract NebPay call looks like this:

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

#### Example

A Smart Contract is deployed at the address `n1SQe5d1NKHYFMKtJ5sNHPsSPVavGzW71Wy` and we want to call its function `AnswerChallenge` with 3 arguments:

* challengeId
* answerId
* answer

Then the call will look like the following:

```javascript
var NebPay = require("nebpay");
var nebPay = new NebPay();

var challengeId = 'ChallengeId';
var answerId = 'AnswerId';
var answer = 'Answer';

var txSerialNumber = nebPay.call(
    'n1SQe5d1NKHYFMKtJ5sNHPsSPVavGzW71Wy',
    0, // Not sure about the value, but probably should be 0 for smart contracts
    'AnswerChallenge',
    JSON.stringify([challengeId, answerId, answer]),
    { listener: txCallback(scope) }
);
```

There are 2 ways to verify if the call was successfull:

1. Provide a call-back function to the `netPay.call()` method last argument
2. Call the nebPay directly

Example of a callback function:

```javascript
function txCallback(scope) {
    return function (data) {
        console.log('tx callback', data);
        console.log('tx callback hash', data.hash);
    }
}
```

Example of a direct nebPay call:

```javascript
nebPay.queryPayInfo(serialNumber,{debug: enableDebug}) //search transaction result from server (result upload to server by app)
    .then(function (data) {
        console.log('tx callback', data);
    })
    .catch(function (err) {
        console.log(err);
    });
```

In both cases the structure of the data JSON is the following:

```json
//query failed
{
    "code": 1,  
    "data": {},
    "msg": "payId ZBTSkk74dB4tPJI9J8FDFMu270h7yaut get transaction error"
},
//query succeed
{
    "code": 0,
    "data": {
        "data": null,
        "contractAddress": "",
        "type": "binary",
        "nonce": 136,
        "gasLimit": "30000",
        "gasUsed": "20000",
        "chainId": 1001,
        "from": "n1JmhE82GNjdZPNZr6dgUuSfzy2WRwmD9zy",
        "to": "n1JmhE82GNjdZPNZr6dgUuSfzy2WRwmD9zy",
        "value": "1000000000000000000",
        "hash": "f9549a5c01f50f372607b9fd29bf15d483246578f6cc7008d6e2a537920802e6",
        "gasPrice": "1000000",
        "status": 1,
        "timestamp": 1525508076
    },
    "msg": "success"
}
```

### NebPay call options

The NebPay method call can be provided with the options as the last argument. The options is a JSON with the structure described [here](https://github.com/nebulasio/nebPay/blob/master/doc/NebPay_Introduction.md#call).