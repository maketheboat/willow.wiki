Partial tags are perhaps the simplest WIllow tag to understand and use, as they are not passed by the parser, they take the following format:

```
{> partial <}
```

Partials are simply re-usable collections of html or javascript, such as a button or a call to action, they cannot contain other tags and are not parsed by Willow before being rendered.

Partials are stored as text files with a .willow extension - here is an example from one of our Q Themes:

```
{> search_trigger <}
```

library/view/context/parent/partial/**partial~search_trigger.willow**

```html
<div class="row ml-0">
	<div class="col-12 list-group list-group-flush border-top">
		<div class="list-group-item">
			You can also
			<a 
				class="ml-1 btn btn-primary text-white p-2 q-scroll-top" 
				data-toggle="collapse" 
				data-target="#search_content"
				aria-controls="search_content" 
				aria-expanded="false" 
				aria-label="Search navigation"
				href="#">
				Search our Work
			</a>
		</div>
	</div>
</div>

```

When you call a [Partial](https://github.com/qstudio/q-willow/wiki/Tags-Partial), Willow simply looks for a matching stored configuration file and returns the data, as shown below:

file: q-willow/library/context/partial.php
```
public static function get( $args = null ) {

	return core\config::get([ 'context' => $args['context'], 'task' => $args['task'] ]);

}
```

If not matching context/task pair is found, no data will be returned and the partial will render nothing, being removed from the template by the parser cleanup process.

_The location of the partial file is important due to how the configuration lookups work - [read more](https://github.com/qstudio/q-willow/wiki/File-Structure)_ 