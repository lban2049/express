# Response

The `res` object represents the HTTP response that an Express app sends when it receives an HTTP request. The `res` object is an enhanced version of Node.js's own `response` object and supports all of its built-in fields and methods.

In the context of Express, the response object is conventionally named `res`. For a detailed look at the request side, see the [Request (`req`) documentation](./api-reference-request.md).

This document details the properties and methods on the `res` object that are most commonly used in Express applications.

## Properties

### res.app

This property holds a reference to the Express application instance that is using the middleware. It is identical to the `req.app` property in the [Request object](./api-reference-request.md).

```javascript app.js icon=logos:javascript
app.get('/' (req, res) => {
  console.log(res.app.get('trust proxy')); // Access app settings
  res.send('Hello World!');
});
```

### res.headersSent

A boolean property that is `true` if the app has sent the HTTP headers for the response. After they are sent, you can no longer set headers or the status code.

```javascript
app.get('/', (req, res) => {
  console.log(res.headersSent); // false
  res.send('OK');
  console.log(res.headersSent); // true
});
```

### res.locals

An object that contains response local variables scoped to the request, and therefore available only to the view(s) rendered during that request/response cycle (if any). Otherwise, this property is identical to `app.locals`.

This property is useful for exposing request-level information such as the request path name, authenticated user, user settings, and so on.

```javascript
app.use((req, res, next) => {
  res.locals.user = req.user;
  res.locals.authenticated = !req.user.anonymous;
  next();
});
```

## Methods

### res.append(field, [value])

Appends the specified `value` to the HTTP response header `field`. If the header is not already set, it creates the header with the specified value.

| Argument | Type | Description |
|---|---|---|
| `field` | `String` | The header field name. |
| `value` | `String` or `Array` | The value(s) to append to the header. |

```javascript
res.append('Link', '<http://localhost/>');
// Sets 'Link' header to '<http://localhost/>'

res.append('Link', '<http://localhost:8080/>');
// Appends to 'Link' header: '<http://localhost/>, <http://localhost:8080/>'

res.append('Set-Cookie', 'foo=bar; Path=/; HttpOnly');
// Adds a new Set-Cookie header
```

### res.attachment([filename])

Sets the HTTP response `Content-Disposition` header field to “attachment”. If a `filename` is given, it sets the `Content-Type` based on the extension and sets the `filename=` parameter of the `Content-Disposition` field.

```javascript
res.attachment();
// Content-Disposition: attachment

res.attachment('path/to/logo.png');
// Content-Disposition: attachment; filename="logo.png"
// Content-Type: image/png
```

### res.cookie(name, value, [options])

Sets the cookie `name` to `value`. The `value` parameter may be a string or object converted to JSON.

The `options` parameter is an object that can have the following properties:

