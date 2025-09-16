# Application

The `app` object represents the Express application. You create it by calling the top-level `express()` function. It has methods for routing HTTP requests, configuring middleware, rendering HTML views, and registering a template engine.

```javascript app.js icon=logos:express
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(3000, () => {
  console.log('Example app listening on port 3000');
});
```

The `app` object is an instance of `EventEmitter`, so you can use event listener methods like `app.on()` to subscribe to events.

## Properties

### app.locals

The `app.locals` object holds properties that are local variables within the application. Once set, these properties are available in all templates rendered within the application, and they are also merged into `res.locals` for each request.

```javascript Using app.locals icon=logos:express
// You can set properties on app.locals
app.locals.title = 'My Awesome App';
app.locals.email = 'contact@example.com';

// In a route handler, these are available on res.locals
app.get('/admin', (req, res) => {
  console.log(res.locals.title); // Logs 'My Awesome App'
});
```

### app.mountpath

This property contains the path pattern(s) where a sub-app has been mounted. It is similar to the `baseUrl` property of the `req` object, except `req.baseUrl` returns the matched URL path, while `app.mountpath` returns the matched path pattern.

```javascript Sub-app mountpath icon=logos:express
const express = require('express');

const app = express(); // the main app
const admin = express(); // the sub-app

admin.get('/', (req, res) => {
  console.log(admin.mountpath); // /admin
  res.send('Admin Homepage');
});

app.use('/admin', admin);
app.listen(3000);
```

### app.request

This property is a reference to the prototype of the request object (`req`). You can use it to add custom properties or methods that will be available on all request objects handled by the application.

```javascript Extending app.request icon=logos:express
// Add a custom property to the request prototype
app.request.ip = function() {
  return this.get('X-Forwarded-For') || this.socket.remoteAddress;
};

app.get('/', (req, res) => {
  res.send(`Your IP is ${req.ip()}`);
});
```

### app.response

This property is a reference to the prototype of the response object (`res`). You can use it to add custom properties or methods that will be available on all response objects within the application.

```javascript Extending app.response icon=logos:express
// Add a custom method to the response prototype
app.response.sendJsonError = function(message, statusCode = 400) {
  this.status(statusCode).json({ error: message });
};

app.get('/user', (req, res) => {
  // Assuming user not found
  res.sendJsonError('User not found', 404);
});
```

## Events

### mount

The `mount` event is fired on a sub-app when it is mounted on a parent app. The parent app is passed as an argument to the callback function. This is useful for inheriting settings from the parent.

```javascript mount event listener icon=logos:express
const admin = express();

admin.on('mount', function (parent) {
  console.log('Admin App Mounted');
  // parent is the main app
  console.log(parent.get('title')); // Inherit a setting
});

admin.get('/', (req, res) => {
  res.send('Admin Homepage');
});

app.use('/admin', admin);
```

## Methods

### app.all(path, callback [, callback ...])

This method is like the standard `app.METHOD()` methods, but it matches all HTTP verbs (GET, POST, PUT, DELETE, etc.). It is useful for applying middleware to a specific route for all request methods.

<x-field data-name="path" data-type="string" data-required="true" data-desc="The route path."></x-field>
<x-field data-name="callback" data-type="function" data-required="true" data-desc="Callback functions to handle the request."></x-field>

```javascript app.all() example icon=logos:express
app.all('/secret', (req, res, next) => {
  console.log('Accessing the secret section ...');
  next(); // pass control to the next handler
});
```

### app.delete(path, callback [, callback ...])

Routes HTTP DELETE requests to the specified path with the specified callback functions. For more details, see the documentation on [routing](./guides-routing.md).

### app.disable(name)

A shortcut for `app.set(name, false)`.

```javascript
app.disable('trust proxy');
console.log(app.get('trust proxy')); // false
```

### app.disabled(name)

Returns `true` if the setting `name` is disabled (`false` or `undefined`).

```javascript
app.disabled('trust proxy'); // true by default

app.enable('trust proxy');
app.disabled('trust proxy'); // false
```

### app.enable(name)

A shortcut for `app.set(name, true)`.

```javascript
app.enable('trust proxy');
console.log(app.get('trust proxy')); // true
```

### app.enabled(name)

Returns `true` if the setting `name` is enabled (truthy).

```javascript
app.enabled('trust proxy'); // false by default

app.enable('trust proxy');
app.enabled('trust proxy'); // true
```

### app.engine(ext, callback)

Registers the given template engine `callback` as `ext`. By default, Express will `require()` the engine based on the file extension. This method is useful for engines that do not provide a `.__express` export or for mapping a different extension to an engine.

<x-field data-name="ext" data-type="string" data-required="true" data-desc="The file extension to map (e.g., '.html')."></x-field>
<x-field data-name="callback" data-type="function" data-required="true" data-desc="The template engine's render function."></x-field>

```javascript Mapping .html to EJS icon=logos:express
const ejs = require('ejs');

// Register EJS to handle .html files
app.engine('html', ejs.renderFile);
app.set('view engine', 'html');
```
For more information, see the guide on [Using Template Engines](./guides-template-engines.md).

