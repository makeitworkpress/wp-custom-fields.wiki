Welcome to the wp-custom-fields wiki! We are glad that you are considering to use WP Custom Fields in your next WordPress development project. 

The wp custom fields framework is an options framework for WordPress aimed at speeding-up plug-in and theme development.

WP Custom Fields allows you to:
* Add custom option screens in the admin dashboard
* Add custom meta boxes to posts, taxonomies and users
* Add (custom) customizer fields and panels

## Installation
Include the src code within your theme or plugin. Load the required files using an autoloader, either manually or through composer. We also have a [sample autoloader available at GitHub](https://github.com/makeitworkpress/wp-autoload). 

If you are not using an autoloader, you have to manually require all .php files within the src/ and src/fields/ folder.

## Create a instance
Before you can add fields, you have to create an instance of the WP_Custom_Fields framework in the following manner:
```php
$fields = MakeitWorkPress\WP_Custom_Fields\Framework::instance();
```

More information on modifying this instance can be found on the [Instance Page](https://github.com/makeitworkpress/wp-custom-fields/wiki/Modifying-The-Instance) of this wiki.

## Adding Option Fields
This is a basic example of adding an option screen


How to [add custom metaboxes](https://github.com/makeitworkpress/wp-custom-fields/wiki/Adding-Custom-Metaboxes), [option pages](https://github.com/makeitworkpress/wp-custom-fields/wiki/Adding-Option-Pages) or [customizer settings](https://github.com/makeitworkpress/wp-custom-fields/wiki/Adding-Customizer-Settings) is explained on their respective pages in the wiki.

The possible parameters for each field are explained in the [fields page](https://github.com/makeitworkpress/wp-custom-fields/wiki/Fields).




