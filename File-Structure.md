The location and structure of certain files are very important to how Willow works, so understanding the lookup process is equally important.

Data is gathered greedily, but merged logically - Willow out-of-the-box will search for configuration settings within itself, within the [Q Plugin](https://github.com/qstudio/q), a parent or child theme - in that order and will merge all collected data, prioritizing the later over the former, while trying to ensure that all required configuration settings are present - from the simple base model found in the file `library/view/context/global.php` [View](https://github.com/qstudio/q-willow/blob/master/library/view/context/global.php)

### Naming Conventions

When a template calls a willow - for example `{~ post~title ~}` Willow will look for configuration settings in the following locations, in the following order:

* `wp-content/theme/child/library/view/context/child/post/post~title.php`
* `wp-content/theme/child/library/view/context/child/post/post.php`
* `wp-content/theme/child/library/view/context/global.php`
* `wp-content/theme/child/library/view/context/parent/post/post~title.php`
* `wp-content/theme/child/library/view/context/parent/post/post.php`
* `wp-content/theme/child/library/view/context/global.php`
* `wp-content/plugin/EXTENDED_PLUGIN/library/view/context/post/post~title.php`
* `wp-content/plugin/EXTENDED_PLUGIN/library/view/context/post/post.php`
* `wp-content/plugin/EXTENDED_PLUGIN/library/view/context/global.php`
* `wp-content/plugin/Q/library/view/context/post/post~title.php`
* `wp-content/plugin/Q/library/view/context/post/post.php`
* `wp-content/plugin/Q/library/view/context/global.php`
* `wp-content/plugin/q-willow/library/view/context/post/post~title.php`
* `wp-content/plugin/q-willow/library/view/context/post/post.php`
* `wp-content/plugin/q-willow/library/view/context/global.php`

Each time a file is successfully found, its data is gathered and merged into a single data array

_There are additional lookup options and checks not listed above, but this gives a good general idea of the order and process_

### Lookup Process

When a template calls a willow - for example `{~ post~title ~}` - Willow will firstly read any configuration passed inside template arguments, and then try to locate any relevant configuration files - it looks in defined places, in a defined order, limiting it's search by the define `context` and `task` - in this case `post` + `title`

Willow will search for configuration files globally, contextually and also based on context + task - searching defined locations in a set order:

* Child Theme ( if any and active )
* Parent Theme ( if any and active - if not using child<>parent pair, this will be the current active theme )
* Extensions ( configuration loaded via extended contexts who have defined a lookup value )
* Plugin ( in the current set-up, this is the Q plugin, if active )
* Willow - currently, only the global.php configuration file is shipped with Willow

If there are multiple context~task files, for example a `context/global.php` in Willow and also one in the child theme - then both files are loaded and the values are merged, with the later loaded ( in this case, higher priority - Child ) values being taken over the first loaded values - so if Willow defines debugging as `false`, but the same value is set to `true` in the child configuration file, then the child value will be used.

In order to understand the finer details of how load priority works, it would make sense to study the [config file](https://github.com/qstudio/q-willow/blob/master/library/core/config.php) directly.

### Parent / Child

By default, child theme data is loaded over parent, following the standard priority of both Willow and WordPress - however, it is also possible to carry both child and parent theme data inside the parent theme ( useful in cases where the parent theme acts as a reusable template ) by adding the following file structure to the parent theme:

_base directory_ `library/view/context/`

* parent
    * post.willow
* child
    * post.willow

This set-up may not work for many, nor make sense to all, but used correctly, it allows parent themes to define settings for child themes, which "might" one day move to the child theme itself...

### Extending lookup locations

As Willow contexts can be extended, it is also required to allow plugins to extend the configuration lookup locations, this can be achieved by adding the `lookup` parameters to the context extension callback, as shown in the following example:

```php
public static function __run() {
	
	// check for willow ##
	if( ! class_exists( 'q_willow' ) ){ return false; }

	$class = new \ReflectionClass( __CLASS__ );
	$methods = $class->getMethods( \ReflectionMethod::IS_PUBLIC );
	foreach( $methods as $key ){ $public_methods[] = $key->name; } // match format returned by get_class_methods() ##

	// register new class methods ##
	\add_action( 'after_setup_theme', function() use ( $public_methods ) {
		\q\willow\context\extend::register([ 
			'context' 	=> 'user',#str_replace( __NAMESPACE__.'\\', '', __CLASS__ ), 
			'lookup'	=> \q_user::get_plugin_path( 'library/view/context/' ), // allow for extended .willow lookups ##
			'class' 	=> __CLASS__,
			'methods' 	=> $public_methods // public only 
		]);
	}, 2 );

}
```

In this example, we are telling Willow to also look in the path `wp-content/plugin/q-user/library/view/context/` when running checks for willow configuration files.