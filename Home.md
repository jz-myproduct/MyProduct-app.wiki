Welcome to the app wiki!

For basic information see [Readme file](https://github.com/jz-myproduct/app/blob/master/README.md).

## Tech stack

* PHP 7.4 (will be updated to PHP 8 soon)
* Symfony 5
* Twig 2.0
* Doctrine 2
* MySQL
* Bootstrap, jQuery and [Bootstrap confirmation](https://ethaizone.github.io/Bootstrap-Confirmation/)

## App structure

The app is using the MVC patttern. Most of the [Symfony best practises](https://symfony.com/doc/current/best_practices.html) are followed. 

Some notes on the app structure:

* Entities are not used in Symfony form. Custom data class (in `src/FormRequest`) is created for each form. If necessary, custom Constraint is created in `src/Constraint`).
* Handler (in `src/Handler`) is created for each controller action that edits entity/entities. Handlers are also created for complex redirect logic.
* View classes (in `src/View`) prepares data for the View. The view class is called in controller and it returns data view controller passes to the template.


