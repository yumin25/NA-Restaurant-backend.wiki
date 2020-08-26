# auth/usercreate/
***

## POST
### Request Body
```json
{
    "username": "harry",
    "email": "aa@gmail.com",
    "password": "aaaaaa",
    "nickname": "potter"
}
```

### Response Body
```json
{
    "user": {
        "id": 2,
        "username": "aa@gmail.com",
        "email": "aa@gmail.com",
        "nickname": "potter"
    },
    "token": "904d44db8casdf5d35d0426542ed0e62d5"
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