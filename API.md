# auth/createuser/
***

## POST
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
    "user": {
        "id": 3,
        "username": "aa@gmail.com",
        "email": "aa@gmail.com",
        "nickname": "harry"
    },
    "token": "d6f3385efe0ee37ea1362dde4a4ee727c3"
}
```

# na/createrestaurant/
***

## POST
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
    "restaurant_id": 2,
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

# na/id/updaterestaurant/
***

## PUT, PATCH
### Request Body
```json
{
    "restaurant_name": "bbbb",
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
    "restaurant_id": 1,
    "restaurant_name": "bbbb",
    "latitude": 11.1111,
    "longitude": 11.1111,
    "restaurant_address": "",
    "business_hours": "",
    "restaurant_phone": "",
    "image_1": null,
    "image_2": null
}
```

# na/id/retrieverestaurant/
***

## GET
### Response Body
```json
{
    "restaurant_id": 1,
    "restaurant_name": "bbbb",
    "latitude": 11.1111,
    "longitude": 11.1111,
    "restaurant_address": "",
    "business_hours": "",
    "restaurant_phone": "",
    "image_1": null,
    "image_2": null
}
```

# na/id/destroyrestaurant/
***
## DELETE
