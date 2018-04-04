# Chatty Documentation

## Table of contents

- [GET Users](#get-users)
- [GET / POST / PUT / DELETE User](#get-post-put-delete-user)
- [JSON Structures](#json-structures)
    - [User](#user)
    - [User already taken Error](#user-already-taken-error)
    - [User not found Error](#user-not-found-error)

## Available API Calls

### Create a new User

`POST http://localhost:8080/users`

**Returns** - Error if an user with the same name or email is found.

### Search a User

Searches for a User with the username containing that piece of string.

`GET http://localhost:8080/users?byUser=username`

### Retrieve / Update / Delete a User

`GET - PUT - DELETE http://localhost:8080/users/{uid}`

### Create a new Chat

`POST http://localhost:8080/users/{uid}/chats`

### Retrieve Chats

`GET http://localhost:8080/users/{uid}/chats`

### Retrieve / Update / Delete a Chat

`GET - PUT - DELETE http://localhost:8080/users/{uid}/chats/{chatid}`

### Create a new Message

`POST http://localhost:8080/users/{uid}/chats/messages`

### Retrieve Messages

`GET http://localhost:8080/users/{uid}/chats/messages`

`GET http://localhost:8080/users/{uid}/chats/messages?limit=n`

`GET http://localhost:8080/users/{uid}/chats/messages?from=n`

`GET http://localhost:8080/users/{uid}/chats/messages?from=n&limit=n`

Messages are ordered in a chronological order. The `limit` represents how many messages you want to retrieve at once, the `from` represents where to start to retrieve from.

### Retrieve a Message

`GET http://localhost:8080/users/{uid}/chats/{chatid}/messages/{messageid}`

## JSON structures

## User

```json
[
    {
        "id": 1,
        "name": "value",
        "lastname": "value",
        "birthday": "1997-08-10",
        "sex": "Male",
        "mail": "mail@host.com",
        "username": "value",
        "password": "value"
    }
]
```

When in a request body it doesn't need the "id" parameter.
When in a Result body it doesn't have the "password" parameter.

## User already taken Error

```json
[
    {
        "timestamp": "2018-03-30T09:44:37.140+0000",
        "status": 409,
        "error": "Conflict",
        "message": "The username saulAquino is already taken. Please choose another",
        "path": "/chatty/users"
    }
]
```

## User not found Error

```json
[
    {
        "timestamp": "2018-03-30T09:16:41.901+0000",
        "status": 404,
        "error": "Not Found",
        "message": "User not found with username: saulAquino",
        "path": "/chatty/users/saulAquino"
    }
]
```
