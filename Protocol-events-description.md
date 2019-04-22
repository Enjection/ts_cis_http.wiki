## Generic events
### Generic error
**Response:**

No `eventId` field and no `data` field
```javascript
{
    "eventId": -1,
    "transactionId": 0,
    "data": {
        "errorMessage": string
    }
}
```
## User events
### Authenticate by login/pass
**Request:**

Fields `login` and `pass` are plaintext
```javascript
{
    "eventId": 1,
    "transactionId": int,
    "data": {
        "username": string,
        "pass": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 2,
    "transactionId": int,
    "data": {
        "token": string,
        "group": string,
        "errorMessage": string
    }
}
```
### Authenticate by token
**Request:**
```javascript
{
    "eventId": 3,
    "transactionId": int,
    "data": {
        "token": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 4,
    "transactionId": int,
    "data": {
        "group": string,
        "errorMessage": string
    }
}
```
### Logout
**Request:**
```javascript
{
    "eventId": 5,
    "transactionId": int,
    "data": {
        "token": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 6,
    "transactionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Change password
**Request:**
```javascript
{
    "eventId": 7,
    "transactionId": int,
    "data": {
        "oldPassword": string,
        "newPassword": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 8,
    "transactionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Get user list
**Request:**
```javascript
{
    "eventId": 9,
    "transactionId": int,
    "data": {}
}
```
**Response:**
Group can be: "user", "admin"
```javascript
{
    "eventId": 10,
    "transactionId": int,
    "data": {
        "users": [
            {
                "username": string,
                "email": string,
                "group": string,
                "disabled": bool,
                "APIAccessSecretKey": string
            }
        ],
        "errorMessage": string
    }
}
```
### Get user permissions
**Request:**
```javascript
{
    "eventId": 11,
    "transactionId": int,
    "data": {
        "username": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 12,
    "transactionId": int,
    "data": {
        "permissions": [
            {
                "project": string,
                "read": bool,
                "write": bool,
                "execute": bool
            }
        ],
        "errorMessage": string
    }
}
```
### Set user permissions
**Request:**
```javascript
{
    "eventId": 13,
    "transactionId": int,
    "data": {
        "username": string,
        "permissions": [
            {
                "project": string,
                "read": bool,
                "write": bool,
                "execute": bool
            }
        ]
    }
}
```
**Response:**
```javascript
{
    "eventId": 14,
    "transactionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Change group
**Request:**
```javascript
{
    "eventId": 15,
    "transactionId": int,
    "data": {
        "username": string,
        "group": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 16,
    "transactionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Disable user
**Request:**
```javascript
{
    "eventId": 17,
    "transactionId": int,
    "data": {
        "username": string,
        "state": bool
    }
}
```
**Response:**
```javascript
{
    "eventId": 18,
    "transactionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Generate user APIAccessSecretKey
**Request:**
```javascript
{
    "eventId": 19,
    "transactionId": int,
    "data": {
        "username": string,
    }
}
```
**Response:**
```javascript
{
    "eventId": 20,
    "transactionId": int,
    "data": {
        "APIAccessSecretKey": string,
        "errorMessage": string
    }
}
```
## CIS events
### Get project list
**Request:**
```javascript
{
    "eventId": 65,
    "transactionId": int,
    "data": {}
}
```
**Response:**
```javascript
{
    "eventId": 66,
    "transactionId": int,
    "data": {
        "projects":[
            {
                "name": string,
            }
        ],
        "errorMessage": string
    }
}
```
### Get project info
**Request:**
```javascript
{
    "eventId": 67,
    "transactionId": int,
    "data": {
        "project": string,
    }
}
```
**Response:**
```javascript
{
    "eventId": 68,
    "transactionId": int,
    "data": {
        "files": [
            {
                "name": string,
                "binary": bool,
                "link": string
            }
        ],
        "jobs":[
            {
                "name": string,
            }
        ],
        "errorMessage": string
    }
}
```
### Get job info
**Request:**
```javascript
{
    "eventId": 69,
    "transactionId": int,
    "data": {
        "project": string,
        "job": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 70,
    "transactionId": int,
    "data": {
        "files": [
            {
                "name": string,
                "binary": bool,
                "link": string
            }
        ],
        "params": [
            {
                "name": string,
                "value": string,
            }
        ],
        "builds": [
            {
                "name": string,
                "status": int,
                "date": "YYYY-MM-DD HH:MM:SS"
            }
        ],
        "errorMessage": string
    }
}
```
### Run job
**Request:**
```javascript
{
    "eventId": 71,
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "params": [
            {
                "name": string,
                "value": string,
            }
        ]
    }
}
```
**Response:**
```javascript
{
    "eventId": 72,
    "transactionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Rename job
**Request:**
```javascript
{
    "eventId": 73,
    "transactionId": int,
    "data": {
        "project": string,
        "oldName": string,
        "newName": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 74,
    "transactionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Get build info
**Request:**
```javascript
{
    "eventId": 75,
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "build": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 76,
    "transactionId": int,
    "data": {
        "status": int,
        "date": "YYYY-MM-DD HH:MM:SS",
        "artifacts": [
            {
                "name": string,
                "binary": bool,
                "link": string
            }
        ],
        "errorMessage": string
    }
}
```