### app.get(name)

Returns the value of the application setting `name`.

```javascript
// Default setting
app.get('env'); // 'development'

// Custom setting
app.set('title', 'My Site');
app.get('title'); // 'My Site'
```

### app.get(path, callback [, callback ...])

Routes HTTP GET requests to the specified path with the specified callback functions.

### app.listen(port, [hostname], [backlog], [callback])

Starts a UNIX socket and listens for connections on the given path. This method is identical to Node's `http.Server.listen()`.

<x-field data-name="port" data-type="number" data-required="true" data-desc="The port number to listen on."></x-field>
<x-field data-name="hostname" data-type="string" data-required="false" data-desc="A domain name or IP address for the server."></x-field>
<x-field data-name="backlog" data-type="number" data-required="false" data-desc="The maximum length of the queue of pending connections."></x-field>
<x-field data-name="callback" data-type="function" data-required="false" data-desc="A function to be called once the server is listening."></x-field>

```javascript Starting the server icon=logos:express
const port = 3000;

app.listen(port, () => {
  console.log(`Express app listening at http://localhost:${port}`);
});
```

### app.METHOD(path, callback [, callback ...])

Routes an HTTP request, where METHOD is one of the HTTP methods, such as GET, POST, PUT, DELETE, etc., in lowercase. For a complete list, see the routing documentation.

```javascript
app.post('/profile', (req, res) => {
  // ...
});

app.put('/user/:id', (req, res) => {
  // ...
});
```

### app.param([name], callback)

Adds callback triggers for route parameters. The `name` can be a string or an array of strings.

<x-field data-name="name" data-type="string | string[]" data-required="true" data-desc="The name of the parameter or an array of names."></x-field>
<x-field data-name="callback" data-type="function" data-required="true" data-desc="The callback function."></x-field>

```javascript Parameter middleware icon=logos:express
// Middleware for the 'user' parameter
app.param('user', (req, res, next, id) => {
  // Find the user by ID and attach to the request
  User.find(id, (err, user) => {
    if (err) {
      return next(err);
    } else if (user) {
      req.user = user;
      next();
    } else {
      next(new Error('failed to load user'));
    }
  });
});

// Route that uses the 'user' parameter
app.get('/user/:user', (req, res) => {
  res.send(req.user);
});
```

### app.post(path, callback [, callback ...])

Routes HTTP POST requests to the specified path with the specified callback functions.

### app.put(path, callback [, callback ...])

Routes HTTP PUT requests to the specified path with the specified callback functions.

### app.render(view, [options], callback)

Renders a `view` and sends the rendered HTML string to the `callback` function. The `options` object contains local variables for the view.

<x-field data-name="view" data-type="string" data-required="true" data-desc="The path to the view file."></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="An object with local variables for the view."></x-field>
<x-field data-name="callback" data-type="function" data-required="true" data-desc="A callback function `(err, html)`."></x-field>

```javascript Rendering a view icon=logos:express
app.render('email', { name: 'Tobi' }, (err, html) => {
  if (err) {
    console.error(err);
    return;
  }
  // Send the rendered HTML in an email
  sendEmail(html);
});
```

### app.route(path)

Returns an instance of a single route, which you can then use to handle HTTP verbs with optional middleware. Using `app.route()` helps avoid duplicate route names and typos.

```javascript Chaining route handlers icon=logos:express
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

### app.set(name, value)

Assigns the setting `name` to `value`. You can store any value that you want, but certain names are used to configure the behavior of the server. These special names are listed in the **Application Settings** table.

| Setting | Description |
| :--- | :--- |
| `case sensitive routing` | Enable case-sensitivity for routing. Disabled by default. |
| `env` | Environment mode, defaults to `development`. |
| `etag` | Configure the ETag header generation. |
| `jsonp callback name` | Change the default JSONP callback name. |
| `query parser` | Configure the query string parser. Can be `simple` or `extended`. |
| `strict routing` | Enable strict routing. If disabled, `/foo` and `/foo/` are treated the same. |
| `subdomain offset` | The number of dot-separated parts of the host to ignore when accessing `req.subdomains`. |
| `trust proxy` | Configure trust for reverse proxy headers. See docs for all options. |
| `view cache` | Enables view template compilation caching. Enabled in production by default. |
| `view engine` | The default template engine extension to use. |
| `views` | The directory where the template files are located. |

### app.use([path], callback [, callback ...])

Mounts the specified middleware function or functions at the specified path. If `path` is not specified, it defaults to `/`. A route will match any path that follows its path, for example, `app.use('/admin', ...)` will match `/admin`, `/admin/login`, `/admin/users`, and so on.

```javascript Logger middleware icon=logos:express
// Simple logger middleware for all requests
app.use((req, res, next) => {
  console.log('Time:', Date.now());
  next();
});

// Middleware mounted on the /user/:id path
app.use('/user/:id', (req, res, next) => {
  console.log('Request Type:', req.method);
  next();
});

// Mounting a sub-app (router)
const adminRouter = express.Router();
// ... configure adminRouter ...
app.use('/admin', adminRouter);
```
