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