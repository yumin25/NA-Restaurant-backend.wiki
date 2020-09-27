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

# auth/updateuser/<user_region>
***

## PATCH
지역 정보 인증

### Response Body
```json
{
    "username": "aa@gmail.com",
    "email": "aa@gmail.com",
    "nickname": "harry",
    "user_region": "공릉2동"
}
```


# na/restaurant/
***

## POST
레스토랑 추가

### Request Body
```json
{
    "restaurant_name": "식당",
    "restaurant_region": "공릉2동",
    "latitude": 11.1111,
    "longitude": 11.1111,
    "restaurant_address": "서울특별시 노원구 공릉2동",
    "business_hours": "",
    "restaurant_phone": "",
    "image_1": null,
    "image_2": null
}
```
### Response Body
```json
{
    "restaurant_id": 2,
    "restaurant_name": "식당",
    "restaurant_region": "공릉2동",
    "latitude": 11.1111,
    "longitude": 11.1111,
    "restaurant_address": "서울특별시 노원구 공릉2동",
    "business_hours": "",
    "restaurant_phone": "",
    "image_1": null,
    "image_2": null
}
```


# na/restaurant/<restaurant_region>
***

## GET
동별 레스토랑 조회

### Response Body
```json
[
    {
        "restaurant_id": 2,
        "restaurant_name": "식당",
        "restaurant_region": "공릉2동",
        "latitude": 11.1111,
        "longitude": 11.1111,
        "restaurant_address": "서울특별시 노원구 공릉2동",
        "business_hours": "",
        "restaurant_phone": "",
        "image_1": null,
        "image_2": null
    }
]
```

# na/restaurant/<restaurant_id>
***

## GET
레스토랑 상세 정보 조회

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

# na/cmymap/
***

## POST
나의 맛집 지도 생성

### Request Body
Authorization : Token afadfaewfaewfadfasdf

### Response Body
```json
{
    "my_restaurant":2
}
```

### Response Body
```json
{
    "my_map_id": 6,
    "my_id": {
        "username": "aa@gmail.com",
        "email": "aa@gmail.com",
        "nickname": "aaaa"
    },
    "my_restaurant": 2
}
```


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

# na/menu/create/<restaurant_id>
***

## POST
메뉴 추가

### Request Body
```json
{
    "menu_name" : "뼈해장국",
    "menu_price" : "10000원"
}
```
### Response Body
```json
{
    "menu_id": 2,
    "menu_name": "뼈해장국",
    "menu_price": "10000원"
}
```

# na/menu/<restaurant_id>
***

## GET
메뉴 조회

### Response Body
```json
[
    {
        "menu_id": 2,
        "menu_name": "뼈해장국",
        "menu_price": "10000원"
    },
    {
        "menu_id": 3,
        "menu_name": "감자탕",
        "menu_price": "9000원"
    }
]
```
# na/<menu_id>/deletemenu/
***
## DELETE
메뉴 삭제


# na/<my_map_id>/deletemymap/
***
## DELETE
나의 맛집 지도 삭제

### Request Header
Authorization : Token afadfaewfaewfadfasdf



# na/ca/<restaurant_id>
***

## GET
식당 카테고리 조희

### Response Body
```json
{
    "restaurant": {
        "restaurant_id": 4,
        "restaurant_name": "너랑나달달해",
        "latitude": 11.1111,
        "longitude": 12.1111,
        "restaurant_address": "경기도 고양시",
        "business_hours": null,
        "restaurant_phone": null,
        "image_1": null,
        "image_2": null
    },
    "food_category": "s",
    "currency_category": "l"
}
```
## PUT
식당 카테고리 생성, 업데이트

### Request Body
```json
{
    "food_category": "s",
    "currency_category": "l"
}
```

### Response Body
```json
{
    "restaurant": {
        "restaurant_id": 2,
        "restaurant_name": "aaaa",
        "latitude": 11.1111,
        "longitude": 11.1111,
        "restaurant_address": null,
        "business_hours": null,
        "restaurant_phone": null,
        "image_1": "http://ec2-54-180-31-130.ap-northeast-2.compute.amazonaws.com/media/restaurant/2020/09/08/landscape-5356009_1920.jpg",
        "image_2": null
    },
    "food_category": "s",
    "currency_category": "l"
}
```
### Response Body
## DELETE
식당 카테고리 삭제

# na/review/create
***

## POST
리뷰 작성
### Request Header
Authorization : Token afadfaewfaewfadfasdf
### Request Body
```json
{
    "review_title" : "맛있어요",
    "review_text" : "추천해요",
    "review_menu" : 1,
    "review_restaurant" : 1,
    "review_star" : 5
}
```

### Response Body
```json
{
    "review_user": {
        "username": "aa@gmail.com",
        "email": "aa@gmail.com",
        "nickname": "harry",
        "user_region": "공릉2동"
    },
    "review_menu": 1,
    "review_restaurant": 1,
    "review_title": "맛있어요",
    "review_text": "추천해요",
    "review_star": 5
}
```

# na/review/local/<restaurant_id>
***

## GET
현지인 리뷰 조회
### Response Body
```json
[
    {
        "review_local_id": 1,
        "review_user": {
            "username": "aa@gmail.com",
            "email": "aa@gmail.com",
            "nickname": "harry",
            "user_region": "공릉2동"
        },
        "review_menu": {
            "menu_id": 1,
            "menu_name": "메뉴1",
            "menu_price": "10000원"
        },
        "review_title": "맛있어요",
        "review_text": "추천해요",
        "review_date": "2020-09-27T23:47:16.862223+09:00",
        "review_star": 5,
        "review_restaurant": 1
    }
]
```

# na/review/other/<restaurant_id>
***

## GET
외부인 리뷰 조회
### Response Body
```json
[
    {
        "review_other_id": 1,
        "review_user": {
            "username": "aa@gmail.com",
            "email": "aa@gmail.com",
            "nickname": "harry",
            "user_region": "공릉2동"
        },
        "review_menu": {
            "menu_id": 2,
            "menu_name": "메뉴1",
            "menu_price": "12000원"
        },
        "review_title": "그냥 그래요",
        "review_text": "평범한 맛",
        "review_date": "2020-09-27T23:57:48.750482+09:00",
        "review_star": 3,
        "review_restaurant": 2
    }
]
```