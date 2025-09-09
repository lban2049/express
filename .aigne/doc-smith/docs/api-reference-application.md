# Application

The `app` object conventionally denotes the Express application. Create it by calling the top-level `express()` function exported by the Express module.

```javascript app.js icon=logos:javascript
const express = require('express')
const app = express()

app.get('/', (req, res) => {
  res.send('Hello World!')
})

app.listen(3000)
```

The `app` object has methods for:

*   Routing HTTP requests; see for example, [app.get()](#appgetpath-callback-callback-)
*   Configuring middleware; see [app.use()](#appusepath-callback-callback-)
*   Rendering HTML views; see [app.engine()](#appengineext-callback)
*   Registering a template engine; see [app.set()](#appsetname-value)

It also has settings that affect how the application behaves. For more information, see [Application settings](#application-settings).

For more details on the `request` and `response` objects, please see [Request](./api-reference-request.md) and [Response](./api-reference-response.md).

## Properties

### app.locals

The `app.locals` object is a JavaScript object whose properties are local variables within the application. Once set, the value of `app.locals` properties will persist throughout the life of the application, in contrast with `res.locals` properties that are valid only for the lifetime of the request.

You can access local variables in templates rendered within the application. This is useful for providing helper functions to templates, as well as application-level data.

```javascript
// In your application setup
app.locals.title = 'My Awesome App';
app.locals.strftime = require('strftime');

// In a route, these can be accessed
app.get('/settings', (req, res) => {
  console.log(app.locals.title); // "My Awesome App"
  res.send('Settings page');
});
```

### app.mountpath

The `app.mountpath` property contains one or more path patterns on which a sub-app was mounted.

```javascript
const express = require('express');

const app = express(); // the main app
const admin = express(); // the sub app

admin.get('/', (req, res) => {
  console.log(admin.mountpath); // /admin
  res.send('Admin Homepage');
});

app.use('/admin', admin); // mount the sub app
```

## Events

### Event: 'mount'

The `mount` event is fired on a sub-app when it is mounted on a parent app. The parent app is passed as an argument to the callback function.

```javascript
const admin = express();

admin.on('mount', (parent) => {
  console.log('Admin App Mounted');
  // parent is the main app instance
  console.log(parent.mountpath); // undefined
});

admin.get('/', (req, res) => {
  res.send('Admin Homepage');
});

app.use('/admin', admin);
```

## Methods

<x-cards data-columns="2">
<x-card data-title="app.all()" data-icon="lucide:asterisk">Used to load middleware functions at a path for all HTTP request methods.</x-card>
<x-card data-title="app.delete()" data-icon="lucide:trash-2">Routes an HTTP DELETE request to the specified path with the specified callback functions.</x-card>
<x-card data-title="app.disable()" data-icon="lucide:toggle-left">Sets the Boolean setting name to false.</x-card>
<x-card data-title="app.disabled()" data-icon="lucide:x-circle">Returns true if the Boolean setting name is disabled (false).</x-card>
<x-card data-title="app.enable()" data-icon="lucide:toggle-right">Sets the Boolean setting name to true.</x-card>
<x-card data-title="app.enabled()" data-icon="lucide:check-circle">Returns true if the setting name is enabled (true).</x-card>
<x-card data-title="app.engine()" data-icon="lucide:blinds">Registers the given template engine callback as ext.</x-card>
<x-card data-title="app.get()" data-icon="lucide:arrow-down-circle">Returns the value of a setting name, or routes an HTTP GET request.</x-card>
<x-card data-title="app.listen()" data-icon="lucide:server">Starts a UNIX socket and listens for connections on the given path.</x-card>
<x-card data-title="app.param()" data-icon="lucide:link-2">Adds callback triggers to route parameters.</x-card>
<x-card data-title="app.path()" data-icon="lucide:path">Returns the canonical path of the app.</x-card>
<x-card data-title="app.post()" data-icon="lucide:plus-circle">Routes an HTTP POST request to the specified path.</x-card>
<x-card data-title="app.put()" data-icon="lucide:arrow-up-circle">Routes an HTTP PUT request to the specified path.</x-card>
<x-card data-title="app.render()" data-icon="lucide:layout-template">Renders a view and sends the rendered HTML string to the callback function.</x-card>
<x-card data-title="app.route()" data-icon="lucide:route">Returns an instance of a single route, which can then be used to handle HTTP verbs.</x-card>
<x-card data-title="app.set()" data-icon="lucide:settings-2">Assigns setting name to value.</x-card>
<x-card data-title="app.use()" data-icon="lucide:layers">Mounts the specified middleware function or functions.</x-card>
</x-cards>

### app.all(path, callback [, callback ...])

This method is like the standard `app.METHOD()` methods, but it matches for all HTTP verbs. This is useful for mapping global logic for specific path prefixes or arbitrary matches.

```javascript
app.all('/api/*', requireAuthentication);
```

### app.delete(path, callback [, callback ...])

Routes HTTP DELETE requests to the specified path with the specified callback functions.

```javascript
app.delete('/user/:id', (req, res) => {
  // Logic to delete a user
  res.sendStatus(204);
});
```

### app.disable(name)

A shortcut for `app.set(name, false)`.

```javascript
app.disable('x-powered-by');
```

### app.disabled(name)

Returns `true` if the Boolean setting `name` is `false`.

```javascript
if (app.disabled('trust proxy')) {
  console.log('Trust proxy is disabled.');
}
```

### app.enable(name)

A shortcut for `app.set(name, true)`.

```javascript
app.enable('view cache');
```

### app.enabled(name)

Returns `true` if the setting `name` is enabled (`true`).

```javascript
if (app.enabled('view cache')) {
  console.log('View caching is enabled.');
}
```

### app.engine(ext, callback)

Registers the given template engine `callback` as `ext`. By default, Express will `require()` the engine based on the file extension. For example, if you try to render a “foo.ejs” file, Express will invoke the following internally:

```javascript
app.engine('ejs', require('ejs').__express);
```

Use this method for engines that do not provide a `.__express` out of the box, or if you wish to map a different extension to the template engine.

```javascript
app.engine('html', require('ejs').renderFile);
```

### app.get(name)

Returns the value of app setting `name`.

```javascript
const trustProxy = app.get('trust proxy');
```

> **Note:** This method should not be confused with `app.get(path, ...)`, which performs routing.

### app.get(path, callback [, callback ...])

Routes HTTP GET requests to the specified path with the specified callback functions.

```javascript
app.get('/', (req, res) => {
  res.send('root');
});
```

### app.listen(port, [hostname], [backlog], [callback])

Binds and listens for connections on the specified host and port. This method is identical to Node’s `http.Server.listen()`.

```javascript
const port = 3000;
app.listen(port, () => {
  console.log(`Express app listening on port ${port}`);
});
```

The `app` returned by `express()` is a JavaScript `Function`, designed to be passed to Node’s HTTP servers as a callback to handle requests.

### app.param([name], callback)

Add callback triggers to route parameters, where `name` is the name of the parameter or an array of them, and `callback` is the callback function. The parameters of the callback function are the request object, the response object, the next middleware, and the value of the parameter.

```javascript
app.param('user', (req, res, next, id) => {
  // try to get the user details from the User model and attach it to the request object
  User.find(id, (err, user) => {
    if (err) {
      next(err);
    } else if (user) {
      req.user = user;
      next();
    } else {
      next(new Error('failed to load user'));
    }
  });
});
```

### app.path()

Returns the canonical path of the app, a string. This is useful for nested apps to create paths relative to their mount point.

```javascript
const app = express();
const blog = express();
const blogAdmin = express();

app.use('/blog', blog);
blog.use('/admin', blogAdmin);

console.log(app.path()); // ''
console.log(blog.path()); // '/blog'
console.log(blogAdmin.path()); // '/blog/admin'
```

### app.post(path, callback [, callback ...])

Routes HTTP POST requests to the specified path with the specified callback functions.

```javascript
app.post('/profile', (req, res) => {
  // Logic to create a profile
  res.status(201).send('Profile created');
});
```

### app.put(path, callback [, callback ...])

Routes HTTP PUT requests to the specified path with the specified callback functions.

```javascript
app.put('/user/:id', (req, res) => {
  // Logic to update a user
  res.send(`User ${req.params.id} updated`);
});
```

### app.render(view, [locals], callback)

Renders a `view` and sends the rendered HTML string to the `callback` function. The `locals` object provides properties for the view.

```javascript
app.render('email', { name: 'John' }, (err, html) => {
  if (err) {
    console.error(err);
    return;
  }
  // send the rendered HTML as an email
  sendEmail(html);
});
```

### app.route(path)

Returns an instance of a single route, which you can then use to handle HTTP verbs with optional middleware. Use `app.route()` to avoid duplicate route names and thus typo errors.

```javascript
app.route('/events')
  .all((req, res, next) => {
    // runs for all HTTP verbs first
    next();
  })
  .get((req, res) => {
    res.json(/* ... */);
  })
  .post((req, res) => {
    // ...
  });
```

### app.set(name, value)

Assigns setting `name` to `value`. You may store any value that you want, but certain names can be used to configure the behavior of the server.

```javascript
app.set('title', 'My Site');
app.get('title'); // "My Site"

app.set('trust proxy', true);
```

#### Application Settings

The following table lists the application settings.

| Setting | Description |
|---|---|
| `case sensitive routing` | Enable case-sensitivity for routing. Disabled by default. |
| `env` | Environment mode, defaults to `process.env.NODE_ENV` or "development". |
| `etag` | ETag generation function. Defaults to `weak`. |
| `jsonp callback name` | Specifies the default JSONP callback name. Defaults to `callback`. |
| `query parser` | Query string parsing function. Can be `simple` (default), `extended`, or a custom function. |
| `strict routing` | Enable strict routing. When enabled, the router treats `/foo` and `/foo/` as different. Disabled by default. |
| `subdomain offset` | The number of dot-separated parts of the host to remove to access subdomain. Defaults to 2. |
| `trust proxy` | Enables reverse proxy support. Disabled by default. |
| `view cache` | Enables view template compilation caching. Enabled in production by default. |
| `view engine` | The default engine extension to use when omitted. |
| `views` | A directory or an array of directories for the application's views. Defaults to `process.cwd() + '/views'`. |

### app.use([path], callback [, callback ...])

Mounts the specified middleware function or functions at the specified path: the middleware function is executed when the base of the requested path matches `path`.

```javascript
// Middleware without a mount path, gets executed for every request to the app
app.use((req, res, next) => {
  console.log('Time:', Date.now());
  next();
});

// Middleware mounted on a specific path
app.use('/user/:id', (req, res, next) => {
  console.log('Request Type:', req.method);
  next();
});

// A route handler
app.get('/user/:id', (req, res, next) => {
  res.send('USER');
});
```

---

Next, learn about the [Request](./api-reference-request.md) object that represents the HTTP request.