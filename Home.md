# auth/usercreate/
***

## POST
### Request Body
```json
{
	"username":"harry",
	"email":"potter@gmail.com",
	"password":"123456"
}
```

### Response Body
```json
{
    "user": {
        "id": 4,
        "username": "harry",
        "email": "potter@gmail.com"
    },
    "token": "b9542fd40345030450aefladf376603"
}
```