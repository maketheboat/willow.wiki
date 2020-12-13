Comment tag also accept [flags](https://github.com/qstudio/q-willow/wiki/Tags-Flag), and have three possible use-cases.

Willow Comments use the following format:

```
{! comment !}
```

### HTML Comment

HTML comments renderer inline in the output HTML document

```
{! [html] This is an HTML comment !}
```

Returns:

```
<!-- This is an HTML comment -->
```

### PHP Comment

PHP comments are printed to the PHP debug log, if certain [debugging settings](https://github.com/qstudio/q-willow/wiki/Debugging-And-Logging) conditions are met, if not, they are discarded and removed from the output HTML

```
{! [php] This is a PHP comment !}
```

Returns nothing 

### Willow Comment

Willow comments are not rendered to HTML or echoed in PHP logs, they are simply used to leave comments in templates.

```
{! This is an Willow comment !}
```

Returns nothing

### Combining flags

Comments can also be used with multiple flags, the following example would both render an HTML comment and also write to the PHP log file:

```
{! [html, php] This is an HTML and PHP comment !}
```

Returns:

```
<!-- This is an HTML and PHP comment -->
```