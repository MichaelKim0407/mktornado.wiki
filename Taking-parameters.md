Simply add arguments to the function:

```
@mktornado.bind_url("/hi")
def hi(name):
    return "Hi, {}!".format(name)
```

Specify argument types using `docstring`:

```
@mktornado.bind_url("/login")
def login(id):
    '''
    :type id: int
    '''
    logging.debug(type(id))
    return "Logged in as user {}".format(id)
```

As of 0.1.3, you can specify a type `@body` to take the response body.

Making a parameter optional by specifying the argument's default value:

```
@mktornado.bind_url("/delete")
def delete(id, clear_files=False):
    '''
    :type id: int
    :type clear_files: bool
    '''
    # TODO do stuff here
    return "OK"
```

Take a list of argument by specifying parameter type as `list`. Elements contained will be of type `str`. No default value should be given. (See [`RequestHandler.get_arguments`](http://www.tornadoweb.org/en/stable/web.html#tornado.web.RequestHandler.get_arguments))

---

[[<< Biding url|Binding url]] | [[^ Usage ^|Usage]] | [[Returning values >>|Returning values]]