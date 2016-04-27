Use page to render html to the browser.
It is a handy wrapper around [[mustache]].

- [Basics](#basics)
	- [Render a template with data](#render-a-template-with-data)
	- [Render a static template](#render-a-static-template)
	- [Set browser title](#set-browser-title)
- [Extras](#extras)
	- [Showing error or exception](#showing-error-or-exception)
	- [Adjust default error template](#adjust-default-error-template)
- [Syntax](#syntax)
- [Remarks](#remarks)
	- [Template location](#template-location)


# Basics

### Render a template with data

``` php
$template_data = array(
	'greeting' => 'Hello',
	'planet'   => 'World',
);

$page = new fem\page('Home');
$page->show('home', $template_data);
```

This will load a template from `application/templates/home.html` and use [[mustache]] to render it.


### Render a static template

``` php
$page = new fem\page();
$page->show('some_group/a_template');
```

This will load a template from `application/templates/some_group/a_template.html`.


### Set browser title

``` php
$page = new fem\page('Custom title to appear in the browser tab');
$page->show('home');
```


# Extras

### Showing error or exception

_todo_


### Adjust default error template

_todo_


# Syntax

``` php
void __construct(string $title=null)
```

``` php
void show(string $template, array $data=[])
```


# Remarks

### Template location

Templates are searched in `application/templates` directory.
See [[mustache]] for changing that location.
