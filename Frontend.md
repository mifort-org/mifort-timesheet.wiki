### Overview

Mifort Timesheet frontend is based on HTML5/CSS3(SASS)/Angular.

#### Custom Directives

* _bootstrapTabs_ - for left-side vertical tabs
* _tableCell_ - for Calendar page month day cell
* _projectRow_ - for each project on Projects page
* _preferences_ - to with data in Localstorage
* _customDay_ - for each Custom day hexagon on Calendar page
* _propsFilter_ - angular filter for ng-repeat to filter values in Array
* _dropdownFilter_ - for filter popup on Reports page
* _reportDatePicker_ - for filter by dates on Reports page
* _timesheetIntro_ - for Intro Wizard on each page
* _cuttedComment_ - for shortening the long comments on Reports page

**Timesheet**. sd

#### Browsers support
* Edge
* Internet Explorer 9+
* Chrome
* Firefox
* Safari
* Opera

#### Devices support
* Desktop
* Tablet

#### Techologies
Frontend is based on Angular and angular-based libraries. We support the last stable versions of these libraries. Bower
used as package manager for them and Grunt as task runner. SCSS used as CSS preprocessor.

**Frontend Libraries(Bower components)**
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


**Grunt** used for minification, concatenation and versification of frontend resources.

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