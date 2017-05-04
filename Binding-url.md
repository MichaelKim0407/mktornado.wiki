Declare a function and decorate it with `bind_url`:

```
@mktornado.bind_url("/")
def hello():
    return "Hello world!"
```

Specify `get` or `post`:

```
@mktornado.bind_url("/test", "get")
def test():
    return "Test GET"
```

---

[[^ Usage ^|Usage]] | [[Taking parameters >>|Taking parameters]]