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
   "field": "project",
   "value": [
       {
           "name": "Bla",
           "active": true
       },
       {
           "name": "Fdsfdfsdf",
           "active": true
       }]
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