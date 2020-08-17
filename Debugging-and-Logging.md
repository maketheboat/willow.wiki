WP_Debug must be set to `true` in order to write to log file and the plugin static property $debug OR an external debug control must be set to true + debugging is controlled either on a context, context + task level or directly via template config->debug = true setting

Willow has its own dedicated debug file, called `willow.log`, which is located in the root or the wp-contents directory.

### Enable Global Debugging

Willow load a global context file, located at `library/view/context/global.php` - this includes top level settings, as follows:

```
// return an array ##
return [ 'global' 			=> [

	'config'				=> [
		
		// run ALL contexts ##
		'run' 				=> true,
		
		// ALL context debugging ##
		'debug'				=> false,

		// return strategy
		'return'       	 	        => 'echo'

	],

]];
```
Configuration files are loaded in order as follows: 

1. Child Theme ( if any and active )
2. Parent Theme ( if any and active - if not using child<>parent pair, this will be the current active theme )
3. Extensions ( configuration loaded via extended contexts who have defined a [lookup](https://github.com/qstudio/q-willow/wiki/Configuration) value )
4. Plugin ( in the current set-up, this is the Q plugin, if active )
5. Willow - currently, only the global.php configuration file is shipped with Willow

Configuration is loaded in a contextual sense, based on tags parsed from the current template - debugging options control if this is stored in the wp_options table of the application database, as a transient - or pulled directly from the files ( which is presumably slower, but more direct for debugging purposes, as it avoid any caching ).

The filters that load configuration are located in "library/core/config.php" and run as follows:

```php
// filter Willow Config ##
// Priority -- Q = 1, Q Plugin = 10, Extension = 10, Parent Theme = 100, Child Theme = 1000 ##
\add_filter( 'q/willow/config/load', 
	function( $args ){
		$source = null; // context source ##
		return self::filter( $args, $source );
	}
, 1, 1 );

\add_filter( 'q/willow/config/load', 
	function( $args ){
		$source = 'plugin'; // context source ##
		return self::filter( $args, $source );
	}
, 10, 1 );

\add_filter( 'q/willow/config/load', 
	function( $args ){
		$source = 'extend'; // context source ##
		return self::filter( $args, $source );
	}
, 50, 1 );
		
\add_filter( 'q/willow/config/load', 
	function( $args ){
		$source = 'parent'; // context source ##
		return self::filter( $args, $source );
	}
, 100, 1 );

\add_filter( 'q/willow/config/load', 
	function( $args ){
		$source = 'child'; // context source ##
		return self::filter( $args, $source );
	}
, 1000, 1 );
```
In order to understand the finer details of how load priority works, it would make sense to study the [file](https://github.com/qstudio/q-willow/blob/master/library/core/config.php) directly.

### Enable Context Debugging

### Enable Debugging per Willow

In the following example, we are enabling debugging for the called Willow:

```
{~ group~frontpage_work{+ [a] 
	config = debug: true & 
	config->post = {% [r] get_site_option{+ page_on_front +} %} 
+} ~}
```

The result of this configuration setting will be to include a new key `frontpage_work` in the debug output, which will include all recorded events in the processing of the function data and output.

### Notes:

* Many aspects of how the debugging process works can be controlled via filters, from the file location to the default log keys to include - in order to understand better how this works, please via the [code](https://github.com/qstudio/q-willow/blob/master/library/core/log.php)