# Using Template Engines

A template engine enables you to use static template files in your application. At runtime, the template engine replaces variables in a template file with actual values and transforms the template into an HTML file sent to the client. This approach makes it easier to design an HTML page.

Express has support for many popular template engines. In this guide, we'll use EJS as an example.

## Setting up the Template Engine

To render template files, you need to configure a few application settings. The most important ones are `views`, the directory where the template files are located, and `view engine`, the template engine to use.

Here's how to set up EJS as your view engine:

1.  **Install the engine:**

    ```bash Terminal icon=lucide:terminal
    npm install ejs --save
    ```

2.  **Configure Express settings:**

    Set the `views` directory and the `view engine` in your application. If your template files are in a directory named `views`, you can set it up like this:

    ```javascript app.js icon=logos:javascript
    const express = require('express');
    const path = require('node:path');
    const app = express();
    
    // Set the directory where the template files are located
    app.set('views', path.join(__dirname, 'views'));
    
    // Set the view engine to ejs
    app.set('view engine', 'ejs');
    
    app.get('/', (req, res) => {
      res.render('index', { title: 'Hey', message: 'Hello there!' });
    });
    
    app.listen(3000, () => console.log('Server started on port 3000'));
    ```

3.  **Create a template file:**

    Now, create an EJS template file named `index.ejs` inside the `views` directory:

    ```html views/index.ejs icon=vscode-icons:file-type-ejs
    <!DOCTYPE html>
    <html>
      <head>
        <title><%= title %></title>
      </head>
      <body>
        <h1><%= message %></h1>
      </body>
    </html>
    ```

When you run the application and navigate to the root URL, Express will render `index.ejs`, replacing the local variables `title` and `message` with the values provided in the `res.render()` call. The resulting HTML will be sent to the browser.

## How It Works: `app.engine()`

Behind the scenes, Express needs to know which function to call for a given file extension. This is handled by the `app.engine(ext, callback)` method.

When you set the `view engine` without specifying an engine for the extension, Express automatically requires the engine and uses its `__express` property. For example, if you try to render an `.ejs` file, Express does the following internally:

```javascript Internal Express Logic
app.engine('ejs', require('ejs').__express);
```

This convention is followed by many popular template engines.

### Using a Different File Extension

What if you want to use a different file extension, like `.html`, with a specific template engine? You can use `app.engine()` to map the extension to the engine's render function. 

For example, to use EJS for files with an `.html` extension, you can do this:

```javascript app.js icon=logos:javascript
const ejs = require('ejs');

// Map the EJS template engine to '.html' files
app.engine('html', ejs.renderFile);

// Set the view engine to 'html'
app.set('view engine', 'html');
```

In this case, EJS provides a `renderFile(path, options, callback)` method with the signature that Express expects. After this setup, you can render `.html` files using `res.render()`.

For engines that do not follow the `.__express` convention or have a different function signature, the [Consolidate.js](https://github.com/tj/consolidate.js) library is a popular solution. It provides a standard interface for a wide variety of Node.js template engines, allowing them to work seamlessly with Express.

## View Caching

Express provides a setting to cache the view templates, which can improve performance in production by avoiding repeated file system lookups and template compilation. 

You can enable it with:

```javascript
app.enable('view cache');
```

By default, view caching is automatically enabled when your application is running in the production environment (`NODE_ENV` is set to `'production'`). In development, it is disabled to ensure you always see the latest version of your templates without restarting the server.

---

Now that you understand how to render dynamic content with template engines, you can build more complex web pages. To learn more about how to structure your application's endpoints, proceed to the [Routing](./guides-routing.md) guide.