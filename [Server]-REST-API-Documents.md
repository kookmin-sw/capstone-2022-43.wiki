# BAETAVERSE REST API Documentation

Description of BATAVERSE API Server


## Overview

| URL | Method | Bearer Token | Description |
| :--- | :---: | :---: | :--- |
| [`/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get--router) | GET | No | Simple index page, Response data is "Hello World" |
| [`/api/auth/signup`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiauthsignup-router) | POST | No | Create instance to OWNER table and Respond created owner email and name |
| [`/api/auth/login`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apiauthlogin-router) | POST | No | If email and password are true, Respond new token for authorization |
| [`/api/auth/token`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apiauthtoken-router) | GET | Yes | Verify user bearer token and respond status code for token authorization |
| [`/api/hscode/{CODE}`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apihscodecode-router) | GET | Yes | Respond HSCode information about parameter {code}, Server works as proxy server |
| [`/api/requests`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequests-router) | GET | Yes | Respond quote requests, that are matched with user token |
| [`/api/requests`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#post-apirequests-router) | POST | Yes | Create instances to REQUESTS and GOODS table, After then respond created quote request and goods data |
| [`/api/requests/{ID}`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestsid-router) | GET | Yes | Respond matched quote request and goods data with parameter {ID} |
| [`/api/requests/list`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestsid-router) | GET | Yes | Respond all quote request | 
| [`/api/quotations/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestsid-router) | GET | Yes | Respond quotation, that are matched with user token |
| [`/api/quotations/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestsid-router) | POST | Yes | Create instances to QUOTATION table, After then respond forwarder information, request and goods data |
| [`/api/quotations/{ID}`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestsid-router) |  GET | Yes | Respond matched quotation info, forwarder info, request and good data |
| [`/api/reviews/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestsid-router) | GET | Yes | Respond matched review data with user token |
| [`/api/reviews/`](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-REST-API-Documents#get-apirequestsid-router) | POST | Yes | Create instances to REVIEW table, After then respond forwarder info, owner info, request info and quotation info |
 


<br>

## GET `/` Router

- [ ] Request body

- [ ] Beare token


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

## POST `/api/auth/signup` Router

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

## POST `/api/auth/login` Router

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

- [x] Bearer token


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

- [x] Bearer token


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

- [x] Bearer token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "selectedRequests": QuoteRequest[]
>}
>```


**QuoteRequest**
>```typescript
>interface QuoteRequest {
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

- [x] Bearer token


**Request Body**
>```typescript
>interface body {
>    "quoteRequest": QuoteRequest,
>    "goodsRequests": GoodsRequest[]
>}
>```


**QuoteRequest**
>```typescript
>interface quoteRequest {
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
>interface GoodsRequest {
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
>    "createdRequest": CreatedRequest,
>    "createdGoods":: CreatedGoods[]
>}
>```


**CreatedRequest**
>```typescript
>interface CreatedRequest {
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
>interface CreatedGoods {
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

- [x] Bearer token


**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "selectedRequest": CreatedRequest,
>    "selectedGoods":: CreatedGoods[]
>}
>```


<br>

`"status": 200`

<br>
-------------- 내가한거 ---------

## GET `/api/requests/list` Router

**Request Body**
>```typescript
>interface body {}
>```


**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "selectedRequest": CreatedRequest
>}
>```


<br>

`"status": 200`

<br>

## GET `/api/quotations` Router

**Request Body**
>```typescript
>interface body {}
>```

**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "Quotation": Quotation
>    "selectedGoods":: CreatedGoods[]
>}
>```


**Qoutation**
>```typescript
>"Quotation": [
>       {
>            "id": string,
>            "ocean_freight_price": number,
>            "inland_freight_price": number,
>            "total_price": number,
>            "estimated_time": number,
>            "created_at": number,
>            "forwarder": {
>                "name": string,
>                "phone_number": string,
>                "corporation_name": string,
>                "corporation_number": string,
>            },
>            "requests": {
>                "id": number,
>                "trade_type": "test00",
>                "trade_detail": string,
>                "forwarding_date": number,
>               "departure_country": string,
>                "departure_detail": string,
>               "destination_country": string,
>                "destination_detail": string,
>                "incoterms": string,
>                "closing_date": number,
>                "created_at": number,
>            }
>        }
>]
>```

<br>

`"status": 200`

<br>

## POST `/api/quotations` Router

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
>    "Quotation": Quotation
>    "selectedGoods":: CreatedGoods[]
>}
>```

<br>

`"status": 200`

<br>

## GET `/api/quotations/{id}` Router

**Request Body**
>```typescript
>interface body {}
>```

**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "Quotation": Quotation
>    "selectedGoods":: CreatedGoods[]
>}
>```

<br>

`"status": 200`

<br>

## GET `/api/reviews` Router

**Request Body**
>```typescript
>interface body {}
>```

**Response**
>```typescript
>interface Response {
>    "status": number,
>    "message": string,
>    "Review": Review
>}
>```

**Review**

