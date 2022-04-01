# BAETAVERSE Server REST API Documents

## Description of API

| URL | Method | verifyToken | Description |
| :--- | :---: | :---: | :--- |
| / | GET | No | Simple index page, Response data is "Hello World" |
| /test | GET | Yes | Test page for Barer token authorization |
| /api/auth/signup | POST | No | Create instance to User table |
| /api/auth/login | POST | No | if email and password are true, respond new token |
| /api/quote/QuoteRequest | POST | No | Create instance to Quote table |