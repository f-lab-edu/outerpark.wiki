# API 명세서  

공통응답  
---  
|field name|type|required|description|
|---|---|---|---|
|responseCode|number|true|응답코드입니다.|
|responseMessage|string|true|응답메시지입니다.|  

Response Example
```json
{
    "responseCode": 200,
    "responseMessage": "ok"
}
```
---

<br>

로그인  
--- 
### API Info
|method|path|content-type|
|---|---|---|
|POST|/login|application/json|

- - -

### Request Info  
URI Variables  

|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

URI Parameters
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

HTTP Body
|field name|type|required|default|description|
|---|---|---|---|---|
|email|string|true|-|로그인 이메일입니다.|
|password|string|true|-|로그인 패스워드입니다.|

Request Example
```json
{
    "email": "test@email.com",
    "password": "testPassword"
}
```

- - -

### Response Info

|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

Response Example
```json
{
    "responseCode": 200,
    "responseMessage": "ok"
}
```
- - -

<br>

회원가입  
--- 
### API Info
|method|path|content-type|
|---|---|---|
|POST|/accounts|application/json|

- - -

### Request Info  
URI Variables  

|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

URI Parameters
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

HTTP Body
|field name|type|required|default|description|
|---|---|---|---|---|
|email|string|true|-|로그인 이메일입니다.|
|password|string|true|-|로그인 패스워드입니다.|
|name|string|true|-|사용자 이름입니다.|
|nickname|string|true|-|사용자 닉네임입니다.|
|phone|number|true|-|숫자로만 이루어진 회원의 전화번호입니다.|

Request Example
```json
{
    "email": "test@email.com",
    "password": "testPassword",
    "name": "testName",
    "nickname": "nickname",
    "phone": "01012341234"
}
```

- - -

### Response Info

|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

Response Example
```json
{
    "responseCode": 200,
    "responseMessage": "ok"
}
```
- - -

<br>

내 정보  
--- 
### API Info
|method|path|content-type|
|---|---|---|
|GET|/me|application/json|

- - -

### Request Info  
URI Variables  

|field name|type|description|
|---|---|---|
|-|-|-|-|-|

URI Parameters
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

HTTP Body
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

Request Example
```text
/me
```

- - -

### Response Info

|field name|type|required|default|description|
|---|---|---|---|---|
|email|string|true|-|사용자의 이메일입니다.|
|name|string|true|-|사용자의 이름입니다.|
|nickname|string|true|-|사용자의 닉네임입니다.|
|phone|number|true|-|사용자의 전화번호입니다.|

Response Example
```json
{
    "responseCode": 200,
    "responseMessage": "ok",
    "email": "test@email.com",
    "name": "name",
    "nickname": "nickname",
    "phone": "01012341234"
}
```
- - -

<br>

내 예매정보  
--- 
### API Info
|method|path|content-type|
|---|---|---|
|GET|/me/reservations|application/json|

- - -

### Request Info  
URI Variables  

|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

URI Parameters
|field name|type|required|default|description|
|---|---|---|---|---|
|pageNum|number|false|1|내 예매 페이지네이션 페이지 번호입니다. 미기재시 1페이지입니다.|
|startDate|date|false|-|조회할 예매일의 시작일 입니다. 미기재시 최초 예매일부터 조회합니다.|


HTTP Body
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

Request Example
```text
/me/reservations
```

- - -

### Response Info

