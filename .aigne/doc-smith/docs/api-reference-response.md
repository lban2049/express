# Response

The `res` object represents the HTTP response that an Express app sends when it gets an HTTP request. In Express, the `res` object is an enhanced version of Node.js's own `http.ServerResponse` object, with additional methods and properties to make building web applications easier.

This object is always the second parameter passed to any route handler or middleware function, conventionally named `res`. It is used to send back data to the client, set response headers, manage cookies, and control other aspects of the HTTP response.

For details on the incoming HTTP request, see the [Request](./api-reference-request.md) object documentation.

## Methods

This section details the methods available on the Response object.

### res.append(field, [value])

Appends the specified `value` to the HTTP response header `field`. If the header is not yet set, it is created. The `value` can be a string or an array of strings.

**Parameters**

<x-field data-name="field" data-type="string" data-required="true" data-desc="The name of the header field."></x-field>
<x-field data-name="value" data-type="string | string[]" data-required="true" data-desc="The value to append to the header."></x-field>

**Example**

```javascript Appending Link Headers icon=logos:javascript
res.append('Link', ['<http://localhost/>', '<http://localhost:3000/>']);
// Sets the Link header to: <http://localhost/>, <http://localhost:3000/>

res.append('Set-Cookie', 'foo=bar; Path=/; HttpOnly');
// Appends a new Set-Cookie directive
```

### res.attachment([filename])

Sets the `Content-Disposition` header to “attachment”. If a `filename` is provided, it sets the `Content-Type` based on the file extension and sets the `filename=` parameter of the `Content-Disposition` header.

**Parameters**

<x-field data-name="filename" data-type="string" data-required="false" data-desc="An optional filename for the attachment."></x-field>

**Example**

```javascript Setting an Attachment icon=logos:javascript
// Prompts the user to download the file
res.attachment();

// Prompts the user to download the file with a specific name
res.attachment('path/to/logo.png');
```

### res.clearCookie(name, [options])

Clears the cookie specified by `name`. This is achieved by setting the cookie's expiration date to a time in the past.

**Parameters**

<x-field data-name="name" data-type="string" data-required="true" data-desc="The name of the cookie to clear."></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="An options object, similar to res.cookie(), but only path is typically used.">
  <x-field data-name="path" data-type="string" data-default="/" data-desc="The path for the cookie."></x-field>
</x-field>

**Example**

```javascript Clearing a Cookie icon=logos:javascript
res.clearCookie('rememberme');
res.status(200).send('Cookie cleared');
```

### res.cookie(name, value, [options])

Sets a cookie with the given `name` and `value`. The `value` parameter can be a string or an object, which will be serialized to JSON.

**Parameters**

<x-field data-name="name" data-type="string" data-required="true" data-desc="The name of the cookie."></x-field>
<x-field data-name="value" data-type="string | object" data-required="true" data-desc="The value of the cookie."></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="An object of cookie options.">
  <x-field data-name="maxAge" data-type="number" data-desc="Max-age in milliseconds for the cookie. It will be converted to `expires`."></x-field>
  <x-field data-name="signed" data-type="boolean" data-desc="If true, the cookie will be signed using the secret from `cookieParser` middleware."></x-field>
  <x-field data-name="path" data-type="string" data-default="/" data-desc="The path for the cookie."></x-field>
  <x-field data-name="expires" data-type="Date" data-desc="Absolute expiration date for the cookie."></x-field>
  <x-field data-name="httpOnly" data-type="boolean" data-desc="If true, the cookie is not accessible via client-side JavaScript."></x-field>
  <x-field data-name="secure" data-type="boolean" data-desc="If true, the cookie is only sent over HTTPS."></x-field>
</x-field>

**Example**

```javascript Setting a Cookie icon=logos:javascript
// Set a cookie that expires in 15 minutes
res.cookie('rememberme', '1', { maxAge: 900000, httpOnly: true });

// Set a signed cookie
res.cookie('user', 'tj', { signed: true });
```

### res.download(path, [filename], [options], [callback])

Transfers the file at `path` as an “attachment”, which will prompt the client to download the file. This method uses `res.sendFile()` internally.

**Parameters**

<x-field data-name="path" data-type="string" data-required="true" data-desc="The full path to the file."></x-field>
<x-field data-name="filename" data-type="string" data-required="false" data-desc="An optional filename for the download. If not provided, it's inferred from the path."></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="An options object passed to `res.sendFile()`."></x-field>
<x-field data-name="callback" data-type="function" data-required="false" data-desc="An optional callback function `fn(err)` invoked on transfer completion or error."></x-field>

