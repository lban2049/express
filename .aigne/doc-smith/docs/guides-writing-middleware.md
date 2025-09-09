# Writing Middleware

Middleware functions are the building blocks of an Express application. They are functions that have access to the request object (`req`), the response object (`res`), and the `next` function in the application’s request-response cycle. The `next` function is a function in the Express router which, when invoked, executes the next middleware in the stack.

Middleware functions can perform the following tasks:

- Execute any code.
- Make changes to the request and the response objects.
- End the request-response cycle.
- Call the next middleware in the stack.

If the current middleware function does not end the request-response cycle, it must call `next()` to pass control to the next middleware function. Otherwise, the request will be left hanging.

## Application-Level Middleware

Bind application-level middleware to an instance of the `app` object by using the `app.use()` and `app.METHOD()` functions, where `METHOD` is the HTTP method of the request that the middleware function handles (such as GET, PUT, or POST) in lowercase.

### A Simple Example

Here is a simple example of a middleware function called `myLogger`. This function just prints `LOGGED` when a request to the app passes through it. The middleware function is assigned to a variable named `myLogger`.

```javascript myLogger Middleware icon=logos:javascript
const express = require('express');
const app = express();

const myLogger = function (req, res, next) {
  console.log('LOGGED');
  next();
};

app.use(myLogger);

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(3000);
```

Every time the app receives a request, it prints the message `LOGGED` to the terminal. The order of middleware loading is important: middleware functions that are loaded first are also executed first.

### Middleware Execution Order

The order in which you define middleware with `app.use()` is crucial. They are executed sequentially, so the order needs to be correct for your application to work as intended.

For example, the following script shows a middleware sub-stack that prints request info for any type of HTTP request to the `/user/:id` path.

```javascript Request Info Middleware icon=logos:javascript
const express = require('express');
const app = express();

app.use('/user/:id', (req, res, next) => {
  console.log('Request Type:', req.method);
  next();
});

app.get('/user/:id', (req, res, next) => {
  res.send('USER');
});

app.listen(3000);
```

### Configurable Middleware

If you need your middleware to be configurable, you can export a function which accepts an options object or other parameters, which, in turn, returns the middleware implementation.

```javascript Configurable Middleware Factory icon=logos:javascript
function requestTime(options) {
  return function(req, res, next) {
    req.requestTime = Date.now();
    if (options && options.log) {
      const time = new Date(req.requestTime).toISOString();
      console.log(`Request received at: ${time}`);
    }
    next();
  }
}

// Usage
app.use(requestTime({ log: true }));
```

This allows you to create reusable middleware that can be adapted to different use cases within your application or shared across different projects.

## Error-handling middleware

Error-handling middleware always takes four arguments. You must provide four arguments to identify it as an error-handling middleware function. Even if you don’t need to use the `next` object, you must specify it to maintain the signature. Otherwise, the `next` object will be interpreted as regular middleware and will fail to handle errors.

Define error-handling middleware functions in the same way as other middleware functions, except with four arguments instead of three, specifically with the signature `(err, req, res, next)`:

```javascript Error-Handling Middleware icon=logos:javascript
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```

You define error-handling middleware last, after other `app.use()` and routes calls; for example:

```javascript Full Example with Error Handling icon=logos:javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  // Simulate an error
  throw new Error('BROKEN');
});

// Error handler
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something went wrong!');
});

app.listen(3000);
```

With this understanding of middleware, you can now dive deeper into how routing works in Express.

---

Next, learn how to structure your application's routes effectively in our [Routing Guide](./guides-routing.md).
