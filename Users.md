## Create a new User

**API Call**

`POST http://localhost:8080/users`

**Request Body**

```json
{
    "name": "Name",
    "lastname": "Surname",
    "birthday": "1997-08-10",
    "sex": "Male",
    "mail": "mail@host.com",
    "username": "Test",
    "password": "SuperSecret"
}
```

**Error Response Body**

```json
{
  "timestamp": "2018-04-04T19:26:14.422+0000",
  "status": 409,
  "error": "Conflict",
  "message": "The username Test is already taken. Please choose another",
  "path": "/chatty/users"
}
```

## Search a User

**Description**

Searches for a User with the username containing that piece of string.

**API Call**

`GET http://localhost:8080/users?byUser=username`

**Response Body**

```json
{
    "id": 1,
    "name": "Name",
    "lastname": "Surname",
    "birthday": "1997-08-10",
    "sex": "Male",
    "mail": "mail@host.com",
    "username": "Test"
}
```

## Retrieve / Update / Delete a User

**API Call**

`GET - PUT - DELETE http://localhost:8080/users/{uid}`

**Request Body (for PUT)**

```json
{
    "name": "Name",
    "lastname": "Surname",
    "birthday": "1997-08-10",
    "sex": "Male",
    "mail": "mail@host.com",
    "username": "Test",
    "password": "SuperSecret"
}
```
