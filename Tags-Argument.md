Willow Argument Tags are commonly used to passed configuration options to [Willow Tags](https://github.com/qstudio/q-willow/wiki/Tags-Willow) and have the following format:

{+ arguments +}

Willows can be run without passing arguments, if they collect their [configuration](https://github.com/qstudio/q-willow/wiki/Configuration) from a file, but it is often necessary to pass additional configuration, or, for example to enable debugging via inline arguments - here is an example:

```
<div class='col-12'>Escaped Value is -> <strong>{~ ui~escaped {+
	[a] markup = 
		template: "{{ [e] escaped }}"
+} ~}</strong></div>
```

This Willow calls the ui::escaped class method and passes the markup->template to wrap around the returned data value - while also defining that the value of the `escaped` key should be escaped - via the [e] escape flag. 

### Markup

Willow will render returned data values without any markup, however, it is important to note that the default {{ variable }} template will only with a single data->value and is assigned to match the task name.

In both examples, we presume that Willow is returned "good" data, in the format of an array with a single key matching the willow->task name which has a value of "This Worked", like such:

```
array(
    'example' => 'This Worked'
)
``` 

Here are a few examples to demonstrate how this works:

`{~ ui~example ~}` will render `This Worked`

`{~ ui~example {+ {{ example }} +} ~}` will also render `This Worked`

`{~ ui~example {+ <div>{{ example }}</div> +} ~}` will render `<div>This Worked</div>`

```
<div class='col-12'>Somehow, <strong>{~ ui~example {+
	[a] markup = 
		template: "{{ example }}"
+} ~}</strong> too :)</div>
```

will render `<div class='col-12'>Somehow, <strong>This Worked</strong> too :)</div>`

`{~ ui~example {+ {{ bad }} +} ~}` will render nothing, as the variable key name does not match