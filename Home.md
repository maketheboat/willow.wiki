# Willow ~ A logic-less template engine built for WordPress.

Willow has been designed to meet the needs of both front-end and back-end developers by providing a small, yet powerful set of tags and tools to speed up template development and prototype iteration, and is influenced by other template engines, most notably [Mustache](https://github.com/bobthecow/mustache.php/wiki).

## Key Features:

* Small tag library is easy to learn, use and control
* Logic-less templates ensure a clean separation of concerns, all logic lives in controllers
* Limited access to PHP functions and variables provides better UI development experience
* Portable and re-usable features via [template, array and file](https://github.com/qstudio/q-willow/wiki/Configuration) configuration
* Built-in support for WordPress, * [Advanced Custom Fields](advancedcustomfields.com), extensible and plays nicely with other themes and plugins

## Written in PHP with WordPress as a dependency

Currently this project is developed in the format of a WordPress plugin and has WordPress as a dependency ( using several top-level WordPress functions ), but can eventually be ported to a stand-alone system once more stable and given sufficient demand.

To use willow templates in your project, you will need to install this plugin, then create a [template file](https://developer.wordpress.org/themes/template-files-section/page-template-files/#creating-custom-page-templates-for-global-use) with a .willow extension - for example `test.willow` - and select this template via the WordPress editor.

The pages of the wiki will attempt to demonstrate some common use-cases of Willow as well as documenting its syntaxes and internal workings.

## Hello Willow

All Willow tags include a matching opening and closing pair, starting and ending with a curly bracket and one other internal character, as follows:

```
{~ ui~hello {+ <div>Willow says {{ hello }}</div> +} ~}
```

This tag call tries to find the **ui** ( context ) **hello** ( task ) method ( ui::hello() ) and wrap the return data in simple html: 

```php
class ui {

	public static function hello( $args = null ) {

		// define key + value to render ##
		return [
			'hello' => 'Hello'
		];

	}

}
```

### Return:

```
<div>Willow says Hello</div>
```

Read more about [Willow Tags](https://github.com/qstudio/q-willow/wiki/Willow-Tags)

## Notes

* [Q Studio's](http://qstudio.us/) normal workflow, sees Willow used as one part of a "trilogy" of key tools - the other 2 being the main [Q Plugin](https://github.com/qstudio/q) and a parent / child theme combo built specifically to work with both Q and Willow - we will also publicly release parts of these other tools in the near future.
* ACF lookups require the [Q Plugin](https://github.com/qstudio/q) to be installed and active.