**Example**

```javascript Downloading a File icon=logos:javascript
res.download('/report-12345.pdf');

res.download('/report-12345.pdf', 'user-report.pdf', (err) => {
  if (err) {
    // Handle error, but check res.headersSent
  } else {
    // Decrement a download credit, etc.
  }
});
```

### res.format(object)

Performs content negotiation on the `Accept` HTTP header of the request. It uses `req.accepts()` to select a handler for the request, based on the acceptable types.

**Parameters**

<x-field data-name="object" data-type="object" data-required="true" data-desc="An object where keys are MIME types (or their shorthand) and values are handler functions."></x-field>

**Example**

```javascript Content Negotiation icon=logos:javascript
res.format({
  'text/plain': function(){
    res.send('hey');
  },

  'text/html': function(){
    res.send('<p>hey</p>');
  },

  'application/json': function(){
    res.send({ message: 'hey' });
  },

  default: function() {
    // log the request and respond with 406
    res.status(406).send('Not Acceptable');
  }
});
```

### res.get(field)

Returns the value of the HTTP response header specified by `field`.

**Parameters**

<x-field data-name="field" data-type="string" data-required="true" data-desc="The name of the header field."></x-field>

**Example**

```javascript Getting a Header icon=logos:javascript
res.set('Content-Type', 'text/html');
const contentType = res.get('Content-Type'); // 'text/html'
```

### res.json([body])

Sends a JSON response. This method sends a response (with the correct content-type) that is the parameter converted to a JSON string using `JSON.stringify()`.

**Parameters**

<x-field data-name="body" data-type="any" data-required="false" data-desc="The object to be serialized into JSON."></x-field>

**Example**

```javascript Sending JSON icon=logos:javascript
res.json(null);
res.json({ user: 'tj' });
res.status(500).json({ error: 'message' });
```

### res.jsonp([body])

Sends a JSON response with JSONP support. This method is identical to `res.json()`, except that it opts-in to JSONP callback support.

**Example**

```javascript Sending JSONP icon=logos:javascript
// With a request to ?callback=foo
res.jsonp({ user: 'tj' });
// Response body will be: /**/ typeof foo === 'function' && foo({"user":"tj"});
```

### res.links(links)

Joins the `links` provided as properties of the parameter to populate the response’s `Link` HTTP header field.

**Parameters**

<x-field data-name="links" data-type="object" data-required="true" data-desc="An object where keys are `rel` values and values are the URLs."></x-field>

**Example**

```javascript Setting Link Headers icon=logos:javascript
res.links({
  next: 'http://api.example.com/users?page=2',
  last: 'http://api.example.com/users?page=5'
});
```

### res.location(path)

Sets the response `Location` HTTP header to the specified `path` parameter.

**Parameters**

<x-field data-name="path" data-type="string" data-required="true" data-desc="The URL path for the Location header."></x-field>

**Example**

```javascript Setting Location Header icon=logos:javascript
res.location('/foo/bar');
res.location('http://example.com');
```

### res.redirect([status,] path)

Redirects to the URL derived from the specified `path`, with an HTTP status code `status`.

**Parameters**

<x-field data-name="status" data-type="number" data-default="302" data-required="false" data-desc="The HTTP status code for the redirect."></x-field>
<x-field data-name="path" data-type="string" data-required="true" data-desc="The URL to redirect to."></x-field>

**Example**

```javascript Redirecting a Request icon=logos:javascript
// Default 302 redirect
res.redirect('/foo/bar');

// Permanent 301 redirect
res.redirect(301, 'http://example.com');

// Relative redirect
res.redirect('../login');
```

### res.render(view, [locals], [callback])

Renders a `view` and sends the rendered HTML string to the client. It uses the template engine configured for the application.

**Parameters**

<x-field data-name="view" data-type="string" data-required="true" data-desc="The name of the view file to render."></x-field>
<x-field data-name="locals" data-type="object" data-required="false" data-desc="An object whose properties define local variables for the view."></x-field>
<x-field data-name="callback" data-type="function" data-required="false" data-desc="A callback function `fn(err, html)`. If provided, the rendered HTML is passed to the callback instead of being sent to the client."></x-field>

**Example**

