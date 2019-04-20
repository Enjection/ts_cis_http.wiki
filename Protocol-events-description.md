## Generic events
### Generic error
**Response:**

No `eventId` field and no `data` field
```javascript
{
    "eventId": -1,
    "transanctionId": 0,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
    "data": {
        "token": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 4,
    "transanctionId": int,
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
    "transanctionId": int,
    "data": {
        "token": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 6,
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
    "data": {}
}
```
**Response:**
Group can be: "user", "admin"
```javascript
{
    "eventId": 10,
    "transanctionId": int,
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
    "transanctionId": int,
    "data": {
        "username": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 12,
    "transanctionId": int,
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
    "transanctionId": int,
    "data": {
        "name": string,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
    "data": {
        "username": string,
    }
}
```
**Response:**
```javascript
{
    "eventId": 20,
    "transanctionId": int,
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
    "transanctionId": int,
    "data": {}
}
```
**Response:**
```javascript
{
    "eventId": 66,
    "transanctionId": int,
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
    "transanctionId": int,
    "data": {
        "project": string,
    }
}
```
**Response:**
```javascript
{
    "eventId": 68,
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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
    "transanctionId": int,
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