## Timesheet API
#### Get timesheet

Property | Value
--- | ---
Method | GET
URL | /api/v1/timesheet/_`<userId>`_?_projectId_=..._&startDate_=... _&endDate_=
Parameters | _projectId_ - unique project id; _startDate/endDate_ - start and end date of needed timelog; 
Example | /api/v1/timesheet/55ee8bb048b0829c0e213b1e?projectId=55efcf3bacfd1ad815fc9a8e&startDate=01/01/1015&endDate=01/03/3015
Content-Type | application/json
*Response:* 
```json 
{
    "timesheet": [
        {
                       "_id": "55d041ef0232c58c2e9dae5c",
                       "date": "01/01/2015",
                       "time": 6,
                       "comment": "Save the world!",
                       "userId": "u1",
                       "projectId": "p1",
                       "projectName": "Super project",
                       "role": "Developer",
                       "workload": 8
        }]
}
```

#### Save/update timesheet
Property | Value
--- | ---
Method | POST
URL | /api/v1/timesheet
Content-Type | application/json
*Body:*
```json 
{
    "timesheet": [
        {
                       "_id": "55d041ef0232c58c2e9dae5c",
                       "date": "01/01/2015",
                       "time": 6,
                       "comment": "Save the world!",
                       "userId": "u1",
                       "projectId": "p1",
                       "projectName": "Super project",
                       "role": "Developer",
                       "workload": 8
	}]
}
```
*Response:* 
```js
{
     "timesheet": //saved array of timelogs
}
```
#### Delete timesheet entry

Property | Value
--- | ---
Method | DELETE
URL | /api/v1/timesheet/_`<timesheetId>`_
Parameters | _timesheetId_ - timesheet entry id
Content-Type | application/json

*Response:*
```json
{
    "ok": true
}
```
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
#### Get filter values for Common report
Property | Value
--- | ---
Method | GET
URL | /api/v1/report/filters/_`<companyId>`_
Parameters | _companyId_ - unique company Id
Content-Type | application/json
*Response:*
```json
[
  {
    "field":"userName",
    "value":["aaaa","bbbb"]
  },
  {
    "field":"projectName",
    "value":["Super project","Super project3333"]
  },
  {
   "field":"role",
  "value":["Developer","Developer2","QA"]
  }
]
```

#### Common report (filter timesheet)
Property | Value
--- | ---
Method | POST
URL | /api/v1/report/common
Content-Type | application/json
*Body:*
```json
{
    "companyId": "2312312312",
    "sort": {
                "field": "time",
                "asc": true 
            },
    "filters":[
           {
               "field": "date",
               "start": "01/01/2011",
               "end": "02/02/2014"
           },
           {
               "field": "userName",
               "value": ["Bob Marley", "Andrew Voitov"]
           },
           {
               "field": "projectName",
               "value": ["AAA", "bbb", "CcC"]
           },
           {
               "field": "role",
               "value": ["Developer", "QA"]
           },
       ],
    "page":2,
    "pageSize": 20
}
```
*Response Header:*
```javascript
if(page == 1) {
     X-Total-Count: <Number of timelog objects>
}
```
*Response:*
```json
[{
       "_id": "55d041ef0232c58c2e9dae5c",
        "date": "01/01/2015",
        "time": 6,
        "comment": "Save the world!",
        "userId": "55d041ef0232c58c2e9dae5c",
        "userName": "John Doe",
        "projectId": "p1",
        "projectName": "Super project",
        "role": "Developer",
        "workload": 8
}]
```

#### Download CSV report
Property | Value
--- | ---
Method | POST
URL | /api/v1/report/common/download
Content-Type | application/json
*Body:*
```json
{
    "companyId": "2312312312",
    "sort": {
                "field": "time",
                "asc": true 
            },
    "filters":[
           {
               "field": "date",
               "start": "01/01/2011",
               "end": "02/02/2014"
           },
           {
               "field": "userName",
               "value": ["Bob Marley", "Andrew Voitov"]
           },
           {
               "field": "projectName",
               "value": ["AAA", "bbb", "CcC"]
           },
           {
               "field": "role",
               "value": ["Developer", "QA"]
           }
       ]
}
```
*Response:*
```json
{
    "url":"/report/download/report_N1Ccxs4ze.csv"
}
```

#### Aggregation report (by timesheet)
Property | Value
--- | ---
Method | POST
URL | /api/v1/report/aggregation
Content-Type | application/json
*Request:*
```json
{
    "companyId": "2312312312",
    "sort": {
                "field": "time",
                "asc": true 
            },
    "filters":[
           {
               "field": "date",
               "start": "01/01/2011",
               "end": "02/02/2014"
           },
           {
               "field": "userName",
               "value": ["Bob Marley", "Andrew Voitov"]
           },
           {
               "field": "projectName",
               "value": ["AAA", "bbb", "CcC"]
           },
           {
               "field": "role",
               "value": ["Developer", "QA"]
           },
       ],
    "page":2,
    "groupBy": ["userName", "projectName"],
    "pageSize": 20
}
```
*Response Header:*
```javascript
if(page == 1) {
     X-Total-Count: <Number of timelog objects>
}
```
*Response:*
```json
[
  {"time":3,
   "userName":"A",
   "projectName":"12312312312"},

  {"time":3,
   "userName":"B",
   "projectName":"12312312312"}
]
```
**Another example with comments**

Property | Value
--- | ---
Method | POST
URL | /api/v1/report/aggregation
Content-Type | application/json

*Request Body:* 
```json
{
    "companyId": "2312312312",
    "sort": {
                "field": "time",
                "asc": true 
            },
    "filters":[ ],
    "page":2,
    "groupBy": ["userName", "projectName"],
    "isCommentNeeded": true,
    "pageSize": 20
}
```

*Response Header:*
```js
if(page == 1) {
     X-Total-Count: <Number of timelog objects>
}
```
*Response:*
```json
[
  {"time":3,
   "userName":"A",
   "projectName":"12312312312",
   "comments":["A", "B", "C"] },

  {"time":3,
   "userName":"B",
   "projectName":"12312312312",
   "comments":["A", "B", "C"]}
]
```

#### Download Aggregation CSV report
Property | Value
--- | ---
Method | POST
URL | /api/v1/report/aggregation/download
Content-Type | application/json

*Request Body:*
```json
{
    "companyId": "2312312312",
    "sort": {
                "field": "time",
                "asc": true 
            },
    "filters":[
           {
               "field": "date",
               "start": "01/01/2011",
               "end": "02/02/2014"
           },
           {
               "field": "userName",
               "value": ["Bob Marley", "Andrew Voitov"]
           },
           {
               "field": "projectName",
               "value": ["AAA", "bbb", "CcC"]
           },
           {
               "field": "role",
               "value": ["Developer", "QA"]
           },
       ],
    "groupBy": ["userName", "projectName"]
}
```
*Response:*
```json
{
    "url":"/report/download/report_N1Ccxs4ze.csv"
}
```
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