| Property | Type | Description |
|---|---|---|
| `domain` | `String` | Domain name for the cookie. Defaults to the domain name of the app. |
| `expires` | `Date` | Expiry date of the cookie in GMT. If not specified or set to 0, creates a session cookie. |
| `httpOnly` | `Boolean` | Flags the cookie to be accessible only by the web server. |
| `maxAge` | `Number` | Convenient option for setting the expiry time relative to the current time in milliseconds. |
| `path` | `String` | Path for the cookie. Defaults to “/”. |
| `secure` | `Boolean` | Marks the cookie to be used with HTTPS only. |
| `signed` | `Boolean` | Indicates if the cookie should be signed. Requires `cookie-parser` middleware. |
| `sameSite`| `Boolean` or `String` | Value of the `SameSite` `Set-Cookie` attribute. More info here: [https://tools.ietf.org/html/draft-ietf-httpbis-rfc6265bis-03#section-4.1.2.7](https://tools.ietf.org/html/draft-ietf-httpbis-rfc6265bis-03#section-4.1.2.7) |

```javascript
// Sets a simple cookie
res.cookie('username', 'tobi', { expires: new Date(Date.now() + 900000), httpOnly: true });

// Sets a cookie with maxAge
res.cookie('cart', { items: [1,2,3] }, { maxAge: 900000 });
```

### res.clearCookie(name, [options])

Clears the cookie specified by `name`. For details about the `options` object, see `res.cookie()`.

```javascript
res.clearCookie('username', { path: '/admin' });
```

### res.download(path, [filename], [options], [callback])

Transfers the file at `path` as an “attachment”. Typically, browsers will prompt the user for download. By default, the `Content-Disposition` header “filename=” parameter is `path` (this can be overridden with the `filename` parameter).

| Argument | Type | Description |
|---|---|---|
| `path` | `String` | The file path to download. |
| `filename`| `String` | Optional filename to set for the download. |
| `options` | `Object` | Optional object passed to `res.sendFile`. |
| `callback` | `Function`| Optional callback function, called on transfer completion or error. |

```javascript
res.download('/report-12345.pdf');

res.download('/report-12345.pdf', 'report.pdf');

res.download('/report-12345.pdf', 'report.pdf', function (err) {
  if (err) {
    // Handle error, but keep in mind the response may be partially sent
  } else {
    // Decrement a download credit, etc.
  }
});
```

### res.end()

Ends the response process. This method actually comes from Node core, specifically the `http.ServerResponse` class, of which `res` is an instance.

Use to quickly end the response without any data. If you need to respond with data, use methods like `res.send()` or `res.json()`.

```javascript
res.status(404).end();
```

### res.format(object)

Performs content-negotiation on the `Accept` HTTP header on the request object, if present. It uses `req.accepts()` to select a handler for the request, based on the acceptable types.

| Argument | Type | Description |
|---|---|---|
| `object` | `Object` | An object where keys are MIME types and values are callback functions. |

```javascript
res.format({
  'text/plain': function () {
    res.send('hey');
  },

  'text/html': function () {
    res.send('<p>hey</p>');
  },

  'application/json': function () {
    res.send({ message: 'hey' });
  },

  default: function () {
    // log the request and respond with 406
    res.status(406).send('Not Acceptable');
  }
});
```

### res.get(field)

Returns the HTTP response header specified by `field`. The match is case-insensitive.

```javascript
const contentType = res.get('Content-Type');
// => "text/html; charset=utf-8"
```

### res.json([body])

Sends a JSON response. This method sends a response (with the correct content-type) that is the parameter converted to a JSON string using `JSON.stringify()`.

```javascript
res.json(null);
res.json({ user: 'tobi' });
res.status(500).json({ error: 'message' });
```

### res.jsonp([body])

Sends a JSON response with JSONP support. This method is identical to `res.json()`, except that it opts-in to JSONP callback support.

```javascript
// With a request to /api/user?callback=my_cb
res.jsonp({ user: 'tobi' });
// => /**/ typeof my_cb === 'function' && my_cb({"user":"tobi"});
```

### res.links(links)

Joins the `links` provided as properties of the parameter to populate the response’s `Link` HTTP header field.

```javascript
res.links({
  next: 'http://api.example.com/users?page=2',
  last: 'http://api.example.com/users?page=5'
});

// Header becomes:
// Link: <http://api.example.com/users?page=2>; rel="next", <http://api.example.com/users?page=5>; rel="last"
```

### res.location(path)

Sets the response `Location` HTTP header to the specified `path` parameter.

```javascript
res.location('/foo/bar');
res.location('http://example.com');
```

### res.redirect([status], path)

Redirects to the URL derived from the specified `path`, with an HTTP status code of `status`.

| Argument | Type | Description |
|---|---|---|
| `status` | `Number` | The HTTP status code. Defaults to `302` "Found". |
| `path` | `String` | The URL path to redirect to. |

```javascript
res.redirect('/foo/bar');
res.redirect('http://example.com');
res.redirect(301, 'http://example.com');
```

### res.render(view, [locals], [callback])

Renders a `view` and sends the rendered HTML string to the client. 

| Argument | Type | Description |
|---|---|---|
| `view` | `String` | The path to the view file to render. |
| `locals` | `Object` | An object whose properties define local variables for the view. |
| `callback` | `Function`| A callback function. If provided, the method returns the rendered HTML to the callback. |

```javascript
// send the rendered view to the client
res.render('user', { name: 'Tobi' });

// if a callback is specified, the rendered HTML string is passed to it
res.render('user', { name: 'Tobi' }, function (err, html) {
  if (err) {
    // handle error
  } else {
    res.send(html);
  }
});
```

### res.send([body])

Sends the HTTP response. The `body` parameter can be a `Buffer` object, a `String`, an `object`, a `Boolean`, or an `Array`.

```javascript
res.send(Buffer.from('whoop'));
res.send({ some: 'json' });
res.send('<p>some html</p>');
res.status(404).send('Sorry, we cannot find that!');
```

### res.sendFile(path, [options], [callback])

Transfers the file at the given `path`. Sets the `Content-Type` response HTTP header field based on the filename’s extension.

| Argument | Type | Description |
|---|---|---|
| `path` | `String` | Must be an absolute path to the file. |
| `options`| `Object` | An object containing options. See below. |
| `callback`| `Function`| A callback function, invoked on transfer completion or error. |

Common options include:
- `root`: Root directory for resolving `path`.
- `maxAge`: Sets the `Cache-Control` max-age directive in milliseconds.
- `headers`: An object of HTTP headers to serve with the file.

```javascript
app.get('/file/:name', function (req, res, next) {
  var options = {
    root: path.join(__dirname, 'public'),
    dotfiles: 'deny',
    headers: {
      'x-timestamp': Date.now(),
      'x-sent': true
    }
  }

  var fileName = req.params.name
  res.sendFile(fileName, options, function (err) {
    if (err) {
      next(err)
    } else {
      console.log('Sent:', fileName)
    }
  })
})
```

### res.sendStatus(statusCode)

Sets the response HTTP status code to `statusCode` and sends the registered status message as the text response body.

```javascript
res.sendStatus(200); // equivalent to res.status(200).send('OK')
res.sendStatus(403); // equivalent to res.status(403).send('Forbidden')
res.sendStatus(404); // equivalent to res.status(404).send('Not Found')
```

### res.set(field, [value])

Sets the response’s HTTP header `field` to `value`. To set multiple fields at once, pass an object as the parameter.

This method is also aliased as `res.header(field, [value])`.

```javascript
res.set('Content-Type', 'text/plain');

res.set({
  'Content-Type': 'text/plain',
  'Content-Length': '123',
  'ETag': '12345'
});
```

### res.status(code)

Sets the HTTP status for the response. It is a chainable alias of Node’s `response.statusCode`.

```javascript
res.status(404).send('File not found.');
```

### res.type(type)

Sets the `Content-Type` HTTP header to the MIME type as determined by the specified `type`. If `type` contains a `/`, it is set directly. Otherwise, it is treated as a file extension and the MIME type is looked up.

This method is also aliased as `res.contentType(type)`.

```javascript
res.type('.html');              // => 'text/html'
res.type('html');               // => 'text/html'
res.type('json');               // => 'application/json'
res.type('application/json');   // => 'application/json'
res.type('png');                // => 'image/png'
```

### res.vary(field)

Adds the field to the `Vary` response header, if it is not there already. This is used by caches to determine if a cached response can be used instead of requesting a new one from the origin server.

```javascript
res.vary('User-Agent').render('docs');
```

---

With a solid understanding of the `res` object, you are now equipped to send a wide variety of responses to clients. The next step in mastering Express routing is to explore the [Router](./api-reference-router.md), which allows for modular and scalable route handling.
