# BAETAVERSE REST API Documentation

Description of BATAVERSE API Server


## Overview

| URL | Method | verifyToken | Description |
| :--- | :---: | :---: | :--- |
| [`/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get--router) | GET | No | Simple index page, Response data is "Hello World" |
| [`/test`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-test-router) | GET | Yes | Test page for Bearer token authorization |
| [`/api/auth/signup`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiauthsignup-router) | POST | No | Create instance to User table |
| [`/api/auth/login`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiauthlogin-router) | POST | No | If email and password are true, respond new token |
| [`/api/quote/QuoteRequest`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiquotequoterequest-router) | POST | No | Create instance to Quote table |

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
>```typescript
>interface Response {
>    name: "test",
>    decoded: string | JwtPayload
>}
>```

`status: 200 | 401 | 409`

<br>

## POST `/api/auth/signup` Router

body required

No token required


**Request Body**
>```typescript
>interface body {
>    email: string,
>    password: string,
>    name: string
>}
>```


**Response**
>```typescript
>interface Response {
>    message: string
>}
>```

`status: 200 | 400`

<br>

## POST `/api/auth/login` Router

body required

No token required


**Request Body**
>```typescript
>interface body {
>    email: string,
>    password: string,
>}
>```


**Response**
>```typescript
>interface Response {
>    message: string,
>    token: string | JwtPayload
>}
>```

`status: 200 | 400`

<br>


## POST `/api/quote/QuoteRequest` Router


body required

No token required


**Request Body**
>```typescript
>interface body {
>    id: string,
>    HSCODE: string,
>    COUNTRY: string
>}
>```


**Response**
>```typescript
>interface Response {
>    message: string,
>}
>```

`status: 200 | 400`
