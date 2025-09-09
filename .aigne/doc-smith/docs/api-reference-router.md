# Router

A router object is an isolated instance of middleware and routes. You can think of it as a “mini-application,” capable only of performing middleware and routing functions. Every Express application has a built-in app router.

A router behaves like middleware itself, so you can use it as an argument to `app.use()` or as the handler of a route in another router.

The top-level `express` object has a `Router()` method that creates a new `router` object.

Once you’ve created a router object, you can add middleware and HTTP method routes (such as `get`, `put`, `post`, and so on) to it just like an application.

## express.Router([options])

Creates a new router object.

```javascript router.js title="Creating a Router" icon=logos:javascript
var express = require('express');
var router = express.Router();
```

The optional `options` parameter specifies the behavior of the router.

| Option            | Description                                                                                                                                                                                            |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `caseSensitive`   | Enable case-sensitivity. Disabled by default, treating "/Foo" and "/foo" as the same. When enabled, paths are treated as case-sensitive.                                                                   |
| `strict`          | Enable strict routing. Disabled by default, meaning the router treats "/foo" and "/foo/" as the same. When enabled, the trailing slash is significant.                                                    |

## router.use([path], [function, ...] function)

Uses the specified middleware function or functions, with an optional mount path that defaults to "/".

This method is similar to `app.use()`. A simple example and use case is to create a middleware function for logging requests to the router.

```javascript icon=logos:javascript
var express = require('express');
var router = express.Router();

// a middleware function with no mount path. This code is executed for every request to the router
router.use(function (req, res, next) {
  console.log('Time:', Date.now());
  next();
});

// middleware sub-stack shows request info for any type of HTTP request to the /user/:id path
router.use('/user/:id', function (req, res, next) {
  console.log('Request URL:', req.originalUrl);
  next();
}, function (req, res, next) {
  console.log('Request Type:', req.method);
  next();
});
```

You can also use `router.use()` to mount other routers, creating a modular structure for your application.

```javascript app.js title="Main Application File" icon=logos:javascript
const express = require('express');
const app = express();

const users = require('./routes/users');
const products = require('./routes/products');

// Mount the users router on the /users path
app.use('/users', users);

// Mount the products router on the /products path
app.use('/products', products);

app.listen(3000);
```

```javascript ./routes/users.js title="User Routes Module" icon=logos:javascript
const express = require('express');
const router = express.Router();

// Define routes for users
router.get('/', (req, res) => {
  res.send('List of users');
});

router.get('/:id', (req, res) => {
  res.send(`Details for user ${req.params.id}`);
});

module.exports = router;
```

## router.param(name, callback)

Adds callback triggers to route parameters, where `name` is the name of the parameter and `callback` is the callback function. This is useful for pre-loading data or performing validations on a parameter.

The callback function is executed once per request-response cycle, even if the parameter appears in multiple routes.

```javascript icon=logos:javascript
router.param('id', function (req, res, next, id) {
  console.log('CALLED ONLY ONCE with id:', id);
  // Here you could fetch the user from a database based on the ID
  // and attach it to the request object.
  req.userId = id;
  next();
});

router.get('/user/:id', function (req, res, next) {
  console.log('although this matches');
  res.send('User ID is ' + req.userId);
});
```

## router.route(path)

Returns an instance of a single route, which can then be used to handle HTTP verbs with optional middleware. Using `router.route()` allows you to create chainable route handlers for a route path.

```javascript icon=logos:javascript
var router = express.Router();

router.route('/users/:id')
  .all(function (req, res, next) {
    // runs for all HTTP verbs first
    // think of it as route-specific middleware!
    console.log('Accessing user:', req.params.id);
    next();
  })
  .get(function (req, res, next) {
    res.json({ user: req.params.id });
  })
  .put(function (req, res, next) {
    // just an example of maybe updating the user
    res.send('User updated');
  })
  .post(function (req, res, next) {
    next(new Error('not implemented'));
  })
  .delete(function (req, res, next) {
    res.send('User deleted');
  });
```

## router.all(path, [callback, ...] callback)

This method is like the standard `router.use()` method, but it matches for all HTTP verbs. It’s useful for mapping global logic for specific path prefixes or for wildcard matches.

```javascript icon=logos:javascript
router.all('/secret', function (req, res, next) {
  console.log('Accessing the secret section ...');
  // You could add authentication middleware here
  next(); // pass control to the next handler
});
```

## router.METHOD(path, [callback, ...] callback)

The `router` object provides methods for all supported HTTP verbs, which are derived from `app.METHOD`. These methods allow you to define handlers for specific routes and HTTP methods.

Supported methods are `get`, `post`, `put`, `head`, `delete`, `options`, `trace`, `copy`, `lock`, `mkcol`, `move`, `purge`, `propfind`, `proppatch`, `unlock`, `report`, `mkactivity`, `checkout`, `merge`, `m-search`, `notify`, `subscribe`, `unsubscribe`, `patch`, and `search`.

```javascript icon=logos:javascript
// will handle any request that ends in /about
router.get('/about', function (req, res) {
  res.send('about');
});

// will handle a POST request to /login
router.post('/login', function (req, res) {
  // handle login logic
  res.send('login successful');
});
```

For a more detailed exploration of routing in Express, please see the [Routing guide](./guides-routing.md).
