# Error Handling

Error handling in Express is a crucial aspect of building robust web applications. It's managed through a special type of middleware, often referred to as error-handling middleware. This guide will walk you through the best practices for creating and implementing a centralized system to manage errors effectively.

For a general overview of middleware, you might want to first read the [Writing Middleware](./guides-middleware.md) guide.

## The Default Error Handler

Express comes with a built-in default error handler. This handler is triggered whenever an error occurs in your application and is not caught by a custom error handler. 

When an error occurs, Express's default behavior is:

1.  The response status code is set from the `err.status` property. If this value is outside the 4xx or 5xx range, it will be set to 500.
2.  The response body will be the status code's message (e.g., "Internal Server Error" for 500) in a plain text format.
3.  In a development environment (`process.env.NODE_ENV` is not 'production'), the error stack trace will be sent in the response body for debugging purposes.
4.  The error and its stack trace are logged to the console via `console.error()`, as seen in the internal `logerror` function. This behavior is disabled in a 'test' environment.

While this default handler is useful for development, it's generally recommended to implement your own custom error-handling logic for production applications to provide a better user experience and more controlled responses.

## Writing Custom Error Handlers

The defining feature of an error-handling middleware is its signature, which includes four arguments instead of the usual three: `(err, req, res, next)`.

```javascript Error-Handling Middleware Signature icon=logos:javascript
app.use(function (err, req, res, next) {
  // Error handling logic goes here
});
```

It is essential that you define error-handling middleware last, after all other `app.use()` calls and route definitions. This ensures that it acts as a catch-all for any errors that occur in the preceding middleware stack.

Here is a basic example of a custom error handler that logs the error and sends a generic 500 response to the client:

```javascript Basic Custom Error Handler icon=logos:javascript
app.use(function (err, req, res, next) {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```

### Error Handling Flow

When an error occurs within a middleware or route handler, it short-circuits the normal request-response cycle. Express skips all subsequent non-error-handling middleware and routes, and jumps directly to the first error-handling middleware that has been defined.

```d2 Error Propagation Flow
direction: down

Client

Middleware-Chain: {
  label: "Middleware & Route Chain"
  shape: rectangle
  style.stroke-dash: 2

  Middleware-1: "app.use(...)"
  Middleware-2: "app.use(...)"
  Route-Handler: "app.get(...)"
}

Error-Handler: {
  label: "Error-Handling Middleware\n(err, req, res, next)"
  shape: rectangle
  style.fill: "#f8d7da"
}

Response

Client -> Middleware-Chain.Middleware-1: "1. Request"
Middleware-Chain.Middleware-1 -> Middleware-Chain.Middleware-2: "2. next()"
Middleware-Chain.Middleware-2 -> Middleware-Chain.Route-Handler: "3. next()"

subgraph: {
  direction: right
  Middleware-Chain.Route-Handler -> Error-Handler: "4. next(error)"
}

Error-Handler -> Response: "5. Sends Error Response"

```

## Triggering Error Handlers

To trigger the error-handling middleware, you simply call the `next()` function with an `Error` object as its first argument.

```javascript
next(new Error('Something went wrong.'));
```

### Handling Synchronous Errors

For errors that occur in synchronous code within your route handlers or middleware, Express will automatically catch them and forward them to your error handler. 

```javascript Synchronous Error Example icon=logos:javascript
app.get('/sync-error', (req, res) => {
  throw new Error('This is a synchronous error!');
  // Express catches this and sends it to the error handler.
});
```

### Handling Asynchronous Errors

For errors originating from asynchronous functions (like database queries or file system operations), you must capture the error and pass it to `next()` yourself. If you don't, the request may hang indefinitely.

```javascript Asynchronous Error Example icon=logos:javascript
const fs = require('fs');

app.get('/async-error', (req, res, next) => {
  fs.readFile('/file-does-not-exist', (err, data) => {
    if (err) {
      // Pass the error to the next middleware in the chain.
      return next(err); 
    }
    res.send(data);
  });
});
```

Many built-in Express methods, like `res.render` and `res.sendFile`, also rely on this mechanism. If an error occurs during their execution, they will invoke `next(err)` to pass the error to your application's error handler.

## Handling 404 Not Found

A 404 response is not the result of an error. It simply means that no middleware or route handler was able to process the request. To handle 404s, you can add a middleware function at the very end of your middleware stack (but before any error handlers). This function will be executed if no other route matches.

```javascript 404 Handler icon=logos:javascript
// ... all your other routes and middleware

app.use(function (req, res, next) {
  res.status(404).send("Sorry, that page doesn't exist!");
});

// ... your error-handling middleware (defined after the 404 handler)
app.use(function (err, req, res, next) {
  // ...
});
```

By structuring your application this way, you create a robust, centralized, and predictable system for managing both successful responses and error conditions.

---

With a solid understanding of error handling, you are better equipped to build production-ready applications. To learn more about creating modular route handlers, proceed to the [API Reference for the Router](./api-reference-router.md).