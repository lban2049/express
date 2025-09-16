# Routing

Routing refers to how an application’s endpoints (URIs) respond to client requests. This guide provides an in-depth look at how to define routes, handle route parameters, and use the Express `Router` for creating modular and maintainable route handlers.

For a general overview of middleware, which is a concept closely related to routing, please see the [Writing Middleware](./guides-middleware.md) guide.

## Basic Routing

Routing is defined using methods on the Express `app` object that correspond to HTTP methods. The basic structure is:

`app.METHOD(PATH, HANDLER)`

Where:
- `app` is an instance of Express.
- `METHOD` is an HTTP request method in lowercase (e.g., `get`, `post`, `put`).
- `PATH` is a path on the server.
- `HANDLER` is the function executed when the route is matched.

Here are some simple examples:

```javascript Basic Routing Example icon=logos:javascript
const express = require('express');
const app = express();

// Respond with 'Hello World!' on the homepage
app.get('/', (req, res) => {
  res.send('Hello World!');
});

// Handle a POST request to the root route
app.post('/', (req, res) => {
  res.send('Got a POST request');
});

// Handle a PUT request to the /user route
app.put('/user', (req, res) => {
  res.send('Got a PUT request at /user');
});

// Handle a DELETE request to the /user route
app.delete('/user', (req, res) => {
  res.send('Got a DELETE request at /user');
});
```

## Route Paths

Route paths, in combination with a request method, define the endpoints at which requests can be made. Route paths can be strings, string patterns, or regular expressions.

Here are some examples of route paths based on string patterns:

This route path will match requests to `/users/:userId/books/:bookId`.

```javascript Route with Parameters icon=logos:javascript
app.get('/users/:userId/books/:bookId', (req, res) => {
  // Access parameters via the req.params object
  res.send(req.params);
});
```
If you make a request to `/users/34/books/8989`, `req.params` will be `{"userId":"34","bookId":"8989"}`.

## Route Handlers

You can provide multiple callback functions that behave like middleware to handle a request. The only exception is that these callbacks may invoke `next('route')` to bypass the remaining route callbacks. You can use this mechanism to impose pre-conditions on a route, then pass control to subsequent routes if there’s no reason to proceed with the current route.

```javascript Multiple Route Handlers icon=logos:javascript
app.get('/example/b', (req, res, next) => {
  console.log('the response will be sent by the next function ...');
  next();
}, (req, res) => {
  res.send('Hello from B!');
});
```

## The `app.route()` Method

You can create chainable route handlers for a route path by using `app.route()`. Because the path is specified at a single location, creating modular routes is helpful, as is reducing redundancy and typos.

Here is an example of chained route handlers that are defined by using `app.route()`:

```javascript Chained Routes with app.route() icon=logos:javascript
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

## Modular Routing with `express.Router`

The `express.Router` class can be used to create modular, mountable route handlers. A `Router` instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”.

The following example creates a router as a module, loads a middleware function in it, defines some routes, and mounts the router module on a path in the main app.

Create a router file named `birds.js` in the app directory, with the following content:

```javascript birds.js icon=mdi:bird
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

Then, load the router module in the main app:

```javascript Main Application File icon=logos:javascript
const express = require('express');
const app = express();
const birds = require('./birds');

// Mount the router on the /birds path
app.use('/birds', birds);

app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

The app will now be able to handle requests to `/birds` and `/birds/about`, and it will call the `timeLog` middleware function that is specific to the router.

## `app.param()`

The `app.param(name, callback)` function is used to trigger a callback function when a specific route parameter is present in a route. This allows you to run pre-processing logic, such as validating the parameter or loading user data from a database.

```javascript app.param() Example icon=logos:javascript
app.param('userId', (req, res, next, id) => {
  // In a real app, you would fetch user data from a database
  // and attach it to the request object.
  req.user = {
    id: id,
    name: 'Sample User'
  };
  console.log(`User data loaded for userId: ${id}`);
  next();
});

app.get('/user/:userId', (req, res) => {
  // The user data is now available on req.user
  res.send(`Hello, ${req.user.name}!`);
});
```
When a request is made to `/user/123`, the `app.param` callback will execute first, printing "User data loaded for userId: 123" to the console. Then, the route handler will execute, sending "Hello, Sample User!" as the response.

---

Now that you understand how to define routes, the next step is to learn about the functions that handle the requests. Continue to the [Writing Middleware](./guides-middleware.md) guide to learn more.