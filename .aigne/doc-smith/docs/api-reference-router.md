# Router

The `express.Router` class is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”. You can use a router to group route handlers for a particular part of your application, keeping your code modular and organized. 

For a more conceptual overview and practical examples of routing, please refer to our [Routing Guide](./guides-routing.md).

## Creating a Router

You create a new router object by calling the `express.Router()` function. 

```javascript Creating a router instance icon=logos:javascript
const express = require('express');
const router = express.Router();
```

The `express.Router()` function can accept an options object to customize its behavior.

<x-field data-name="options" data-type="object" data-required="false" data-desc="An optional object to configure the router's behavior.">
  <x-field data-name="caseSensitive" data-type="boolean" data-default="false" data-desc="Enable case-sensitivity for paths. By default, '/Foo' and '/foo' are treated the same."></x-field>
  <x-field data-name="mergeParams" data-type="boolean" data-default="false" data-desc="Preserve the req.params values from the parent router. If the parent and child have conflicting param names, the child's value takes precedence."></x-field>
  <x-field data-name="strict" data-type="boolean" data-default="false" data-desc="Enable strict routing. If enabled, the router will not treat '/foo' and '/foo/' as the same path."></x-field>
</x-field>

### Example with Options

Here is an example of creating a router that will inherit parameters from its parent router.

```javascript Router with mergeParams icon=logos:javascript
// In posts.js
// This router will have access to the :userId param from the parent
const postsRouter = express.Router({ mergeParams: true });

postsRouter.get('/', (req, res) => {
  // req.params.userId is available here
  res.send(`Posts for user ${req.params.userId}`);
});

// In app.js
// Mount the postsRouter under a path with a parameter
app.use('/users/:userId/posts', postsRouter);
```

## Router Methods

A router object has methods for routing HTTP requests, attaching middleware, and creating sub-routers.

### router.use([path], ...callbacks)

This method mounts the specified middleware function(s) at the specified path. If the path is not specified, it defaults to `/`, meaning the middleware will be executed for every request to the router.

This is the primary way to add middleware or to mount a sub-router.

**Parameters**

<x-field data-name="path" data-type="string" data-required="false" data-default="/" data-desc="The path at which to mount the middleware."></x-field>
<x-field data-name="callbacks" data-type="function | function[]" data-required="true" data-desc="One or more middleware functions, or another router instance."></x-field>

**Examples**

A middleware function without a mount path. This code is executed for every request to the router.

```javascript General Middleware icon=logos:javascript
router.use((req, res, next) => {
  console.log('Time:', Date.now());
  next();
});
```

A middleware function mounted on the `/user/:id` path. This is executed for any HTTP method on this path.

```javascript Path-Specific Middleware icon=logos:javascript
router.use('/user/:id', (req, res, next) => {
  console.log('Request URL:', req.originalUrl);
  next();
}, (req, res, next) => {
  console.log('Request Type:', req.method);
  next();
});
```

Mounting another router as a sub-router.

```javascript Mounting a Sub-Router icon=logos:javascript
const userRouter = express.Router();

userRouter.get('/:id', (req, res) => {
  res.send(`User profile for ${req.params.id}`);
});

// Mount the user router on the /users path
router.use('/users', userRouter);
```

### router.METHOD(path, ...callbacks)

This method routes an HTTP request, where `METHOD` is the lowercase HTTP method of the request (e.g., `get`, `post`, `put`, `delete`, etc.).

**Parameters**

<x-field data-name="path" data-type="string" data-required="true" data-desc="The path for which the middleware function is invoked."></x-field>
<x-field data-name="callbacks" data-type="function | function[]" data-required="true" data-desc="One or more middleware functions to handle the request."></x-field>

**Example**

```javascript Defining a GET route icon=logos:javascript
router.get('/profile', (req, res) => {
  res.send('User profile page.');
});

router.post('/login', (req, res) => {
  // Handle login logic
  res.json({ status: 'success' });
});
```

### router.all(path, ...callbacks)

This method is similar to `router.METHOD()`, but it matches all HTTP methods. It's useful for applying middleware to a specific path for all verb types.

```javascript Using router.all icon=logos:javascript
router.all('/secret', (req, res, next) => {
  console.log('Accessing the secret section ...');
  // Add authentication logic here
  next();
});
```

### router.route(path)

Returns an instance of a single route, which can then be used to handle HTTP verbs with chainable route handlers. This avoids duplicating route names for different HTTP verbs.

**Example**

```javascript Chainable Route Handlers icon=logos:javascript
router.route('/users/:id')
  .get((req, res) => {
    res.send(`Get user with ID: ${req.params.id}`);
  })
  .put((req, res) => {
    res.send(`Update user with ID: ${req.params.id}`);
  })
  .delete((req, res) => {
    res.send(`Delete user with ID: ${req.params.id}`);
  });
```

### router.param(name, callback)

Adds callback triggers to route parameters. When `name` is present in a route path, the `callback` is triggered.

The callback function is called with the request object, response object, the `next` middleware, the value of the parameter, and the name of the parameter.

This is useful for validating parameter formats or loading data associated with a parameter.

**Example**

```javascript Parameter Middleware icon=logos:javascript
// Middleware to handle the 'id' parameter
router.param('id', (req, res, next, id) => {
  console.log('CALLED ONLY ONCE');
  // Here you could fetch user data from a database
  req.user = { id: id, name: 'Sample User' };
  next();
});

// Route that uses the 'id' parameter
router.get('/user/:id', (req, res) => {
  // The req.user object is populated by the .param() middleware
  res.send(`Hello, ${req.user.name}!`);
});
```

---

Now that you understand how to use the `express.Router` to create modular route handlers, you can explore the main [Application API Reference](./api-reference-application.md) to see how to integrate these routers into a full Express app.
