#### Get a project by id
Property | Value
--- | ---
Method | GET
URL | /api/v1/project/_`<projectId>`_
Parameters | _projectId_ - unique project id
Content-Type | application/json
*Response:* 
```json 
{
    "id":"13",
    "name":"Super Project",
    "description": "Bla bla bla",
    "createdOn": "01/01/2015",
    "updatedOn": "01/02/2015",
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

#### Save/update a project
Property | Value
--- | ---
Method | POST
URL | /api/v1/project
Content-Type | application/json
*Body:*
```javascript
{
    //if id not empty - update, else -create
    "name":"Super Project",
    "description": "Bla bla bla",
    "companyId": "56575e5f4e17567c266c0243"
}
```
*Response:*
```javascript 
{
    //saved object
}
```

#### Get projects by company id (Returns only active projects)
Property | Value
--- | ---
Method | GET
URL | /api/v1/project/list?companyId=_`<companyId>`_
Parameters | _companyId_- unique company id
Content-Type | application/json
*Response:* 
```json 
[{
    "id":"13",
    "name":"Super Project",
    "description": "Bla bla bla",
    "createdOn": "01/01/2015",
    "updatedOn": "01/02/2015",
    "active": true,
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
}]
```
#### Deactivate project
Property | Value
--- | ---
Method | GET
URL | /api/v1/project/deactivate/<projectId>
Parameters | _projectId_ - unique project id
Content-Type | application/json
*Response:* 
```json 
{
    "_id":"13",
    "name":"Super Project",
    "description": "Bla bla bla",
    "createdOn": "01/01/2015",
    "updatedOn": "01/02/2015",
    "active": false,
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

#### Activate/Restore project
Property | Value
--- | ---
Method | GET
URL | /api/v1/project/activate/<projectId>
Parameters | _projectId_ - unique project id
Content-Type | application/json
*Response:* 
```json 
{
    "_id":"13",
    "name":"Super Project",
    "description": "Bla bla bla",
    "createdOn": "01/01/2015",
    "updatedOn": "01/02/2015",
    "active": true,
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
#### Delete project
Property | Value
--- | ---
Method | DELETE
URL | /api/v1/project/_`<projectId>`_
Parameters | _projectId_ - unique project id
Content-Type | application/json
*Response:*
```
204 No content
```