1. Returning `None`

    The http response will be empty.

2. Returning a `str`

    The response body will be the `str`.

3. Returning a `dict`

    |Possible fields|Affects|Required|Description|
    |-|-|-|-|
    |`status`|Header|No|The response status code. (See [`RequestHandler.set_status`](http://www.tornadoweb.org/en/stable/web.html#tornado.web.RequestHandler.set_status))|
    |`header`|Header|No|A `dict`, containing all the fields you would like to set. (See [`RequestHandler.add_header`](http://www.tornadoweb.org/en/stable/web.html#tornado.web.RequestHandler.add_header))|
    |`data`|Body|No|A `str` to be written into the response body.|

    Specifically, if you want to respond a `json`, use `mktornado.json`. This will wrap your data into a `dict` with proper headers:

    ```
    @mktornado.bind_url("/api", "get")
    def api(id):
        '''
        :type id: int
        '''
        data = {}
        # TODO do stuff here
        return mktornado.json(data)
    ```

---

[[<< Taking parameters|Taking parameters]] | [[^ Usage ^|Usage]] | [[Starting the server >>|Starting the server]]