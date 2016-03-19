#### Get company by id
Property | Value
--- | ---
Method | GET
URL | /api/v1/company/_`<companyId>`_
Parameters | _companyId_
Content-Type | application/json
*Response:* 
```json 
{
    "_id": "55d041ef0232c58c2e9dae5c",
    "name": "Super company",
    "description": "Bla bla",
    "owner": "u1",
    "emails":[
        "test@test.com",
        "rest@email.ua"
    ],
    "template": {
        "date": "",
        "role": "",
        "time": "4",
        "comment": ""
    },
    "defaultValues": [
        {
            "date": "01/01/2015",
            "comment": "AAAAA"
        }
    ],
    "periods" : [
        {
            "start": "01/01/2015",
            "end": "02/01/2015"
        }
   ]
}
```

#### Create company (creates users by emails/ update project templates)
Property | Value
--- | ---
Method |  PUT
URL | /api/v1/company
Content-Type | application/json
*Body:* 
```json 
{
    "name":"Super Project",
    "description": "Bla bla bla",
    "template": {
        "date": "",
        "role": "",
        "time": "4",
        "comment": ""
    },
    "defaultValues": [
        {
            "date": "01/01/2015",
            "comment": "AAAAA"
        }
    ],
    "periods" : [
        {
            "start": "01/01/2015",
            "end": "02/01/2015"
        }
    ],
    "emails": [
     "test@test.test"
     ] 
}
```
*Response:* 
```javascript
{
    //saved object
}
```

#### Update company (creates users by emails/ update project templates)
Property | Value
--- | ---
Method | POST
URL | /api/v1/company
Content-Type | application/json
*Body:* 
```json 
{
    "_id": "562a62c62aff89b82428001f",
    "name":"Super Project",
    "description": "Bla bla bla",
    "template": {
        "date": "",
        "role": "",
        "time": "4",
        "comment": ""
    },
    "defaultValues": [
        {
            "date": "01/01/2015",
            "comment": "AAAAA"
        }
    ],
    "periods" : [
        {
            "start": "01/01/2015",
            "end": "02/01/2015"
        }
    ],
    "emails": [
     "test@test.test"
     ] 
}
``` 
*Response:*
```javascript
{
    //saved object
}
```