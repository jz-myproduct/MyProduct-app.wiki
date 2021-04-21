Welcome to the app wiki!

For basic information see [Readme file](https://github.com/jz-myproduct/app/blob/master/README.md).

## Tech stack

* PHP 7.4 (will be updated to PHP 8 soon)
* Symfony 5
* Twig 2.0
* DoctrineBundle
* MySQL
* Bootstrap, jQuery and Bootstrap Confirmation

## App structure

The app is using the MVC patttern. Most of Symfony best practises are followed. Some notes on app structure:

* Entities are not used in Symfony form. Custom data class (in `src/FormRequest`) is crated for each form. If necessary, custom Constraint is created in `src/Constraint`)


