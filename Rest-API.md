## Timesheet API
***

## Project API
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

***

## Company API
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

***

## Report API
***

## User/Employee API
#### Get current user
Property | Value
--- | ---
Method | GET
URL | /api/v1/user
Content-Type | application/json
*Response:*
```json 
{
    "_id": "12312312312",
    "external": "<google profile>",
    "createdOn": "01/01/2016",
    "updatedOn":"01/01/2016",
    "companyId": "c1",
    "displayName": "Andrew A",
    "workload": 8,
    "assignments" : [ 
        {
            "userId": "12312312312",
            "role": "Developer",
            "workload": 4,
            "projectId": "p1",
            "projectName": "Super puper project"
        }
    ]
}
```

#### Get users by projectId
Property | Value
--- | ---
Method | GET
URL | /api/v1/user/project/_`<projectId>`_
Parameters | _projectId_ - unique project Id
Content-Type | application/json
*Response:*
```json 
[ {
    "_id": "12312312312",
    "companyId": "c1",
    "displayName": "Andrew A",
    "workload": 8,
    "assignments" : [ 
        {
            "userId": "12312312312",
            "role": "Developer",
            "workload": 4,
            "projectId": "p1",
            "projectName": "Super puper project"
        },
   ]
}]
```

#### Replace/Add assignments
Property | Value
--- | ---
Method | POST
URL | /api/v1/user/assignment/_`<projectId>`_
Parameters | _projectId_ - unique project Id
Content-Type | application/json
*Body:*
```json 
{
    "_id": "12312312312",
     "assignments" : [ 
        {
            "userId": "12312312312",
            "role": "Developer",
            "workload": 4,
            "projectId": "p1",
            "projectName": "Super puper project"
        },
        {
            "userId": "12312312312",
            "role": "QA",
            "workload": 4,
            "projectId": "p1",
            "projectName": "Super puper project"
        }
    ]
}
```
*Response:*
```json 
{ "ok" : "true"}
```

#### Get users by company Id
Property | Value
--- | ---
Method | GET
URL | /api/v1/user/company/_`<companyId>`_
Parameters | _companyId_ - unique company Id
Content-Type | application/json
*Response:*
```json 
[ {
    "_id": "12312312312",
    "displayName": "Andrew A",
    "workload": 8,
    "assignments" : [ 
        {
            "userId": "13",
            "role": "Developer",
            "workload": 4,
            "projectId": "p1",
            "projectName": "Super puper project"
        },
   ], 
"external": {
	"photos":
		{
			"value": "https://lh3.googleusercontent.com/-XdUIqdMkCWA/AAAAAAAAAAI/AAAAAAAAAAA/4252rscbv5M/photo.jpg?sz=50"
		}
 }
}]
```

#### Update user role
Property | Value
--- | ---
Method | POST
URL | /api/v1/user/update-role
Content-Type | application/json
*Body:*
```json 
{
    "_id": "12312312312",
    "role": "Manager"
}
```
*Response:*
```json 
{ "ok" : "true"}
```

#### Delete user
Property | Value
--- | ---
Method | DELETE
URL | /api/v1/user/_`<userId>`_
Parameters | _userId_ - unique user id
Content-Type | application/json
*Response:*
```
201 No content
```

#### Add new User
Property | Value
--- | ---
Method | PUT
URL | /api/v1/user
Content-Type | application/json

*Body:*
```json 
{
    "displayName": "Andrew A",
     "companyId": "c1",
    "email": "test@test.com",
    "role": "Manager"
}
```

*Response:* 
```json 
{
    "companyId": "c1",
    "displayName": "Andrew A",
    "email": "test@test.com",
    "role": "Manage
}
```
***

## Errors 
***