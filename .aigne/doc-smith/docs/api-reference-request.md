# Request

The `req` object represents the HTTP request and has properties for the request query string, parameters, body, HTTP headers, and so on. In this documentation, `req` is the conventional name for the request object passed to a middleware function or route handler. By default, Express enhances Node's `http.IncomingMessage` by adding helpful properties and methods.

This object allows you to inspect incoming data from the client, including URL parameters, query strings, POST bodies, and HTTP headers. For details on how Express sends data back to the client, see the [Response](./api-reference-response.md) documentation.

## Properties

This section details the properties available on the request object.

### req.app

This property holds a reference to the instance of the Express application that is using the middleware. It's useful for accessing application-level settings within your route handlers.

```javascript app.js
app.get('/view-settings', (req, res) => {
  const trustProxy = req.app.get('trust proxy');
  res.send(`Trust Proxy setting is: ${trustProxy}`);
});
```

### req.baseUrl

The URL path on which a router instance was mounted. The `req.baseUrl` is similar to `app.mountpath`, except `app.mountpath` returns the matched path pattern.

### req.body

Contains key-value pairs of data submitted in the request body. By default, it is `undefined`, and is populated when you use body-parsing middleware such as `express.json()` or `express.urlencoded()`.

### req.cookies

When using cookie-parser middleware, this property is an object that contains cookies sent by the request. If the request contains no cookies, it defaults to `{}`.

### req.fresh

Indicates if the request is "fresh." It is the opposite of `req.stale`. It is `true` if the client's cache is still valid. This is determined by comparing the request's `If-None-Match` / `If-Modified-Since` headers with the response's `ETag` / `Last-Modified` headers.

```javascript icon=logos:javascript
// Returns true if the client has the latest version
if (req.fresh) {
  res.sendStatus(304); // Not Modified
} else {
  // Send the resource
  res.send(resource);
}
```

### req.host

Contains the host derived from the `Host` HTTP header. When the `trust proxy` setting is enabled, this property will instead use the value from the `X-Forwarded-Host` header, if present.

```javascript icon=logos:javascript
// Host: "example.com:3000"
console.log(req.host); // "example.com:3000"
```

### req.hostname

Contains the hostname derived from the `Host` HTTP header. This is `req.host` without the port number. When the `trust proxy` setting is enabled, this property will instead use the value from the `X-Forwarded-Host` header, if present.

```javascript icon=logos:javascript
// Host: "example.com:3000"
console.log(req.hostname); // "example.com"
```

### req.ip

Contains the remote IP address of the request. When the `trust proxy` setting is enabled, the value of this property is derived from the left-most entry in the `X-Forwarded-For` header.

### req.ips

When the `trust proxy` setting is true, this property contains an array of IP addresses specified in the `X-Forwarded-For` request header. Otherwise, it contains an empty array.

### req.method

The HTTP method of the request, in uppercase. For example: `GET`, `POST`, `PUT`.

### req.originalUrl

This property is much like `req.url`; however, it retains the original request URL, allowing you to rewrite `req.url` freely for internal routing purposes. For example, the “mounting” feature of `app.use()` will rewrite `req.url` to strip the mount point.

### req.params

An object containing properties mapped to the named route “parameters”. For example, if you have the route `/user/:name`, then the `name` property is available as `req.params.name`.

### req.path

Contains the path part of the request URL. This is derived from `url.parse(req.url).pathname`.

```javascript icon=logos:javascript
// Request to http://example.com/users?sort=desc
console.log(req.path); // "/users"
```

### req.protocol

Contains the request protocol string, either `http` or `https`. When the `trust proxy` setting is enabled, it will trust the `X-Forwarded-Proto` header and use its value.

### req.query

This property is an object containing a property for each query string parameter in the route. If there is no query string, it is an empty object, `{}`. This property is populated by the "query parser" application setting.

```javascript icon=logos:javascript
// GET /search?q=tobi+ferret
req.query.q
// => "tobi ferret"
```

### req.route

Contains the currently-matched route, a string.

### req.secure

A Boolean that is `true` if a TLS connection is established (`req.protocol` is `https`), and `false` otherwise.

### req.stale

Indicates if the request is "stale." It is the opposite of `req.fresh`.

### req.subdomains

