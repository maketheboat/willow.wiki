@todo

`[ flag ]`

Technically, flags are not tags, they are special commands which affect how the data is retrieved, formatted and displayed - essentially they are filters.

Currently, Willow only supports 4 flags, which are identified by placing a single letter, or group of single letters inside a matching pair of square brackets, the following examples show some of the possible placements and what effect they have:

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
Note that escaping using both `mb_convert_encoding` & `htmlentities` set to `ENT_QUOTES` - both use `UTF-8` encoding
```
{~ [e] ui~escape {+ <div>{{ variable }}</div> +} ~}
```

### Buffer calling function

This can be useful where you cannot control the process of the function being called, but not recommended, note that the flag is on the willow tag, not the variable:
```
{~ [b] ui~needs_buffering {+ <div>{{ variable }}</div> +} ~}
```