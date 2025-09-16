# Migration Guide

This guide provides detailed instructions to help you migrate your Express application between major versions. It focuses on breaking changes, deprecated features, and important updates to ensure a smooth transition.

## Migrating to Express 5

Express 5 is the latest major version and brings significant improvements, including modernizing the codebase, removing deprecated features, and enhancing performance and security. For a comprehensive list of changes, it's highly recommended to read the official [migration guide to v5](https://expressjs.com/en/guide/migrating-5).

### Major Breaking Changes in v5

| Feature | Change Description |
|---|---|
| `res.status()` | Now accepts only integer status codes between 100 and 999. Non-integer inputs will throw a `TypeError`, and out-of-range numbers will throw a `RangeError`. |
| `res.redirect('back')` | The magic string `'back'` is no longer supported for `res.redirect()` and `res.location()`. You must now explicitly use `req.get('Referrer') || '/'`. |
| Default Query Parser | The default "query parser" setting has been changed to `'simple'`. |
| `router` Module | The routing system has been updated with new parameter modifiers (`?`, `*`, `+`) and stricter rules for regular expressions in routes. |
| `req.body` | `req.body` is no longer initialized to `{}` by default if there is no body to parse. |
| `urlencoded` Parser | The `extended` option for the `urlencoded` parser now defaults to `false`. |
| `res.clearCookie` | User-provided `maxAge` and `expires` options are now ignored. `res.clearCookie` will always set a cookie with an expiration date in the past. |

### Removals and Deprecations

Several methods and signatures that were deprecated in version 4 have been removed in version 5.

- **Removed Methods**:
  - `app.del()`: Use `app.delete()` instead.
  - `req.param()`: Use `req.params`, `req.body`, or `req.query` directly.
  - `res.sendfile()`: Use `res.sendFile()` instead.

- **Removed Signatures**:
  - `res.send(status, body)`: Use `res.status(status).send(body)` instead.
  - `res.json(status, obj)`: Use `res.status(status).json(obj)` instead.
  - `res.jsonp(status, obj)`: Use `res.status(status).jsonp(obj)` instead.

### New Features

- **Promise Support**: The router now has basic support for route handlers that return rejected Promises.
- **`res.send()` Improvements**: Added support for `Uint8Array`.
- **`res.sendFile()` Improvements**: Added support for an `ETag` option.

---

## Migrating from Express 3 to Express 4

Express 4 was a significant release that removed all bundled middleware from the core framework. This change made Express faster, more modular, and more flexible. If you are upgrading from 3.x, you will need to manually add the middleware your application requires.

### Core Changes

1.  **Middleware Decoupling**: All built-in middleware (except `express.static`) was removed. You must now install them as separate packages and include them in your application.
2.  **`app.router` Removed**: The `app.router` object was removed. The router is now an implicit middleware that is added where you first define a route.
3.  **`app.configure()` Removed**: This method was removed. You can use simple `if` statements or other control flow to configure your app for different environments.
4.  **`req.params`**: Is now an object instead of an array.
5.  **`res.locals`**: Is no longer a function but a plain JavaScript object.

### Upgrading Your Application

Here is a conceptual example of how to update your app:

**Before (Express 3):**
```javascript Express 3 Example
var express = require('express');
var app = express();

app.configure(function() {
  app.use(express.bodyParser());
  app.use(express.cookieParser('your secret'));
  app.use(app.router);
});

app.get('/', function(req, res) {
  res.send('Hello World');
});
```

**After (Express 4):**

You first need to install the required middleware:
```bash
npm install body-parser cookie-parser
```

Then, update your application code:
```javascript Express 4 Example icon=logos:javascript
var express = require('express');
var bodyParser = require('body-parser');
var cookieParser = require('cookie-parser');

var app = express();

app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false }));
app.use(cookieParser('your secret'));

app.get('/', function(req, res) {
  res.send('Hello World');
});
```

---

## Migrating from Express 2 to Express 3

Express 3 introduced a cleaner, more powerful API with a focus on better view and content negotiation support.

### Major Changes

| Feature | Change Description |
|---|---|
| `app.locals` | Replaced `app.helpers()` and `app.dynamicHelpers()`. `app.locals` is an object for exposing data to all views rendered by the application. |
| `res.locals` | A new object for exposing request-level data to views. |
| View Engine | `app.register()` was replaced by `app.engine()` for registering template engines. |
| `res.set()` | A new method to set response headers, aliased as `res.header()`. |
| `req.ip` | A new property to get the request's IP address, which respects the `trust proxy` setting. |
| `req.protocol` | A new property to determine the request protocol (`http` or `https`). |
| `res.redirect()` | Now supports relative paths. |

For more detailed information on a specific version, please refer to the complete `History.md` file in the project repository.