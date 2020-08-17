PHP Variable are poorly supported and proposed for removal in future releases, currently, only PHP $_GET objects are supported.

It makes more logical sense, and provides greater control to the application developer, that all getting and setting of data be handled inside context methods ( registered class::methods ), rather than making them available to the templates - but this point is still open for discussion ;)

PHP Variables have the following format: 
```
{# php_variable #}
```

Here is a simple example of getting a value from PHP's GET object - in this case we presume the url of the page is as follows "page.com?message=hello":

```
You sent me a {# message #}
```

Which would render in the template

```
You sent me a message
```

### Notes:

All PHP values are sanitized by the WordPress function [sanitize_text_field()](https://developer.wordpress.org/reference/functions/sanitize_text_field/) before being returned to the template for rendering. 