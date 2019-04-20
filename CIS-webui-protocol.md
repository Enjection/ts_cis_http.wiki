# CIS webui protocol

## common message template
```json
{
    "eventId": int,
    "transanctionId": int,
    "data": {
        ...
    }
}
```

If any error happen then "errorMessage" in "data" must be non-empty string

Default transaction id for notification is 0

## Events:
    <0: errors
        -1 - generic error
    0 - reserved
    1-64: user events
        1 - authenticate by login/pass request
        2 - authenticate by login/pass response
        3 - authenticate by token request
        4 - authenticate by token response
        5 - logout request
        6 - logout response
        7 - change password request
        8 - change password response
        9 - get user list request
        10 - get user list response
        11 - get user permissions request
        12 - get user permissions response
        13 - set user permissions request
        14 - set user permissions response
        15 - change group request
        16 - change group response
        17 - disable/enable user request
        18 - disable/enable user response
        19 - generate user APIAccessSecretKey request
        20 - generate user APIAccessSecretKey response
    65-128: project events
        65 - get project list request
        66 - get project list response
        67 - get project info request
        68 - get project info response
        69 - get job info request
        70 - get job info response
        71 - run job request
        72 - run job response
        73 - rename job request
        74 - rename job response
        75 - get build info request
        76 - get build info response