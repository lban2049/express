# Writing Middleware

Middleware functions are the building blocks of an Express application. They are functions that have access to the request object (`req`), the response object (`res`), and the `next` function in the application's request-response cycle. The `next` function is a function in the Express router which, when invoked, executes the next middleware in the stack.

Middleware can perform the following tasks:

- Execute any code.
- Make changes to the request and the response objects.
- End the request-response cycle.
- Call the next middleware in the stack.

If the current middleware function does not end the request-response cycle, it must call `next()` to pass control to the next middleware function. Otherwise, the request will be left hanging.

## A Simple Example

Here is an example of a simple middleware function called `requestTime`. This function adds a property named `requestTime` to the request object. This is a common pattern for adding information to the request that can be used by subsequent middleware or route handlers.

```javascript An example middleware function icon=logos:javascript
const express = require('express');
const app = express();

const requestTime = function (req, res, next) {
  req.requestTime = Date.now();
  next();
};

app.use(requestTime);

app.get('/', (req, res) => {
  let responseText = 'Hello World!<br>';
  responseText += `<small>Requested at: ${new Date(req.requestTime).toUTCString()}</small>`;
  res.send(responseText);
});

app.listen(3000, () => {
  console.log('App listening on port 3000');
});
```

Every time the app receives a request, it adds a timestamp to the request object. The key is the call to `next()`. This call passes control to the next middleware function in the stack. In this case, the next function is the route handler for the `/` path, which can now access the `req.requestTime` property.

## Using Middleware

The `app.use()` method is used to mount the specified middleware function or functions. The middleware function is executed when the base of the requested path matches the `path` it was mounted on.

### Application-Level Middleware

Bind application-level middleware to an instance of the `app` object by using the `app.use()` function. The example above is a simple case of application-level middleware. If you don't specify a path, the middleware will be executed for every request to the app.

```javascript Loading middleware for all requests icon=logos:javascript
// This middleware function is executed for every request to the app
app.use(function (req, res, next) {
  console.log('Time:', Date.now());
  next();
});
```

The order of middleware loading is crucial. Middleware functions that are loaded first are also executed first. If a middleware is loaded after a route handler that ends the request-response cycle, the request will never reach that middleware.

### Path-Specific Middleware

You can also mount middleware at a specific path. The middleware will be executed for any type of HTTP request to that path and its sub-paths.

```javascript Loading middleware for a specific path icon=logos:javascript
// This middleware function is executed for any requests starting with /user/:id
app.use('/user/:id', function (req, res, next) {
  console.log('Request Type:', req.method);
  next();
});
```

### Error-handling middleware

Error-handling middleware always takes four arguments: `(err, req, res, next)`. You must provide four arguments to identify it as an error-handling middleware function. Even if you don’t need to use the `next` object, you must specify it to maintain the signature. Otherwise, the function will be interpreted as regular middleware and will not handle errors.

For more details, see the [Error Handling](./guides-error-handling.md) guide.

```javascript An error-handling middleware icon=logos:javascript
app.use(function (err, req, res, next) {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```

## Summary

Writing middleware is a core skill for building robust and scalable Express applications. By understanding how to create and use middleware functions, you can add logging, authentication, data processing, and error handling to your application in a modular and reusable way.

## Next Steps

Now that you have a grasp of writing middleware, you can explore more advanced topics.

<x-cards>
  <x-card data-title="Routing" data-icon="lucide:milestone" data-href="/guides/routing">
    Learn how to use the Express router to create modular and mountable route handlers, often combined with middleware.
  </x-card>
  <x-card data-title="Error Handling" data-icon="lucide:shield-alert" data-href="/guides/error-handling">
    Dive deeper into creating centralized error-handling middleware to manage exceptions in your application gracefully.
  </x-card>
</x-cards>