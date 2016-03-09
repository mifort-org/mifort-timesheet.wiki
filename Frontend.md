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
* _Edge_
* _Internet Explorer 9+_
* _Chrome_
* _Firefox-
* _Safari_
* _Opera_

#### Devices support
* _Desktop_
* _Tablet_

#### Techologies
Frontend is based on Angular and angular-based libraries. We support the last stable versions of these libraries. Bower
used as package manager for them and Grunt as task runner. SCSS used as CSS preprocessor.

**Frontend Libraries(Bower components)**
* _jquery.js_
* _angular.js_
* _angular-route.js_
* _ui-bootstrap-tpls.js_
* _underscore.js_
* _moment.js_
* _angular-moment.js_
* _angular-cookies.js_
* _ui-grid.min.js_
* _clickoutside.directive.js_
* _daterangepicker.js_
* _ng-bs-daterangepicker.js_
* _angular-ui-notification.js_
* _select.js_
* _angular-sanitize.js_
* _intro.js_
* _angular-intro.js_


**Grunt** used for minification, concatenation and versification of frontend resources.

**Grunt plugins**
* _grunt-contrib-watch_
* _grunt-contrib-clean_
* _grunt-contrib-copy_
* _grunt-contrib-concat_
* _grunt-mkdir_
* _grunt-remove_
* _grunt-usemin_
* _grunt-ng-annotate_
* _grunt-contrib-uglify_
* _grunt-contrib-cssmin_
* _grunt-notify_
* _grunt-cache-breaker_
* _grunt-angular-templates_