>```typescript
>"Quotation": [
>       {
>            "id": string,
>            "ocean_freight_price": number,
>            "inland_freight_price": number,
>            "total_price": number,
>            "estimated_time": number,
>            "created_at": number,
>            "forwarder": {
>                "name": string,
>                "phone_number": string,
>                "corporation_name": string,
>                "corporation_number": string,
>            },
>            "requests": {
>                "id": number,
>                "trade_type": "test00",
>                "trade_detail": string,
>                "forwarding_date": number,
>               "departure_country": string,
>                "departure_detail": string,
>               "destination_country": string,
>                "destination_detail": string,
>                "incoterms": string,
>                "closing_date": number,
>                "created_at": number,
>            }
>        }
>]
>```


 "Review": [
        {
            "score": 5,
            "message": "dsafdsfsdafsafsadfsadfasdfasdfahsdfoksadfjlkvdnkldavnl;kdvsnq;lkqwenv;lkwqenoprifnweqoivnasdovneioqrngkeqnrgl;kjasdl;kfjaslfjsadlkfjsalkdvnlks;adnv;lkwanelk;erwnl;knadsfl;knsadlk;nv;alksnvl;kdsanv;lksadnvl;",
            "forwarder": {
                "name": "testSignUp2\n",
                "corporation_name": "test"
            },
            "owner": {
                "name": "김현우"
            },
            "requests": {
                "id": 15,
                "trade_type": "test00",
                "trade_detail": "test01",
                "forwarding_date": "2019-04-02T05:10:01",
                "departure_country": "test02",
                "departure_detail": "test03",
                "destination_country": "test04",
                "destination_detail": "test05",
                "incoterms": "test06",
                "closing_date": "2019-04-02T05:13:19",
                "created_at": "2022-05-10T09:45:00.312907"
            }
        },
        {
            "score": 5,
            "message": "dsafdsfsdafsafsadfsadfasdfasdfahsdfoksadfjlkvdnkldavnl;kdvsnq;lkqwenv;lkwqenoprifnweqoivnasdovneioqrngkeqnrgl;kjasdl;kfjaslfjsadlkfjsalkdvnlks;adnv;lkwanelk;erwnl;knadsfl;knsadlk;nv;alksnvl;kdsanv;lksadnvl;",
            "forwarder": {
                "name": "testSignUp2\n",
                "corporation_name": "test"
            },
            "owner": {
                "name": "김현우"
            },
            "requests": {
                "id": 15,
                "trade_type": "test00",
                "trade_detail": "test01",
                "forwarding_date": "2019-04-02T05:10:01",
                "departure_country": "test02",
                "departure_detail": "test03",
                "destination_country": "test04",
                "destination_detail": "test05",
                "incoterms": "test06",
                "closing_date": "2019-04-02T05:13:19",
                "created_at": "2022-05-10T09:45:00.312907"
            }
        },
        {
            "score": 5,
            "message": "dsafdsfsdafsafsadfsadfasdfasdfahsdfoksadfjlkvdnkldavnl;kdvsnq;lkqwenv;lkwqenoprifnweqoivnasdovneioqrngkeqnrgl;kjasdl;kfjaslfjsadlkfjsalkdvnlks;adnv;lkwanelk;erwnl;knadsfl;knsadlk;nv;alksnvl;kdsanv;lksadnvl;",
            "forwarder": {
                "name": "testSignUp2\n",
                "corporation_name": "test"
            },
            "owner": {
                "name": "김현우"
            },
            "requests": {
                "id": 15,
                "trade_type": "test00",
                "trade_detail": "test01",
                "forwarding_date": "2019-04-02T05:10:01",
                "departure_country": "test02",
                "departure_detail": "test03",
                "destination_country": "test04",
                "destination_detail": "test05",
                "incoterms": "test06",
                "closing_date": "2019-04-02T05:13:19",
                "created_at": "2022-05-10T09:45:00.312907"
            }
        },
        {
            "score": 5,
            "message": "dsafdsfsdafsafsadfsadfasdfasdfahsdfoksadfjlkvdnkldavnl;kdvsnq;lkqwenv;lkwqenoprifnweqoivnasdovneioqrngkeqnrgl;kjasdl;kfjaslfjsadlkfjsalkdvnlks;adnv;lkwanelk;erwnl;knadsfl;knsadlk;nv;alksnvl;kdsanv;lksadnvl;",
            "forwarder": {
                "name": "testSignUp2\n",
                "corporation_name": "test"
            },
            "owner": {
                "name": "12341234"
            },
            "requests": {
                "id": 15,
                "trade_type": "test00",
                "trade_detail": "test01",
                "forwarding_date": "2019-04-02T05:10:01",
                "departure_country": "test02",
                "departure_detail": "test03",
                "destination_country": "test04",
                "destination_detail": "test05",
                "incoterms": "test06",
                "closing_date": "2019-04-02T05:13:19",
                "created_at": "2022-05-10T09:45:00.312907"
            }
        },
        {
            "score": 5,
            "message": "dsafdsfsdafsafsadfsadfasdfasdfahsdfoksadfjlkvdnkldavnl;kdvsnq;lkqwenv;lkwqenoprifnweqoivnasdovneioqrngkeqnrgl;kjasdl;kfjaslfjsadlkfjsalkdvnlks;adnv;lkwanelk;erwnl;knadsfl;knsadlk;nv;alksnvl;kdsanv;lksadnvl;",
            "forwarder": {
                "name": "testSignUp2\n",
                "corporation_name": "test"
            },
            "owner": {
                "name": "12341234"
            },
            "requests": {
                "id": 15,
                "trade_type": "test00",
                "trade_detail": "test01",
                "forwarding_date": "2019-04-02T05:10:01",
                "departure_country": "test02",
                "departure_detail": "test03",
                "destination_country": "test04",
                "destination_detail": "test05",
                "incoterms": "test06",
                "closing_date": "2019-04-02T05:13:19",
                "created_at": "2022-05-10T09:45:00.312907"
            }
        }
    ]
}
