# BAETAVERSE REST API Documentation

Description of BATAVERSE API Server

You can also check here, [BAETABERSE-Swagger](http://rest.baetaverse.com/api-docs)


## Overview

| URL | Method | Bearer Token | Description |
| :--- | :---: | :---: | :--- |
| [`/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get--router) | **GET** | No | Simple index page, Response data is "Hello World" |
| [`/api/auth/signup/owner`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiauthsignupowner-router) | **POST** | No | Create instance to OWNER table and Respond created owner email and name |
| [`/api/auth/signup/forwarder`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiauthsignupforwarder-router) | **POST** | No | Create instance to FORWARDER table and Respond created forwarder email and name |
| [`/api/auth/login/owner`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiauthloginowner-router) | **POST** | No | If email and password are true, Respond new owner token for authorization |
| [`/api/auth/login/forwarder`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiauthloginforwarder-router) | **POST** | No | If email and password are true, Respond new forwarder token for authorization |
| [`/api/auth/token`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apiauthtoken-router) | **GET** | Any | Verify any user bearer token and respond status code about token authorization |
| [`/api/auth/token/owner`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apiauthtokenowner-router) | **GET** | Owner | Verify owner user bearer token and respond status code about token authorization |
| [`/api/auth/token/forwarder`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apiauthtokenforwarder-router) | **GET** | Forwarder | Verify forwarder user bearer token and respond status code about token authorization |
| [`/api/hscode/{CODE}`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apihscodecode-router) | **GET** | Any | Respond HSCode information about parameter {code}, Server works as proxy server |
| [`/api/requests`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequests-router) | **GET** | Owner | Respond quote requests, that are matched with user token |
| [`/api/requests`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apirequests-router) | **POST** | Owner | Create instances to REQUESTS and GOODS table, After then respond created quote request and goods data |
| [`/api/requests/{ID}`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestsid-router) | **GET** | Owner | Respond matched quote request and goods data with parameter {ID} |
| [`/api/requests/{ID}/quotations`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestsidquotations-router) | **GET** | Owner | Respond matched forwarder quotations with parameter {ID} |
| [`/api/requests/list`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestslist-router) | **GET** | Forwarder | Respond all quote request | 
| [`/api/quotations/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apiquotations-router) | **GET** | Forwarder | Respond quotation, that are matched with user token |
| [`/api/quotations/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiquotations-router) | **POST** | Forwarder | Create instances to QUOTATION table, After then respond forwarder information, request and goods data |
| [`/api/quotations/{ID}`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apiquotationsid-router) |  **GET** | Any | Respond matched quotation info, forwarder info, request and good data |
| [`/api/reviews/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apireviews-router) | **GET** | Any | Respond matched review data with user token |
| [`/api/reviews/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apireviews-router) | **POST** | Owner | Create instances to REVIEW table, After then respond forwarder info, owner info, request info and quotation info |
 


<br>

## GET `/` Router

- [ ] Request body

- [ ] Bearer token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```html
>Hello world!
>```

<br>

`"status": 200`

<br>

------------------

## POST `/api/auth/signup/owner` Router

- [x] Request body

- [ ] Bearer token


**Request Body**
>```typescript
>interface body {
>    "email": string,
>    "password": string,
>    "name": string,
>    "phone_number": string
>}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "email": string,
>    "name": string
>}
>```

<br>

`"status": 200 | 400`

<br>

## POST `/api/auth/signup/forwarder` Router

- [x] Request body

- [ ] Bearer token


**Request Body**
>```typescript
>interface body {
>    "email": string,
>    "password": string,
>    "name": string,
>    "phone_number": string
>    "corporation_name": string
>    "corporation_number": string
>}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "email": string,
>    "name": string
>}
>```

<br>

`"status": 200 | 400`

<br>

## POST `/api/auth/login/owner` Router

- [x] Request body

- [ ] Bearer token


**Request Body**
>```typescript
>interface body {
>    "email": string,
>    "password": string,
>}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "token": string
>}
>```

<br>

`"status": 200 | 400 | 403`

<br>

## POST `/api/auth/login/forwarder` Router

- [x] Request body

- [ ] Bearer token


**Request Body**
>```typescript
>interface body {
>    "email": string,
>    "password": string,
>}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "token": string
>}
>```

<br>

`"status": 200 | 400 | 403`

<br>

## GET `/api/auth/token` Router

- [ ] Request body

- [x] Bearer **Any** token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string
>}
>```

<br>

`"status": 200 | 401 | 409`

<br>

## GET `/api/auth/token/owner` Router

- [ ] Request body

- [x] Bearer **Owner** token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string
>}
>```

<br>

`"status": 200 | 401 | 409`

<br>

## GET `/api/auth/token/forwarder` Router

- [ ] Request body

- [x] Bearer **Forwarder** token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string
>}
>```

<br>

`"status": 200 | 401 | 409`

<br>

------------------

## GET `/api/hscode/{CODE}` Router


- [ ] Request body

- [x] Bearer **Any** token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "hscode": string[]
>}
>```

<br>

`"status": 200 | 202 | 400`

<br>

------------------

## GET `/api/requests` Router


- [ ] Request body

- [x] Bearer **Owner** token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "selectedRequests": Request[]
>}
>```


**QuoteRequest**
>```typescript
>interface Request {
>    "id": number,
>    "trade_type": string,
>    "trade_detail": string,
>    "forwarding_date": number,
>    "departure_country": string,
>    "departure_detail": string,
>    "destination_country": string,
>    "destination_detail": string,
>    "incoterms": string,
>    "closing_date": number,
>    "created_at": number
>}
>```


<br>

`"status": 200`

<br>

## POST `/api/requests` Router


- [x] Request body

