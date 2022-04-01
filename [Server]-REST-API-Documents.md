# BAETAVERSE REST API Documentation

Description of BATAVERSE API Server


## Overview

| URL | Method | verifyToken | Description |
| :--- | :---: | :---: | :--- |
| [`/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#-router) | GET | No | Simple index page, Response data is "Hello World" |
| [`/test`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#test-router) | GET | Yes | Test page for Bearer token authorization |
| [`/api/auth/signup`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#apiauthsignup-router) | POST | No | Create instance to User table |
| [`/api/auth/login`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#apiauthlogin-router) | POST | No | If email and password are true, respond new token |
| [`/api/quote/QuoteRequest`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#apiquotequoterequest-router) | POST | No | Create instance to Quote table |

<br>

## GET `/` Router

No body required

No token required


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```html
>Hello world!
>```

<br>

## GET `/test` Router

No body required

Bearer token required


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typsecript
>interface Response {
>    name: "test"
>    decoded: string | JwtPayload
>}
>```

<br>

## `/api/auth/signup` Router

temptemp


## `/api/auth/login` Router

temptemp


## `/api/quote/QuoteRequest` Router

temptmep

