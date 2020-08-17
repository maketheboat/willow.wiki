Technically, flags are not tags, they are special commands which affect how the data is retrieved, formatted and displayed - essentially they are filters.

Currently, Willow only supports 4 flags:

* a -> indicates that configuration is passed in an array format
* b -> tells Willow to attempt to buffer the function response data
* e -> tells Willow to escape either single variables or the entire Willow response data
* s -> tells Willow to strip_tags from either a single variable or the entire Willow response data

Flags are identified by placing a single letter, or group of single letters inside a matching pair of square brackets, the following examples show some of the possible placements and what effect they have:

### Escape a single property of the returned data array:
```
{~ ui~example {+ <div>{{ [e] needs-escaping }}</div> +} ~}
```

### Remove all html tags from a single property of the returned data array:
```
{~ ui~example {+ <div>{{ [s] needs-escaping }}</div> +} ~}
```

### Combine both above filters:
```
{~ ui~example {+ <div>{{ [es] needs-escaping-and-stripping }}</div> +} ~}
```

### Escape entire willow response - this will include any markup:
Note that escaping uses both `mb_convert_encoding` & `htmlentities` set to `ENT_QUOTES` - both use `UTF-8` encoding
```
{~ [e] ui~escape {+ <div>{{ variable }}</div> +} ~}
```

### Passing configuration in a string-formatted array:

```
<div class='col-12'>Escaped Value is -> <strong>{~ ui~escaped {+
	[a] markup = 
		template: "{{ [e] escaped }}"
+} ~}</strong></div>
```

### Buffer calling function

This can be useful where you cannot control the process of the function being called, but not recommended, note that the flag is on the willow tag, not the variable:
```
{~ [b] ui~needs_buffering {+ <div>{{ variable }}</div> +} ~}
```

### Notes:

* Filters are collected as data is buffered in and applied before tags are replaced with data.
* Currently, it is not possible to extend the available filters, but this is a simple task that will be added in a future release - however, flags should be seen as a "work-around" rather than a preferred process, used to control the process and format of data where developers cannot or should not alter the called function, such as in the case of working with core WordPress functions or 3rd party plugins which echo data etc.