- [x] Bearer **Owner** token


**Request Body**
>```typescript
>interface body {
>    "quoteRequest": ReqRequest,
>    "goodsRequests": ReqGoods[]
>}
>```


**QuoteRequest**
>```typescript
>interface ReqRequest {
>    "trade_type": string,
>    "trade_detail": string,
>    "forwarding_date": number,
>    "departure_country": string,
>    "departure_detail": string,
>    "destination_country": string,
>    "destination_detail": string,
>    "incoterms": string,
>    "closing_date": number
>}
>```


**GoodsRequest**
>```typescript
>interface ReqGoods {
>    "name": string,
>    "price": number,
>    "weight": number,
>    "standard_unit": string,
>    "hscode": string
>}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "createdRequest": Request,
>    "createdGoods": Goods[]
>}
>```


**CreatedRequest**
>```typescript
>interface Request {
>    "id": number,
>    "trade_type": string,
>    "trade_detail": string,
>    "forwarding_date": number,
>    "departure_country": string,
>    "departure_detail": string,
>    "destination_country": string,
>    "destination_detail": string,
>    "incoterms": string,
>    "closing_date": number,
>    "created_at": number
>}
>```


**CreatedGoods**
>```typescript
>interface Goods {
>    "id": number,
>    "name": string,
>    "price": number,
>    "weight": number,
>    "standard_unit": string,
>    "hscode": string
>    "created_at": number
>}
>```


<br>

`"status": 200`

<br>

## GET `/api/requests/{ID}` Router


- [ ] Request body

- [x] Bearer **Owner** token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "selectedRequest": Request,
>    "selectedGoods": Goods[]
>}
>```


<br>

`"status": 200`

<br>

## GET `/api/requests/{ID}/quotations` Router


- [ ] Request body

- [x] Bearer **Owner** token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "Quotation": Quotation[],
>    "selectedGoods": Goods[]
>}
>```


**Quotation**
>```typescript
>interface Quotation {
>    "id": number,
>    "ocean_freight_price": number,
>    "inland_freight_price": number,
>    "total_price": number,
>    "total_price": number,
>    "estimated_time": number
>    "created_at": number
>    "forwarder": Forwarder,
>}
>```


>```typescript
>interface Forwarder {
>    "name": string,
>    "phone_number": string,
>    "corporation_name": string,
>    "corporation_number": string,
>}
>```


<br>

`"status": 200`

<br>


## GET `/api/requests/list` Router

- [ ] Request body

- [x] Bearer **Forwarder** token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "selectedRequests": Request[]
>}
>```


<br>

`"status": 200`

<br>

## GET `/api/quotations` Router

- [ ] Request body

- [x] Bearer **Forwarder** token

**Request Body**
>```typescript
>interface body {}
>```

**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "Quotation": Quotation[]
>    "selectedGoods": Goods[]
>}
>```


**Qoutation**
>```typescript
>interface Quotation {
>    "id": string,
>    "ocean_freight_price": number,
>    "inland_freight_price": number,
>    "total_price": number,
>    "estimated_time": number,
>    "created_at": number,
>    "forwarder": {
>        "name": string,
>        "phone_number": string,
>        "corporation_name": string,
>        "corporation_number": string,
>    },
>    "requests": {
>        "id": number,
>        "trade_type": "test00",
>        "trade_detail": string,
>        "forwarding_date": number,
>        "departure_country": string,
>        "departure_detail": string,
>        "destination_country": string,
>        "destination_detail": string,
>        "incoterms": string,
>        "closing_date": number,
>        "created_at": number,
>    }
>}
>```

<br>

`"status": 200`

<br>

## POST `/api/quotations` Router

- [x] Request body

- [x] Bearer **Forwarder** token


**Request Body**
>```typescript
>interface body {
>    "ocean_right_price": number,
>    "inland_freight_price": number,
>    "total_price": number,
>    "estimated_time": number,
>    "request_id": number
>}
>```

**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "Quotation": Quotation[]
>    "selectedGoods": Goods[]
>}
>```

<br>

`"status": 200`

<br>

## GET `/api/quotations/{id}` Router

- [ ] Request body

- [x] Bearer **Any** token

**Request Body**
>```typescript
>interface body {}
>```

**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "Quotation": Quotation[]
>    "selectedGoods": Goods[]
>}
>```

<br>

`"status": 200`

<br>

## GET `/api/reviews` Router

- [ ] Request body

- [x] Bearer **Any** token

**Request Body**
>```typescript
>interface body {}
>```

**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "Review": Review[]
>    "selectedGoods": []
>}
>```

<br>

`"status": 200`

<br>

**Review**

>```typescript
>interface Review: {
>    "score": number,
>    "message": string,
>    "forwarder": {
>        "name": string,
>        "corporation_name": string,
>    },
>    "owner": {
>        "name": string,
>    },
>    "requests": {
>        "id": number,
>        "trade_type": string,
>        "trade_detail": string,
>        "forwarding_date": number,
>        "departure_country": string,
>        "departure_detail": string,
>        "destination_country": string,
>        "destination_detail": string,
>        "incoterms": string,
>        "closing_date": number,
>        "created_at": number,
>    },
>    "quotation": {
>        "id": number,
>        "ocean_freight_price": number,
>        "inland_freight_price": number,
>        "total_price": number,
>        "estimated_time": number,
>        "created_at": number,
>    }
>}


## POST `/api/reviews` Router

- [x] Request body

- [x] Bearer **Owner** token

**Request Body**
>```typescript
>interface body {
>    score: number,
>    message: string,
>    quotation_id: number,
>    request_id: number
>}
>```

**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "Review": Review[]]
>}
>```

<br>

`"status": 200`

<br>
