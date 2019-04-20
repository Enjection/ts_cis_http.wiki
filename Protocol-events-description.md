## Generic events
### Generic error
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
### Authenticate by login/pass request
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
### Authenticate by login/pass response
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
### Authenticate by token request
```javascript
{
    "eventId": 3,
    "transanctionId": int,
    "data": {
        "token": string
    }
}
```
### Authenticate by token response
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
### Logout request
```javascript
{
    "eventId": 5,
    "transanctionId": int,
    "data": {
        "token": string
    }
}
```
### Logout response
```javascript
{
    "eventId": 6,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Change password request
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
### Change password response
```javascript
{
    "eventId": 8,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Get user list request
```javascript
{
    "eventId": 9,
    "transanctionId": int,
    "data": {}
}
```
### Get user list response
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
### Get user permissions request
```javascript
{
    "eventId": 11,
    "transanctionId": int,
    "data": {
        "username": string
    }
}
```
### Get user permissions response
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
### Set user permissions request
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
### Set user permissions response
```javascript
{
    "eventId": 14,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Change group request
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
### Change group response
```javascript
{
    "eventId": 16,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Disable user request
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
### Disable user response
```javascript
{
    "eventId": 18,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Generate user APIAccessSecretKey request
```javascript
{
    "eventId": 19,
    "transanctionId": int,
    "data": {
        "username": string,
    }
}
```
### Generate user APIAccessSecretKey response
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
### Get project list request
```javascript
{
    "eventId": 65,
    "transanctionId": int,
    "data": {}
}
```
### Get project list response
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
### Get project info request
```javascript
{
    "eventId": 67,
    "transanctionId": int,
    "data": {
        "project": string,
    }
}
```
### Get project info response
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
### Get job info request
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
### Get job info response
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
### Run job request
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
### Run job response
```javascript
{
    "eventId": 72,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Rename job request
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
### Rename job response
```javascript
{
    "eventId": 74,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Get build info request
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
### Get build info response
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