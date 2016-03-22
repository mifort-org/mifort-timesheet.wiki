### Overview

Mifort Timesheet frontend is based on HTML5/CSS3(SASS)/Angular. It has five basic modules with business logic: Calendar, Employees, Projects, Report and Timesheet. Each of the modules has no dependencies on other.

#### Browsers support
* _Internet Explorer 10+_
* _Edge_
* _Chrome_
* _Firefox_
* _Safari_
* _Opera_

#### Devices support
* _Desktop_
* _Tablet_

#### Techologies
Frontend is based on Angular and Angular-based libraries. We support the last stable versions of these libraries. [Bower](https://github.com/mifort-org/mifort-timesheet/tree/master/frontend/bower_components)
used as package manager for them and [Grunt](https://github.com/mifort-org/mifort-timesheet/blob/master/Gruntfile.js) as task runner. SCSS used as CSS preprocessor.

**Frontend Libraries([Bower components](https://github.com/mifort-org/mifort-timesheet/tree/master/frontend/bower_components))**
* _jquery.js_ - JavaScript library to work with HTML document traversal and manipulation, event handling, animation, and Ajax
* _angular.js_ - JavaScript MVW Framework
* _angular-route.js_ - provides routing and deeplinking services and directives for angular apps
* _ui-bootstrap-tpls.js_ - ui-bootstrap.min.js + html templates
* _underscore.js_ - provides a whole mess of useful functional programming helpers without extending any built-in objects
* _moment.js_ - full featured date library for parsing, validating, manipulating, and formatting dates
* _angular-moment.js_ - AngularJS directive and filters for moment.js
* _angular-cookies.js_ - provides a convenient wrapper for reading and writing browser cookies
* _ui-grid.min.js_ - Angular grid
* _clickoutside.directive.js_ - Angular directive to detect a click outside of an elements scope
* _daterangepicker.js_ - date range picker component for Bootstrap
* _ng-bs-daterangepicker.js_ - Angular directive for bootstrap-daterangepicker
* _angular-ui-notification.js_ - service providing simple notifications using Bootstrap 3 styles with css transitions for animating
* _select.js_
* _angular-sanitize.js_ - provides functionality to render HTML
* _intro.js_ - step-by-step guide and feature introduction
* _angular-intro.js_ - an angularjs directive that wraps intro.js functionality

**[Custom Directives](https://github.com/mifort-org/mifort-timesheet/tree/master/frontend/components)**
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

**[Grunt](https://github.com/mifort-org/mifort-timesheet/blob/master/Gruntfile.js)** used for minification, concatenation and versification of frontend resources.

**Grunt plugins**
* _grunt-contrib-watch_ - run predefined tasks whenever watched file patterns are added, changed or deleted
* _grunt-contrib-clean_ - clean files and folders
* _grunt-contrib-copy_ - copy files and folders
* _grunt-contrib-concat_ - concatenate files
* _grunt-mkdir_ - create directories with Grunt
* _grunt-remove_ - remove directory and files
* _grunt-usemin_ - replaces references to non-optimized scripts or stylesheets into a set of HTML
* _grunt-ng-annotate_ - angular dependency injection annotations
* _grunt-contrib-uglify_ - minify files with UglifyJS
* _grunt-contrib-cssmin_ - Minify CSS
* _grunt-notify_ - automatic desktop notifications for Grunt errors and warnings
* _grunt-cache-breaker_ - cache-breaker, appends a timestamp or md5 hash to any urls
* _grunt-angular-templates_ - concatenate & register your AngularJS templates in the $templateCache

#### Customizability 

**How to add a new module(page)?**

1. Create folder and add Controller, Service, Template and SCSS styles into it if needed under the [frontend](https://github.com/mifort-org/mifort-timesheet/tree/master/frontend) directory
2. Create angular.module in your javascript file for new module, define template and routing settings for it
3. Insert your module as an dependency into [app.js](https://github.com/mifort-org/mifort-timesheet/blob/master/frontend/app.js)
```javascript
angular.module('mifortTimesheet', [
    'ngRoute',
    'ngCookies',
    ...

    'mifortTimesheet.login',
    'mifortTimesheet.company',
    'mifortTimesheet.projects',
    'mifortTimesheet.timesheet',
    'mifortTimesheet.calendar',
    'mifortTimesheet.report',
    'mifortTimesheet.employees'
])
```
4. Add new tab for your module to scope.tabs array in [bootstrapTabs.js](https://github.com/mifort-org/mifort-timesheet/blob/master/frontend/components/tabs/bootstrapTabs.js) directive
```javascript
scope.tabs = [
        {
            title: scope.companyName,
            url: 'company',
            active: false,
            available: userRole == 'owner'
        },
        {
            title: 'Projects',
            url: 'projects',
            active: false,
            available: userRole == 'owner' || userRole == 'manager'
        },
        ...
    ];
```


The similar approach can be used for any part of application. Just change it, comment it, create issues. This is Open Source!