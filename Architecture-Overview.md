Timesheet is the first independent web application from Mifort business automation suite. The application can be integrated in Mifort business automation block of applications. It will be usefull for companies, which want to have easy way to control time of employees/managers/freelancers. 

## Common applications integration schema
Integration is based on a message bus.
![Integration diagramm](https://cloud.githubusercontent.com/assets/12434689/13293600/5383678c-db31-11e5-9297-f78aeadb09c7.png)

##### Advantages of this approach:
- easy and flexible scalability
- simple update and adding of a new version of each subsystem
- application independence
- free deployment strategy
- common message structure

##### Disadvanteges:
- asynchronous update
- common message bus is a bottleneck of integration
- difficult to change a common message format

## Timesheet high-level architecture
Timesheet application has a really simple structure.
![Deployment schema](https://cloud.githubusercontent.com/assets/12434689/13293658/9222c424-db31-11e5-83bc-3352926761f8.png)

Each part of application can be deployed separatly. Backend part is a bunch of well-designed JSON Rest APIs, which can be used by any clients. Description of Rest API can be found [[here|Rest API]]. Frontend is a web-client for Rest API with intuitive design and modern technologies. To start using web application click [here](https://timesheet.mifort.org/).

Timesheet application is based on Rest API. The following diagram shows the base HTTP request lifecycle of each Rest API call.
![Request lifecycle](https://cloud.githubusercontent.com/assets/12434689/13293750/12fb9d50-db32-11e5-885d-c16f03c37441.png)

## Frameworks and deployment artifacts
Our application is based on the last NodeJS(5.x) + Express framework. MongoDB is used as DB storage. MongoDB is one of the most popular/stable/supportable NoSQL DB. Frontend is based on AngularJS and Bootstrap.
The full list of dependencies can be found on [[Backend|Backend]] and [[Frontend|Frontend]] overview wiki pages.

## External services dependencies
#### Mailgun
Timesheet application uses Mailgun e-mail service to send user notifications and invitations to use Mifort time-tracking system.

#### Google 
Google authentication is used to Sign In.
Timesheet requests the following Google scopes:
- `https://www.googleapis.com/auth/userinfo.email` - View your email address
- `https://www.googleapis.com/auth/userinfo.profile` - View your basic profile info
 