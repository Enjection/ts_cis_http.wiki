### Generic error
No 'eventId' field and no 'data' field
```javascript
{
    "eventId": -1,
    "transanctionId": 0,
    "data": {
        "errorMessage": string
    }
}
```
### Authenticate by login/pass request
Fields 'login' and 'pass' are plaintext
```json
{
    "eventId": 1,
    "transanctionId": int,
    "data": {
        "login": string,
        "pass": string
    }
}
```
### Authenticate by login/pass response
```json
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
```json
{
    "eventId": 3,
    "transanctionId": int,
    "data": {
        "token": string
    }
}
```
### Authenticate by token response
```json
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
```json
{
    "eventId": 5,
    "transanctionId": int,
    "data": {
        "token": string
    }
}
```
### Logout response
```json
{
    "eventId": 6,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Change password request
```json
{
    "eventId": 7,
    "transanctionId": int,
    "data": {
        "oldPass": string,
        "newPass": string
    }
}
```
### Change password response
```json
{
    "eventId": 8,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Get user list request
```json
{
    "eventId": 9,
    "transanctionId": int,
    "data": {}
}
```
### Get user list response
Group can be: "user", "admin"
```json
{
    "eventId": 10,
    "transanctionId": int,
    "data": {
        "users": [
            {
                "name": string,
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
```json
{
    "eventId": 11,
    "transanctionId": int,
    "data": {
        "name": string
    }
}
```
### Get user permissions response
```json
{
    "eventId": 12,
    "transanctionId": int,
    "data": {
        "permissions": [
            {
                "name": string,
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
```json
{
    "eventId": 13,
    "transanctionId": int,
    "data": {
        "name": string,
        "permissions": [
            {
                "name": string,
                "read": bool,
                "write": bool,
                "execute": bool
            }
        ]
    }
}
```
### Set user permissions response
```json
{
    "eventId": 14,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Change group request
```json
{
    "eventId": 15,
    "transanctionId": int,
    "data": {
        "name": string,
        "group": string
    }
}
```
### Change group response
```json
{
    "eventId": 16,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Disable user request
```json
{
    "eventId": 17,
    "transanctionId": int,
    "data": {
        "name": string,
        "state": bool
    }
}
```
### Disable user response
```json
{
    "eventId": 18,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Generate user APIAccessSecretKey request
```json
{
    "eventId": 19,
    "transanctionId": int,
    "data": {
        "name": string,
    }
}
```
### Generate user APIAccessSecretKey response
```json
{
    "eventId": 20,
    "transanctionId": int,
    "data": {
        "APIAccessSecretKey": string,
        "errorMessage": string
    }
}
```
### Get project list request
```json
{
    "eventId": 65,
    "transanctionId": int,
    "data": {}
}
```
### Get project list response
```json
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
```json
{
    "eventId": 67,
    "transanctionId": int,
    "data": {
        "project": string,
    }
}
```
### Get project info response
```json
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
```json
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
```json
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
```json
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
```json
{
    "eventId": 72,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Rename job request
```json
{
    "eventId": 73,
    "transanctionId": int,
    "data": {
        "project": string,
        "job": string,
        "name": string
    }
}
```
### Rename job response
```json
{
    "eventId": 74,
    "transanctionId": int,
    "data": {
        "errorMessage": string
    }
}
```
### Get build info request
```json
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
```json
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