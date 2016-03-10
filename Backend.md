### Overview
Mifort Timesheet backend is based on NodeJS + Express + MongoDB. Backend gives Rest API for CRUD operations, report generation, field configuration, email notification. 

#### Domain model
Timesheet application has an easy domain model. There are several basic domain objects: User, Company, Project, Assignment and Timesheet entry.

[[images/Domain.png]]

**Timesheet**. Timesheet entry is 1 row in Timesheet table. It's a main domain entity because It contains time and comment fields for each day for each employee. 
Timesheet entry fields:
+ time - numeric field: float and integer
+ comment
+ role
+ date
+ id
+ userId

We use schema less solutions and it allows us to add any additional field without any difficultes. If user has several timesheet entries for one date, application will store it in separate entities with the same date field.

**User**. Each user is saved as separate document. 
User entity fields: 
+ id
+ displayName - we get it from Google account
+ email
+ companyId
+ role - role in the company: Owner, Manager, Employee
+ assignments - array of assignments
+ external - object with external Google data.

Timesheet application need the following Google account data:
* https://www.googleapis.com/auth/userinfo.email - View your email address
* https://www.googleapis.com/auth/userinfo.profile - View your basic profile info

**Company**. This entity represent company which uses Mifort Timesheet as a timetracking system. 
Company fields:
+ id
+ name
+ emails - array of emails where system will send invitation 
+ template - the object contains a set of default fields for timesheet. Template is used to build timesheet fields/columns. Template is also used to fill default value for timesheet for whole company
+ periods - nested array of periods. Period is just 2 dates: start and end date. Period is used to specify time intervals how employees will fill their timesheets
+ availablePositions - array of positions of company. Default values: CEO, CTO, Designer, Developer, Junior Developer, Junior QA, Manager, QA, Senior Developer, Senior QA, Teamlead, UX
+ dayTypes - nested array of day types which is used to define weekends, holidays, etc. Default day types: Weekend, Corporate, Holiday
+ defaultValues - nested array of documents to store day types.

**Project**. Each company can have 1 or more projects. Project has the same fields as a company + companyId. Project has the same field to give possibility to have separate configuration for each project.

**Assignment**. It's an embeedded entity for User. Theese object representes connection between User and project. Each user can be assigned to any count of project. 
Assingment fields: 
+ projectId
+ projectName
+ userId
+ workload.

#### Rest services architecture
First of all backend is a banch of [[Rest|Rest API]] services. Rest API allows to implement as many clients as developers wish. They can be Web client, mobile applications, command line tools, messagers(Skype, Slack, etc.).
Each domain entity has full set of needed and customizable Rest services. 

#### Techologies
Backend is based on Express and NodeJS. We support the last stable versions of these frameworks. By default application has JSON size limitation of 1mb.

**Dependencies**
* _express_ - web framework for NodeJS
* _body-parser_ - middleware to parse HTTP body to JSON
* _connect-mongo_ - used to store sessions in Mongo
* _cookie-parser_ - cookie support
* _csv-stringify_ - used to export reports to CSV file
* _ejs_ - JS template engine (used to render e-mail template)
* _express-session_ - support sessions by cookie
* _express-validator_ - validate request paramets/bodu
* _moment_ - use for Date parse/management
* _mongodb_ - MongoDB driver
* _passport_ - common part of authentication
* _passport-google-oauth_ - Google authentication support
* _request_ - used to call external Rest API (for example MailGun integration)
* _shortid_ - used to generate unique strings (unique request file names)
* _validator_ - validate any string values (used to implement custom validators)
* _winston_ - all log functionality

**External dependencies**
We use MailGun as external service to send notifications. We don't use MailGun npm package. We use MailGun Rest API because it allows to change e-mail service more easy.
Mifort Timesheet supports only Google authentication now. Application needs only base Google info (see above in Domain section). 

Full dependencies list with versions can be founded [here](https://david-dm.org/mifort-org/mifort-timesheet/).

#### Customizability 
**Configuration** 
Timesheet application has a set of configuration variables.
* _NODE_ENV_ - application mode (production, development)
* _MONGOLAB_URI_ - MongoDB URI for application
* _MAIL_API_KEY_ - secret key for external MailGun Sevice
* _GOOGLE_CLIENT_ID_ - Google web application client id (needed for google oauth and to setup requested application rights)
* _GOOGLE_CLIENT_SECRET_ - Google web application secret (needed for google authentication)
* _GOOGLE_CALLBACK_ - callback URI after Google authentication

**Packages**
All backend functionality is placed in 'backend' folder. Rest and public API for each Domain object are in separate files (company.js, project.js, user.js, timelog.js). There are also separate files for each big functionality part(report.js, admin.js, router.js). Rest API functions have prefix _'rest'_. _'lib'_ folder contains common parts which are used for configuration, e-mail integration, db access.

**How to add Rest service to any entities?**
You can just add needed JavaScript function to any file. We recomend to use _'rest'_ prefix fo Rest API. After implementation of JS function just add function to suitable router from router.js. You can also implement your own router and add it to main 'versionRouter' object.

**How to change e-mail notification implementation?**
If you want to change e-mail template, you can just change ejs template from [backend/libs/mail-templates](https://github.com/mifort-org/mifort-timesheet/blob/master/backend/libs/mail-templates/invite.ejs)
If you want to change implementation of e-mail notification, you should change sendInvite(to, companyName) function from [mail.js](https://github.com/mifort-org/mifort-timesheet/blob/master/backend/libs/mail.js).
```javascript
exports.sendInvite = function(to, companyName) {
    console.log("Doing something");
}
```
The similar approach can be used for any part of application. Just change it, comment it, create issues. This is Open Source!