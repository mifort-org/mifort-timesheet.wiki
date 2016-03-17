## Timesheet API
***

## Project API
***

## Company API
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
##### Response:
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
            "userId": "13",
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
***

## Errors 
***