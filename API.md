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
    "token": "d6f3385efe0ee37ea1362dde4a4ee727c3"
}
```