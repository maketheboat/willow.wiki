Willows are essentially PHP functions wrapped in a few additional layer of sugar, but in some cases, we do not require that sweeting and want to use the raw power of PHP in templates.

PHP Function accept [Flags](https://github.com/qstudio/q-willow/wiki/Tags-Flag) and have the following format:

```
{% function %}
```

PHP functions are parsed earlier that Willows, to enable them to return data to the templates for configuration.

In order to return data to the template from a PHP function, it is required to add the [r] flag - as shown in the following example:

```
{~ group~user_dashboard_featured {+ [a] config = post: {% [r] \q\get\query::post_id_by_title{+ dashboard +} %} +} ~}
```

This would update the original template in the buffer map to something like the following:

```
{~ group~user_dashboard_featured {+ [a] config = post: 6 +} ~}
```

In this case, this is useful for a Willow which is shared over multiple templates, but which require the ACF lookup to be run from a specific post ID 