|field name|type|required|default|description|
|---|---|---|---|---|
|reservations|array|true|-|조회된 예매내역입니다.|
|- reservation|object|false|-|예매관련 정보입니다.|
|-- id|number|false|-|예매 id입니다.|
|-- date|date|false|-|예매한 일자입니다.|
|-- status|string|false|`ok`, `done`, `canceled`|예매 상태입니다. 예매 완료는 ok, 관람 완료는 done, 예매 취소는 canceled를 리턴합니다|
|- product|object|false|-|예매한 공연에 대한 정보입니다.|
|-- id|number|false|-|공연의 아이디입니다.|
|-- name|string|false|-|공연의 이름입니다.|
|-- sequence|number|false|-|공연의 회차입니다.|
|-- date|date|false|-|공연 일자입니다.|
|-- time|time|false|-|공연 시작 시간입니다.|
|-- concertHall|string|false|-|공연장 이름입니다.|
|pageNum|number|true|1|현재 페이지 번호입니다.|
|isLast|bool|true|true|마지막 페이지 여부입니다.|


Response Example
```json
{
    "responseCode": 200,
    "responseMessage": "ok",
    "reservations":[
        {
            "reservation":{
                "id": "reservationId",
                "date": "2023-10-1",
                "status": "ok"
            },
            "product":{
                "id": "concertId",
                "name": "드림씨어터 live in korea 2023",
                "sequence": "1",
                "date":"2023-11-1",
                "time": "18:00",
                "concertHall": "올림픽공원 우리금융아트홀"
            }
        }
    ],
    "pageNum": 1,
    "isLast": true
}
```
- - -

<br>

예매 취소  
--- 
### API Info
|method|path|content-type|
|---|---|---|
|DELETE|/me/reservations/{reservationId}|application/json|

- - -

### Request Info  
URI Variables  

|field name|type|required|default|description|
|---|---|---|---|---|
|reservationId|number|true|-|취소할 예매의 id입니다.|

URI Parameters
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

HTTP Body
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

Request Example
```text
/me/reservations/1
```

- - -

### Response Info

|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

Response Example
```json
{
    "responseCode": 200,
    "responseMessage": "ok"
}
```
- - -

<br>

예매 기본 정보 조회  
--- 
### API Info
|method|path|content-type|
|---|---|---|
|GET|/products/{productId}/reservations|application/json|

- - -

### Request Info  
URI Variables  

|field name|type|required|default|description|
|---|---|---|---|---|
|productId|number|true|-|공연의 id입니다.|

URI Parameters
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

HTTP Body
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

Request Example
```text
/products/1/reservations
```

- - -

### Response Info

|field name|type|required|default|description|
|---|---|---|---|---|
|rounds|array|true|-|회차별 공연정보입니다.|
|- sequence|number|false|-|공연의 회차입니다.|
|- date|date|false|-|공연일자입니다.|
|- time|time|false|-|공연 시작 시간입니다.|
|- seats|array|false|-|예매 가능 좌석 등급 정보입니다.|
|-- id|number|false|-|좌석 등급 id입니다.|
|-- name|string|false|-|좌석 등급명입니다.|
|-- remain|number|false|-|잔여 좌석입니다.|

Response Example
```json
{
    "responseCode": 200,
    "responseMessage": "ok",
    "rounds":[
        "sequence":1,
        "date":"2023-11-11",
        "time":"18:00",
        "seats":[
            {
                "id":1,
                "name":"R석",
                "remain":30
            }
        ]
    ]
}
```
- - -

<br>

예매 스텝1  
--- 
### API Info
|method|path|content-type|
|---|---|---|
|POST|/products/{productId}/reservations/step1|application/json|

- - -

### Request Info  
URI Variables  

|field name|type|required|default|description|
|---|---|---|---|---|
|productId|number|true|-|공연의 id입니다.|

URI Parameters
|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

HTTP Body
|field name|type|required|default|description|
|---|---|---|---|---|
|sequence|number|true|-|공연의 회차입니다.|
|seat|number|true|-|좌석의 등급 아이디입니다.|

Request Example
```json
{
    "sequence": 1,
    "seat": 1
}
```

- - -

### Response Info

|field name|type|required|default|description|
|---|---|---|---|---|
|-|-|-|-|-|

Response Example
```json
{
    "responseCode": 200,
    "responseMessage": "ok"
}
```
- - -

<br>





# 작성중