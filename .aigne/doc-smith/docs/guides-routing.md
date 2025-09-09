# Routing

Routing refers to how an application's endpoints (URIs) respond to client requests. It is the mechanism by which Express determines how to handle a request to a specific URL and HTTP method. This guide provides a deep dive into routing, covering everything from basic route definitions to advanced techniques using the modular `Router`.

For a detailed look at the `Router` object, see the [Router API reference](./api-reference-router.md).

## Basic Routing

A route definition takes the following structure:

```javascript
app.METHOD(PATH, HANDLER)
```

Where:
- `app` is an instance of `express`.
- `METHOD` is an HTTP request method, in lowercase (e.g., `get`, `post`, `put`).
- `PATH` is a path on the server (a URI).
- `HANDLER` is the function executed when the route is matched. It's often called a callback function and receives `request` and `response` objects as arguments.

Here are two simple examples:

Respond with `Hello World!` on the homepage:
```javascript app.js icon=logos:javascript
const express = require('express');
const app = express();
const port = 3000;

// Respond to a GET request to the root route (/)
app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => {
  console.log(`Example app listening at http://localhost:${port}`);
});
```

Respond to a `POST` request to the `/` route:
```javascript app.js icon=logos:javascript
app.post('/', (req, res) => {
  res.send('Got a POST request');
});
```

## Route Methods

Express supports all standard HTTP request methods. You can find a complete list in the `methods` module used by Express. The most common methods are `get`, `post`, `put`, `delete`, `patch`, and `options`.

There is also a special routing method, `app.all()`, which is not derived from any HTTP method. This method is used for loading middleware functions at a path for all request methods.

For example, the following handler will be executed for requests to `/secret` whether using GET, POST, PUT, DELETE, or any other HTTP request method supported.

```javascript app.js icon=logos:javascript
app.all('/secret', (req, res, next) => {
  console.log('Accessing the secret section ...');
  next(); // pass control to the next handler
});
```

## Route Paths

Route paths, in combination with a request method, define the endpoints at which requests can be made. Route paths can be strings, string patterns, or regular expressions.

The characters `?`, `+`, `*`, and `()` are subsets of their regular expression counterparts.

Here are some examples of route paths based on strings:

```javascript Route path examples icon=logos:javascript
// This will match requests to the root route, /
app.get('/', (req, res) => {
  res.send('root');
});

// This will match requests to /about
app.get('/about', (req, res) => {
  res.send('about');
});

// This will match requests to /random.text
app.get('/random.text', (req, res) => {
  res.send('random.text');
});
```

Here are some examples of route paths based on string patterns:

```javascript String pattern examples icon=logos:javascript
// This will match acd and abcd
app.get('/ab?cd', (req, res) => {
  res.send('ab?cd');
});

// This will match abcd, abbcd, abbbcd, and so on
app.get('/ab+cd', (req, res) => {
  res.send('ab+cd');
});

// This will match abcd, abxcd, abRANDOMcd, ab123cd, and so on
app.get('/ab*cd', (req, res) => {
  res.send('ab*cd');
});

// This will match /abe and /abcde
app.get('/ab(cd)?e', (req, res) => {
  res.send('ab(cd)?e');
});
```

Examples of route paths based on regular expressions:

```javascript Regex examples icon=logos:javascript
// This will match anything with an “a” in it
app.get(/a/, (req, res) => {
  res.send('/a/');
});

