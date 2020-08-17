Scope tags define the data element from a returned data array to increment over and are currently only used inside [Loop Tags](https://github.com/qstudio/q-willow/wiki/Tags-Loop)

Scope tags use the following format:

```
{: scope :}
```

Here is an example, from a user system, which runs a request to Advanced Custom Fields - via the `group` context and loops over the returned indexed array of data in the frontpage_feature key:

```
<div class='col-12 card-columns'>
	{~ group~frontpage_feature {+ [a] 
		config = debug: false & 
		markup = template: " 
		{@ {: frontpage_feature :}
		<div class='card'>
			<div class='card-body'>
				<h5 class='card-title'>{{ title }}</h5>
				<p class='card-text'>{{ content }}</p>
				<a href='{{ url }}' class='btn btn-primary'>More</a>
			</div>
		</div>
		@}"
	+} ~}
</div>
```
### Notes:

* group context requires the [Q Plugin](https://github.com/qstudio/q) to automatically run ACF lookups