```javascript Rendering a View icon=logos:javascript
// send the rendered view to the client
res.render('index');

// pass a local variable to the view
res.render('user', { name: 'Tobi' }, (err, html) => {
  if (err) {
    // handle error
  } else {
    res.send(html);
  }
});
```

### res.send([body])

Sends the HTTP response. The `body` parameter can be a `Buffer` object, a `String`, an object, a `Boolean`, or an `Array`.

**Parameters**

<x-field data-name="body" data-type="any" data-required="false" data-desc="The body of the response."></x-field>

**Example**

```javascript Sending Various Responses icon=logos:javascript
res.send(Buffer.from('whoop'));
res.send({ some: 'json' });
res.send('<p>some html</p>');
res.status(404).send('Sorry, we cannot find that!');
```

### res.sendFile(path, [options], [callback])

Transfers the file at the given `path`. Sets the `Content-Type` response HTTP header field based on the filename’s extension.

**Parameters**

<x-field data-name="path" data-type="string" data-required="true" data-desc="The path to the file. Must be absolute unless the `root` option is set."></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="An object of options.">
  <x-field data-name="root" data-type="string" data-desc="Root directory for relative filenames."></x-field>
  <x-field data-name="headers" data-type="object" data-desc="Object of headers to serve with the file."></x-field>
  <x-field data-name="dotfiles" data-type="string" data-default="deny" data-desc="Option for serving dotfiles ('allow', 'deny', 'ignore')."></x-field>
</x-field>
<x-field data-name="callback" data-type="function" data-required="false" data-desc="A callback function `fn(err)`."></x-field>

**Example**

```javascript Sending a File icon=logos:javascript
res.sendFile(fileName, { root: path.join(__dirname, 'public') }, (err) => {
  if (err) {
    next(err);
  } else {
    console.log('Sent:', fileName);
  }
});
```

### res.sendStatus(statusCode)

Sets the response HTTP status code to `statusCode` and sends the registered status message as the response body.

**Parameters**

<x-field data-name="statusCode" data-type="number" data-required="true" data-desc="An HTTP status code."></x-field>

**Example**

```javascript Sending a Status Code icon=logos:javascript
res.sendStatus(200); // equivalent to res.status(200).send('OK')
res.sendStatus(403); // equivalent to res.status(403).send('Forbidden')
res.sendStatus(404); // equivalent to res.status(404).send('Not Found')
```

### res.set(field, [value])

Sets the response’s HTTP header `field` to `value`. You can also pass an object to set multiple fields at once.

**Parameters**

<x-field data-name="field" data-type="string | object" data-required="true" data-desc="The header field name or an object of field-value pairs."></x-field>
<x-field data-name="value" data-type="string | string[]" data-required="false" data-desc="The value for the header field."></x-field>

**Example**

```javascript Setting Response Headers icon=logos:javascript
res.set('Content-Type', 'text/plain');

res.set({
  'Accept': 'application/json',
  'X-API-Key': 'tobi'
});
```

### res.status(code)

Sets the HTTP status for the response. It is a chainable alias of Node’s `response.statusCode`.

**Parameters**

<x-field data-name="code" data-type="number" data-required="true" data-desc="A 3-digit HTTP status code."></x-field>

**Example**

```javascript Setting the Status Code icon=logos:javascript
res.status(404).sendFile('/absolute/path/to/404.html');
```

### res.type(type)

Sets the `Content-Type` HTTP header to the MIME type as determined by the `type` string. If `type` contains a `/`, it is set directly. Otherwise, it is treated as a file extension.

**Parameters**

<x-field data-name="type" data-type="string" data-required="true" data-desc="A file extension or a full MIME type string."></x-field>

**Example**

```javascript Setting the Content-Type icon=logos:javascript
res.type('.html');              // => 'text/html'
res.type('html');               // => 'text/html'
res.type('json');               // => 'application/json'
res.type('application/json');   // => 'application/json'
res.type('png');                // => 'image/png'
```

### res.vary(field)

Adds the `field` to the `Vary` response header. This is used to inform caches that the response is dependent on the value of this request header.

**Parameters**

<x-field data-name="field" data-type="string | string[]" data-required="true" data-desc="A header field name or an array of names."></x-field>

**Example**

```javascript Setting the Vary Header icon=logos:javascript
// The response varies based on the Accept-Encoding header
res.vary('Accept-Encoding');
```