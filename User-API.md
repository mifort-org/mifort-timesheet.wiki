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
#### Get users by id
Property | Value
--- | ---
Method | GET
URL | /api/v1/user/_`<userId>`_
Parameters | _userId_ - unique user Id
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
204 No content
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