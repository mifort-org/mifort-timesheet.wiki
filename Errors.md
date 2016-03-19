Application else has authentication, authorization and validation phases. We have different HTTP responses for each phase.
#### Authentication
If user are not athenticated in a system.

HTTP code: 401

*Response:*
```json 
{"msg": "You aren’t authenticated!"}
```

#### Authorization
If you do not have needed privileges to call Rest API.

HTTP code: 403

*Response:*
```js
{"msg": "REST call is not permitted!" //or any another message to descride you problem }
```

#### Validation
If request JSON is not valid.

HTTP code: 400

*Response (example):*
```json 
{
    "companyId": {
         "param": "companyId",
         "msg": "Company id is required",
         "value": 6
     }
}
```

#### More serious errors
If something is going wrong in a server (for example DB issues).

HTTP code: 500
***