An array of subdomains in the domain name of the request. The application property `subdomain offset` is used for determining the beginning of the subdomain segments.

```javascript icon=logos:javascript
// Host: "tobi.ferrets.example.com"
// With default 'subdomain offset' of 2
console.log(req.subdomains); // ['ferrets', 'tobi']
```

### req.xhr

A Boolean property that is `true` if the request’s `X-Requested-With` header field is `XMLHttpRequest`, indicating that the request was issued by a client library such as jQuery.

## Methods

This section details the methods available on the request object.

### req.accepts(types)

Checks if the specified content types are acceptable, based on the request’s `Accept` HTTP header field. The method returns the best match, or if none of the specified content types is acceptable, returns `undefined` (in which case, you should respond with `406 "Not Acceptable"`).

<x-field data-name="types" data-type="String|Array" data-required="true" data-desc="A single MIME type string, an extension name like 'html', a comma-delimited list, or an array of types."></x-field>

**Returns**

<x-field data-name="bestMatch" data-type="String|undefined" data-desc="The best matching content type or undefined if no match is found."></x-field>

**Examples**

```javascript Request with Accept header icon=logos:javascript
// Accept: text/html
req.accepts('html');
// => "html"

// Accept: text/*, application/json
req.accepts('json');
// => "json"

req.accepts(['json', 'text']);
// => "json"

req.accepts('image/png');
// => undefined
```

### req.acceptsCharsets(charsets)

Checks if the specified character sets are acceptable, based on the request's `Accept-Charset` HTTP header field.

### req.acceptsEncodings(encodings)

Checks if the specified encodings are acceptable, based on the request's `Accept-Encoding` HTTP header field.

### req.acceptsLanguages(languages)

Checks if the specified languages are acceptable, based on the request's `Accept-Language` HTTP header field.

### req.get(name)

Returns the specified HTTP request header field. The `Referrer` and `Referer` fields are interchangeable. This method is also aliased as `req.header(name)`.

<x-field data-name="name" data-type="String" data-required="true" data-desc="The name of the HTTP header field."></x-field>

**Returns**

<x-field data-name="headerValue" data-type="String|undefined" data-desc="The value of the header field, or undefined if not set."></x-field>

**Example**

```javascript icon=logos:javascript
req.get('Content-Type');
// => "text/plain"

req.get('Referrer');
// => "http://example.com/"
```

### req.is(types)

Returns the matching content type if the incoming request’s `Content-Type` HTTP header field matches the MIME type specified by the `type` parameter. If the request has no body, it returns `null`. Returns `false` otherwise.

<x-field data-name="types" data-type="String|Array" data-required="true" data-desc="A single MIME type string, an extension name, or an array of types."></x-field>

**Returns**

<x-field data-name="match" data-type="String|false|null" data-desc="The matching type, false if no match, or null if no body is present."></x-field>

**Example**

```javascript Request with Content-Type header icon=logos:javascript
// With Content-Type: text/html; charset=utf-8
req.is('html');        // => "html"
req.is('text/html');   // => "text/html"
req.is('text/*');      // => "text/*"

// When Content-Type is application/json
req.is('json');        // => "json"
req.is('html');        // => false
```

### req.range(size, [options])

Parses the `Range` HTTP request header. The `size` argument is the maximum size of the resource.

<x-field data-name="size" data-type="Number" data-required="true" data-desc="The total size of the resource being requested."></x-field>
<x-field data-name="options" data-type="Object" data-required="false" data-desc="Optional configuration object.">
  <x-field data-name="combine" data-type="Boolean" data-default="false" data-desc="Set to true to combine overlapping and adjacent ranges."></x-field>
</x-field>

**Returns**

- `undefined` if the `Range` header is not present.
- `-1` if the range is unsatisfiable.
- `-2` if the header is syntactically invalid.
- An `Array` of ranges, where each element is an object with `start` and `end` properties. The array also has a `type` property, which is usually `"bytes"`.

**Example**

```javascript icon=logos:javascript
// Example Range header: bytes=0-50
const ranges = req.range(1000);

if (ranges && ranges.type === 'bytes') {
  // ranges[0] will be { start: 0, end: 50 }
  // Send back the specified range of the resource.
}
```

---

Now that you understand the request object, proceed to the [Response](./api-reference-response.md) documentation to learn how to construct and send responses to the client.