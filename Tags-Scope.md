Scope tags define the data element from a returned data array to loop over and are used in the following format:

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

_* group context requires the Q plugin to automatically run ACF lookups_