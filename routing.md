By default, you don't need to fiddle with routing.
But if you want, you can use whatever structure you want.

- [Basics](#basics)
	- [Default mapping to controllers](#default-mapping-to-controllers)
- [Extras](#extras)
	- [Adjust default route](#adjust-default-route)
	- [Define custom routes](#define-custom-routes)
	- [Set another base path instead of controllers](#set-another-base-path-instead-of-controllers)
	- [Disable auto instantiation](#disable-auto-instantiation)
- [Syntax](#syntax)
	- [Arguments](#arguments)
- [Remarks](#remarks)
	- [Allowed characters](#allowed-characters)


# Basics

### Default mapping to controllers

Everything in the url path is mapped directly to a controller's file name.
I.e. `http://hostname/foo` will `require_once` the `application/controllers/foo.php` file.

**Note:** this automatic mapping is fine for getting started, but you soon might need to [Define custom routes](#define-custom-routes).
Also see the [Remarks](#remarks) for some caveats.


### Define custom routes

_todo_


# Extras

### Adjust default route

_todo_


### Disable auto instantiation

When using the [Default mapping to controllers](#default-mapping-to-controllers), classes are auto instantiated.
I.e. route `/foo` executes `require_once foo.php; new foo($url, $method, $arguments);`.

Disable auto instantiation by extending the class and setting `$auto_instantiation` to `false`:

``` php
<?php

namespace projectname\helpers;
use alsvanzelf\fem;

class routing extends fem\routing {
	protected $auto_instantiation = false;
}
```


### Set another base path instead of controllers

_todo_


# Syntax

_todo_


### Arguments

_todo_


# Remarks

### Allowed characters

In general, any character which a browser accepts is allowed as part of the route. However:

- The [Default mapping to controllers](#default-mapping-to-controllers) only allow alphanumeric characters, underscore, dash, and slash (`a-zA-Z0-9/_-`).
- When you [Defined custom routes](#define-custom-routes), you'll need to escape certain characters as the route is seen as part of a regular expression (`{^'.$route.'$}`).
