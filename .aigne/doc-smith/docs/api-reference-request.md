# Request

The `req` object represents the HTTP request and provides properties for accessing the request query string, parameters, body, HTTP headers, and more. In Express applications, this object is conventionally named `req` and is passed as the first argument to middleware and route handlers.

Technically, the `req` object is an extension of Node.js's `http.IncomingMessage` prototype, enhanced with additional properties and methods for convenience in a web framework context.

For details on how Express handles routing and directs requests to the appropriate handlers, see the [Routing guide](./guides-routing.md). To understand how to formulate and send a response, refer to the [Response API Reference](./api-reference-response.md).

## Properties

The `req` object includes a variety of properties that provide information about the incoming request. Below is a summary of the most commonly used properties.

| Property | Description |
|---|---|
| `req.path` | Contains the path part of the request URL. |
| `req.hostname` | Contains the hostname from the "Host" HTTP header. |
| `req.host` | Contains the host (hostname and port) from the "Host" HTTP header. |
| `req.protocol` | The request protocol string, either `http` or `https`. |
| `req.secure` | A boolean that is `true` if `req.protocol` is `https`. |
| `req.ip` | The remote IP address of the request. |
| `req.ips` | An array of IP addresses from the `X-Forwarded-For` header when `trust proxy` is enabled. |
| `req.query` | An object containing the parsed query string, defaulting to `{}`. |
| `req.subdomains` | An array of subdomains in the domain name of the request. |
| `req.fresh` | A boolean indicating if the request is "fresh" (cache is still valid). |
| `req.stale` | A boolean indicating if the request is "stale" (opposite of `req.fresh`). |
| `req.xhr` | A boolean that is `true` if the `X-Requested-With` header is "XMLHttpRequest". |

### Example: Accessing Request Properties

```javascript Request Properties icon=logos:javascript
// Example request: GET https://api.example.co.uk/users/profile?active=true
// Headers: Host: api.example.co.uk, X-Requested-With: XMLHttpRequest

app.get('/users/profile', (req, res) => {
  console.log(req.path);       // "/users/profile"
  console.log(req.hostname);   // "api.example.co.uk"
  console.log(req.protocol);   // "https"
  console.log(req.secure);     // true
  console.log(req.query);      // { active: 'true' }
  console.log(req.subdomains); // ["api"]
  console.log(req.xhr);        // true
});
```
Note: The behavior of properties like `req.ip`, `req.ips`, `req.hostname`, and `req.protocol` can be configured with the application's `trust proxy` setting.

## Methods

The `req` object also provides methods to inspect request headers and content characteristics.

### req.get(name)

Returns the value of the specified HTTP request header field. The `name` is case-insensitive. It is aliased as `req.header(name)`.

The `Referrer` and `Referer` fields are interchangeable.

```javascript req.get() Example icon=logos:javascript
// Get the Content-Type header
const contentType = req.get('Content-Type');
// => "application/json"

// Get the Referer header (handles both spellings)
const referrer = req.get('Referrer');
// => "http://example.com/previous-page"

// Get a non-existent header
const something = req.get('Something');
// => undefined
```

### req.accepts(type)

Checks if the specified content `type`(s) are acceptable, based on the request's `Accept` HTTP header field. It returns the best match, or `false` if none of the types are acceptable.

The `type` value can be a single MIME type string, an extension name, a comma-delimited list, or an array.

```javascript req.accepts() Example icon=logos:javascript
// Accept header: text/html, application/json;q=0.9, image/webp, */*;q=0.8

// Check for a single type
req.accepts('html');
// => "html"

// Check a list of types
req.accepts(['json', 'text']);
// => "json"

// Check for an unacceptable type
req.accepts('image/png');
// => false
```

### req.is(type)

Returns the matching content type if the incoming request's `Content-Type` HTTP header field matches the given MIME `type`. If the request has no body, it returns `null`. Otherwise, it returns `false`.

You can use wildcards (`*`) in the type string.

```javascript req.is() Example icon=logos:javascript
// Request with Content-Type: text/html; charset=utf-8

req.is('html');
// => "html"

req.is('text/html');
// => "text/html"

req.is('text/*');
// => "text/html"

req.is('json');
// => false
```

### Other Acceptance Methods

Express provides several other methods for content negotiation based on `Accept-*` headers:

- `req.acceptsCharsets()`: Checks if the specified charsets are acceptable.
- `req.acceptsEncodings()`: Checks if the specified encodings are acceptable.
- `req.acceptsLanguages()`: Checks if the specified languages are acceptable.

These methods work similarly to `req.accepts()`.

```javascript Acceptance Methods Example icon=logos:javascript
// Accept-Charset: utf-8, iso-8859-1;q=0.5
req.acceptsCharsets('utf-8', 'sjis');
// => "utf-8"

// Accept-Encoding: gzip, deflate
req.acceptsEncodings('gzip', 'br');
// => "gzip"

// Accept-Language: en;q=0.8, es
req.acceptsLanguages('es', 'en');
// => "es"
```

---

This covers the core properties and methods of the Express request object. With this knowledge, you can effectively inspect and handle incoming client requests. To learn how to construct and send responses, please proceed to the [Response object documentation](./api-reference-response.md).