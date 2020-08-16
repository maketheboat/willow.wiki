All Willow tags include a matching opening and closing pair, starting and ending with a curly bracket and one other internal character, as follows:


***


`{~ willow ~}`

**Willows** are the most commonly used tag, along with `{{ variables }}` and are essentially functions, they accept `{+ arguments +}` and `{@ loops @}` or `[ flags ]`

Example:

`{~ ui~example {+ <div>Willow is {{ example }}</div> +} ~}`

This tag call tries to find the **ui** ( context ) **example** ( task ) method ( ui::example() ) and wrap the return data in simple html: 

Return:

`<div>Willow is Flexible</div>`

Read more about [Variable Tags](https://github.com/qstudio/q-willow/wiki/Willow-Tags-Willow)

***

`{{ variable }}`

**Variables** are "placeholders" which are replaced by the data returned from the calling method, they are usually placed inside "Willow" tags or blocks, they accept `[ flags ]`

Example:

`{~ ui~unescaped {+ <div>Willow {{ [e] unescaped }} Oak</div> +} ~}`

This tag call tries to find the **ui** ( context ) **unescaped** ( task ) method ( ui::unescaped() ) and apply `htmlentities()` escaping via the [e] flag to the variable data: 

Return:

`<div>Willow Isn&#039;t Oak</div>`

Read more about [Willow Tags](https://github.com/qstudio/q-willow/wiki/Willow-Tags-Variable)

`{+ argument +}`

`{@ loop @}`

{: scope :}

{% php_function %}

{# php_variable #}

{> partial <}

{! comment !}

The only additional tag available currently is the flag tag, which is composed of an opening and closing square bracket:

[ flag ]

Flags are placed within other Willow tags to control the format and usage of returned data.