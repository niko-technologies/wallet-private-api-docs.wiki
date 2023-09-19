# Authorization

## General overview

Requests are authorized by adding `Authorization` header with `Bearer` token.

The signature is not required, because no data will be changed or created during GET request, so we don't have to validate the request body and params.

* Example of non-GET request with signature:

```http
POST /example/request

Date: {{DATE_IN_MS}}
X-API-KEY: {{YOUR_PUBLIC_KEY}}
Authorization: Bearer {{CALCULATED_SIGNATURE}}
Content-type: application/json

{
  "key": "value"
}
```

## Creating signature

Signature is created using `sha512` hash encoded in `hex` format.

Example of creating signature in Node.js:

```js
const { createHash } = require("crypto");

const date = 'DATE_IN_MS';
const apiKey = 'YOUR_API_KEY';
const secretKey = 'YOUR_SECRET_KEY';

const body = {
  key: value
}

const encryptedPassword = createHash('sha512').update(secretKey).digest('hex').toUpperCase();
const preparedData = apiKey.toUpperCase() + date + encryptedPassword + JSON.stringify(body);

const signature = createHash('sha512').update(preparedData).digest('hex');

console.log(signature);
```
