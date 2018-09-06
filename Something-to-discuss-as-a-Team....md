# Angular Template Driven Vs Model Driven Forms

### Template Driven Forms Features
* Easy to use
* Suitable for simple scenarios and fails for complex scenarios
* Similar to AngularJS
* Two way data binding(using [(NgModel)] syntax)
* Minimal component code
* Automatic track of the form and its data(handled by Angular)
* Unit testing is another challenge

### Reactive Forms Features

* More flexible, but needs a lot of practice
* Handles any complex scenarios
* No data binding is done (immutable data model preferred by most developers)
* More component code and less HTML markup
* Reactive transformations can be made possible such as
* * Handling a event based on a debounce time
* * Handling events when the components are distinct until changed
* * Adding elements dynamically
* Easier unit testing

### Articles
* [Why It’s Time to Say Goodbye to Angular Template-Driven Forms](https://netbasal.com/why-its-time-to-say-goodbye-to-angular-template-driven-forms-350c11d004b)
* [Angular Forms Guide - Template Driven and Reactive Forms](https://blog.angular-university.io/introduction-to-angular-2-forms-template-driven-vs-model-driven/)
* [Angular template-driven forms and reactive forms in a nutshell](https://medium.com/@steffen.klepke/angular-template-driven-forms-and-reactive-forms-in-a-nutshell-f09f3b2fb2dc)