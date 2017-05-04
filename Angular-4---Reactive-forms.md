# Angular 4 - Reactive forms - The journey to totally - dynamic form generator - Part 1
## Motivation
In most of our applications (especially in the REST ones), we will need to use forms as our
main tool (to add/update our data). In most the cases we find ourselves writing a standard
form html template with the field names and the validation messages and ng-ifs.

My motivation is to make a single component that gets an JS Object (hard-coded or from a
DB) and will generate all the template for you, including:
* field name and template
* field label
* field value
* field validation types (and their messages)
* vireos types of fields (known ones like textbox and checkbox and a custom ones that
are custom created)
* and much more complicated things that we can do in a non simple form

## How to get there
In order to get there we need to check what tools the Angular world has to offer:
### Template-driven forms
the good old Template driven way to create forms (more like the AngularJs 1.x way) by using the ngModel directive for our 2 way binding and the ngForm directive to hold all the state of the form (for validations and state managing), this means less code in the component class.

This case is good for the simplest most shortest forms to fill.

The problems with this way is that all of the template is hardcoded (also the field names) and the templates will be pretty long and hard to change when time comes. Also more complex things like a live changing form by its state will be hard to write.

Also the [template-driven forms are asynchronous](https://angular.io/docs/ts/latest/guide/reactive-forms.html#!#async-vs-sync) which may complicate development in more advanced scenarios.

I'm sure that you are familiar with this type of technology (as it very similar to AngularJs 1.x), but if not you can read all about it in the official Angular site: [AngularJS -> Guide -> Forms](https://angular.io/docs/ts/latest/guide/forms.html).