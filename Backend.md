### Overview

#### Domain model
Timesheet application has an easy domain model. There are several basic domain objects: User, Company, Project, Assignment and Timesheet entry.
[Picture 1]

**Timesheet**. Timesheet entry is 1 row in Timesheet table. It's a main domain entity because It contains time and comment fields for each day for each employee. Timesheet entry contains time field (numeric field: float and integer), comment, role, date, id, userId. We use schema less solutions and it allows us to add any additional field without any difficultes. If user has several timesheet entries for ine date, application will store it in separate entities with the same date field.

**User**. Each user is saved as separate document. User entity fields: id, displayName(we get it from Google account), email, companyId, role (role in the company: Owner, Manager, Employee), array of assignments, external (object with external Google data).
Timesheet application need the following Google account data:
* https://www.googleapis.com/auth/userinfo.email - View your email address
* https://www.googleapis.com/auth/userinfo.profile - View your basic profile info

#### Rest services architecture
First of all backend is a banch of [[Rest|Rest API]] services. Rest API allows to implement as many clients as developers wish. They can be Web client, mobile applications, command line tools, messagers(Skype, Slack, etc.).
Each domain entity has full set of needed and customizable Rest services. 

#### Techologies
Backend is based on Express and NodeJS. We support the last stable versions of these frameworks. By default application has JSON size limitation of 1mb.

**Dependencies**
* express
* body-parser
* connect-mongo
* cookie-parser
* csv-stringify
* ejs
* express-session
* express-validator
* moment
* mongodb
* passport
* passport-google-oauth
* request
* shortid
* validator
* winston