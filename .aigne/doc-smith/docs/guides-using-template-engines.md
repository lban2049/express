# Using Template Engines

A template engine enables you to use static template files in your application. At runtime, the template engine replaces variables in a template file with actual values, and transforms the template into an HTML file sent to the client. This approach makes it easier to design an HTML page.

Express has support for many popular template engines, and this guide will walk you through the process of integrating them into your application.

## Configuration

To render template files, you need to set the following application settings:

*   `views`: The directory where the template files are located. For example: `app.set('views', './views')`. This defaults to the `views` directory in the application root directory.
*   `view engine`: The default template engine to use. For example: `app.set('view engine', 'pug')`. There is no need to specify the engine's file extension.

In a production environment, it's also recommended to enable `view cache`, which is on by default in production mode. This setting caches the template, preventing it from being re-parsed on every request, which improves performance.

```javascript app.js icon=logos:javascript
// In production, the view cache is enabled by default.
if (process.env.NODE_ENV === 'production') {
  app.enable('view cache');
}
```

## Integrating a Template Engine

Here’s a step-by-step guide to integrating a template engine. We will use EJS as an example.

### Step 1: Install the Engine

First, you need to install the engine's package using npm.

```bash Terminal icon=lucide:terminal
npm install ejs
```

### Step 2: Configure Express

Next, configure Express to use your chosen template engine. You'll set the `views` directory and the `view engine`.

```javascript app.js icon=logos:express
const express = require('express');
const path = require('path');
const app = express();

// 1. Set the views directory
app.set('views', path.join(__dirname, 'views'));

// 2. Set the view engine to ejs
app.set('view engine', 'ejs');

app.get('/', (req, res) => {
  // Render the view
});

app.listen(3000, () => console.log('Server started on port 3000'));
```

### Step 3: Create a Template File

Now, create a template file in your `views` directory. For this example, create `views/index.ejs`.

```html views/index.ejs icon=lucide:file-code
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title><%= title %></title>
</head>
<body>
  <h1><%= message %></h1>
  <p>Welcome to our page!</p>
</body>
</html>
```

Notice the `<%= ... %>` tags. These are EJS tags for outputting the value of a variable.

### Step 4: Render the View

Finally, use the `res.render()` method within a route to render your template. The first argument is the name of the view file (without the extension), and the second is an object containing data to be passed to the template.

```javascript app.js icon=logos:express
// ... (previous setup)

app.get('/', (req, res) => {
  const data = {
    title: 'My Awesome Page',
    message: 'Hello from Express!'
  };
  
  res.render('index', data);
});

// ... (listen call)
```

When you navigate to the root URL (`/`), Express will render the `index.ejs` template, replacing `title` and `message` with the values from the data object, and send the resulting HTML to the browser.

## Custom Engine Registration with `app.engine()`

By convention, Express automatically requires the engine specified in `app.set('view engine', ...)`. For example, setting the view engine to 'ejs' is equivalent to `app.engine('ejs', require('ejs').__express)`.

However, you might want to use a different file extension, like `.html`, with a specific engine. You can achieve this using the `app.engine(ext, callback)` method. This method allows you to map any file extension to a template engine.

For example, to map the `.html` extension to the EJS engine:

```javascript app.js icon=logos:express
const express = require('express');
const app = express();

// Register ejs as the engine for .html files
app.engine('html', require('ejs').renderFile);

// Set the view engine to html
app.set('view engine', 'html');
app.set('views', __dirname + '/views');

app.get('/', (req, res) => {
  // Now Express will look for 'index.html' in the views directory
  res.render('index', { title: 'HTML with EJS' });
});
```

Some template engines do not follow the `(path, options, callback)` signature that Express expects. The [Consolidate.js](https://github.com/ladjs/consolidate) library provides a standardized interface for a wide range of popular Node.js template engines, making them seamlessly compatible with Express.

---

Now that you know how to render dynamic content, you might want to learn how to serve static assets like CSS and client-side JavaScript. Proceed to the [Serving Static Files](./guides-serving-static-files.md) guide to learn more.