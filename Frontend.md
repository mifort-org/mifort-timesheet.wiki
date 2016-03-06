### Overview

#### Domain model
...
[Picture 1]

**Timesheet**. Timesheet entry is 1 row in Timesheet table. It's a main domain entity because It contains time and comment fields for each day for each employee. Timesheet entry contains time field (numeric field: float and integer), comment, role, date, id, userId. We use schema less solutions and it allows us to add any additional field without any difficultes. If user has several timesheet entries for ine date, application will store it in separate entities with the same date field.


#### Techologies
Backend is based on Express and NodeJS. We support the last stable versions of these frameworks. By default application has JSON size limitation of 1mb.

**Libraries(Bower components)**
* jquery.js
* angular.js
* angular-route.js
* ui-bootstrap-tpls.js
* underscore.js
* moment.js
* angular-moment.js
* angular-cookies.js
* ui-grid.min.js
* clickoutside.directive.js
* daterangepicker.js
* ng-bs-daterangepicker.js
* angular-ui-notification.js
* select.js
* angular-sanitize.js
* intro.js
* angular-intro.js


#### Grunt 
Grunt used for minification, concatenation and versification of front-end resources.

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