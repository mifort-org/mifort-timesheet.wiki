### Overview

#### Domain model
...
[Picture 1]

**Timesheet**. Timesheet entry is 1 row in Timesheet table. It's a main domain entity because It contains time and comment fields for each day for each employee. Timesheet entry contains time field (numeric field: float and integer), comment, role, date, id, userId. We use schema less solutions and it allows us to add any additional field without any difficultes. If user has several timesheet entries for ine date, application will store it in separate entities with the same date field.


#### Techologies
Backend is based on Express and NodeJS. We support the last stable versions of these frameworks. By default application has JSON size limitation of 1mb.

**Libraries(Bower components)**
*jquery/dist/jquery.min.js
*angular/angular.min.js
*angular-route/angular-route.min.js
*angular-bootstrap/ui-bootstrap-tpls.min.js
*underscore/underscore-min.js
*moment/min/moment.min.js
*angular-moment/angular-moment.min.js
*angular-cookies/angular-cookies.min.js
*angular-ui-grid/ui-grid.min.js
*angular-click-outside/clickoutside.directive.js
*bootstrap-daterangepicker/daterangepicker.js
*ng-bs-daterangepicker/dist/ng-bs-daterangepicker.min.js
*angular-ui-notification/dist/angular-ui-notification.min.js
*ui-select/dist/select.js
*angular-sanitize/angular-sanitize.js
*intro.js/minified/intro.min.js
*angular-intro.js/build/angular-intro.min.js


**Grunt plugins**
* grunt-contrib-watch
* grunt-contrib-clean
* grunt-contrib-copy
* grunt-contrib-concat
* grunt-mkdir
* grunt-remove
* grunt-usemin
* grunt-ng-annotate
* grunt-contrib-uglify
* grunt-contrib-cssmin
* grunt-notify
* grunt-cache-breaker
* grunt-angular-templates