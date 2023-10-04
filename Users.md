
## Create user

| param                 | description                                           | type          |
| --------------------- | ----------------------------------------------------- | ---------------- |
| email                 | user`s email                                          | sting            |
| phone                 | user`s phone                                          | string           |
| name                  | user`s full name (First Second)                       | string           |
| requestedAmount       | top-up amount                                         | number           |
| paymentCurrencyCode   | top-up currency (EUR)                                 | string           |
| toAddress             | destination crypto adress  (0x11...)                  | string           |


Request:

```http
POST /private-api/user

Date: {{DATE_IN_MS}}
X-API-KEY: {{YOUR_PUBLIC_KEY}}
Authorization: Bearer {{CALCULATED_SIGNATURE}}
Content-type: application/json

{
  "email": "john.doe@elegro.eu",
  "phone": "+447700900594",
  "name": "John Doe",
  "requestedAmount": 100,
  "paymentCurrencyCode": "USD"
  "toAddress": "0x1111111111111111111111111111"
}
```

Response:

```json
{
  "status": "success"
}
```
