This checklist serves developers to validate an `Op` implementation.

#### Annotation

* [ ] `@Plugin(type = Ops.<Namespace>.<Name>.class)`
* [ ] `@Parameter(type = INPUT/OUTPUT)`

#### Documentation

* [ ] `Op` description
* [ ] Parameter description

#### Categorization

* [ ] `Op` namespace

#### Tests

* [ ] `Op` test
* [ ] `Op` namespace test
* [ ] Inherit `AbstractOpTest`


#### Best practices for style and performance

* [ ] `final` method arguments
* [ ] Caching of OpService.
* [ ] Use imagej-ops code-formater and cleanup [settings](https://github.com/imagej/imagej/tree/master/config) 

