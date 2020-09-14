# auth/createuser/
***
## POST
유저 생성

### Request Body
```json
{
    "username": "abcd",
    "email": "aa@gmail.com",
    "password": "aaaaaa",
    "nickname": "harry"
}
```

### Response Body
```json
{
    "user": {
        "id": 3,
        "username": "aa@gmail.com",
        "email": "aa@gmail.com",
        "nickname": "harry"
    },
    "token": "d8b6b19e8c726699a92032904925"
}
```


# auth/login/
***

## POST
로그인
### Request Body
```json
{
    "username": "aa@gmail.com",
    "password": "aaaaaa"
}
```

### Response Body
```json

{
    "token": "d6f3385efe0ee37ea1362dde4a4ee727c3"
}

```
# auth/user
***

## GET
내 정보 조회
### Request Header
Authorization : Token afadfaewfaewfadfasdf

### Response Body
```json
{
    "username": "aa@gmail.com",
    "email": "aa@gmail.com",
    "nickname": "aaaa"
}
```


# na/restaurant/
***

## POST
레스토랑 추가

### Request Body
```json
{
    "restaurant_name": "aaaa",
    "latitude": 11.1111,
    "longitude": 11.1111,
    "restaurant_address": "",
    "business_hours": "",
    "restaurant_phone": "",
    "image_1": null,
    "image_2": null
}
```
### Response Body
```json
{
    "restaurant_id": 3,
    "restaurant_name": "aaaa",
    "latitude": 11.1111,
    "longitude": 11.1111,
    "restaurant_address": "",
    "business_hours": "",
    "restaurant_phone": "",
    "image_1": null,
    "image_2": null
}
```

# na/restaurant/<id>
***

## GET
레스토랑 정보 조회

### Response Body
```json
{"restaurant_id":3,
"restaurant_name":"aaaa",
"latitude":11.1111,
"longitude":11.1111,
"restaurant_address":"",
"business_hours":"",
"restaurant_phone":"",
"image_1":null,
"image_2":null}
```

## DELETE
정보 삭제

## PUT

## PATCH


# na/mymap/
***

## GET
나의 맛집 지도 조회

### Request Header
Authorization : Token afadfaewfaewfadfasdf

### Response Body
```json
[
    {
        "my_restaurant": {
            "restaurant_name": "aaaa",
            "restaurant_address": null
        }
    },
    {
        "my_restaurant": {
            "restaurant_name": "안녕",
            "restaurant_address": "경기도 일산동구"
        }
    }
]
```


# na/<my_map_id>/deletemymap/
***
## DELETE
나의 맛집 지도 삭제

### Request Header
Authorization : Token afadfaewfaewfadfasdf