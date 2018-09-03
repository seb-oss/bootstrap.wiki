Some commonly used components and functions like dropdowns, datepickers, table sort  etc. require additional JavaScript or a framework to work and in some cases the basic markup is extended or altered too. To get SEB specific styles for some commonly used modules for angular add the following lines to your styles.scss file before loading `@sebgroup/bootstrap`.

```scss
$enable-ng-bootstrap:           true !default; // add specific styles for ng-bootstrap
$enable-angular-generic-table:  true !default; // add specific styles for angular-generic-table
```