// This will match butterfly and dragonfly, but not butterflyman, dragonflyman, and so on
app.get(/.*fly$/, (req, res) => {
  res.send('/.*fly$/');
});
```

## Route Parameters

Route parameters are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the `req.params` object, with the name of the route parameter specified in the path as the key.

```
Route path: /users/:userId/books/:bookId
Request URL: http://localhost:3000/users/34/books/8989
req.params: { "userId": "34", "bookId": "8989" }
```

To define routes with route parameters, simply specify the route parameters in the path of the route as shown below.

```javascript Route parameter example icon=logos:javascript
app.get('/users/:userId/books/:bookId', (req, res) => {
  res.send(req.params);
});
```

### `app.param()`

The `app.param()` method allows you to define callback functions that are triggered when a specific parameter is present in a route. This is useful for validating parameters or loading data associated with a parameter before the main route handler is executed.

```javascript app.param() example icon=logos:javascript
// This function will be called when 'userId' is a route parameter
app.param('userId', (req, res, next, id) => {
  // For example, fetch user details from a database
  console.log(`Fetching details for user ${id}`);
  req.user = { id: id, name: 'Example User' }; // Attach user data to the request
  next(); // Pass control to the next handler
});

app.get('/users/:userId', (req, res) => {
  res.send(`Hello, ${req.user.name}!`);
});
```

## Route Handlers

You can provide multiple callback functions that behave like middleware to handle a request. The only exception is that these callbacks may invoke `next('route')` to bypass the remaining route callbacks.

Route handlers can be in the form of a function, an array of functions, or combinations of both, as shown in the following examples.

A single callback function can handle a route.
```javascript
app.get('/example/a', (req, res) => {
  res.send('Hello from A!');
});
```

More than one callback function can handle a route (make sure you specify the `next` object).
```javascript
app.get('/example/b', (req, res, next) => {
  console.log('the response will be sent by the next function ...');
  next();
}, (req, res) => {
  res.send('Hello from B!');
});
```

An array of callback functions can handle a route.
```javascript
const cb0 = function (req, res, next) {
  console.log('CB0');
  next();
}

const cb1 = function (req, res, next) {
  console.log('CB1');
  next();
}

app.get('/example/c', [cb0, cb1], (req, res, next) => {
  console.log('the response will be sent by the next function ...');
  next();
}, (req, res) => {
  res.send('Hello from C!');
});
```

## `app.route()`

You can create chainable route handlers for a route path by using `app.route()`. Because the path is specified at a single location, creating modular routes is helpful, as is reducing redundancy and typos.

Here is an example of chained route handlers that are defined by using `app.route()`.

```javascript app.route() example icon=logos:javascript
app.route('/book')
  .get((req, res) => {
    res.send('Get a random book');
  })
  .post((req, res) => {
    res.send('Add a book');
  })
  .put((req, res) => {
    res.send('Update the book');
  });
```

## `express.Router`

Use the `express.Router` class to create modular, mountable route handlers. A `Router` instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”.

The following example creates a router as a module, loads a middleware function in it, defines some routes, and mounts the router module on a path in the main app.

Create a router file named `birds.js` in the app directory, with the following content:

```javascript birds.js icon=logos:javascript
const express = require('express');
const router = express.Router();

// Middleware that is specific to this router
router.use((req, res, next) => {
  console.log('Time: ', Date.now());
  next();
});

// Define the home page route
router.get('/', (req, res) => {
  res.send('Birds home page');
});

// Define the about route
router.get('/about', (req, res) => {
  res.send('About birds');
});

module.exports = router;
```

Then, load the router module in the main application:

```javascript app.js icon=logos:javascript
const express = require('express');
const app = express();
const birds = require('./birds');

// Mount the router on the /birds path
app.use('/birds', birds);

app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

The app will now be able to handle requests to `/birds` and `/birds/about`, and will call the time-logging middleware for each request to the router.

## Next Steps

Now that you have a solid understanding of routing in Express, you may want to dive deeper into how middleware can augment your request-handling pipeline. 

<x-cards>
  <x-card data-title="Writing Middleware" data-icon="lucide:file-cog" data-href="/guides/writing-middleware">Learn how to create custom middleware to add functionality to your application.</x-card>
  <x-card data-title="Router API Reference" data-icon="lucide:book-open" data-href="/api-reference/router">Explore the complete API for the Express Router for more advanced routing scenarios.</x-card>
</x-cards>