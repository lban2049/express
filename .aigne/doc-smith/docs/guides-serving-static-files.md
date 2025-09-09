# Serving Static Files

To serve static files such as images, CSS files, and JavaScript files, use the `express.static` built-in middleware function in Express. This function is based on [serve-static](https://github.com/expressjs/serve-static) and provides a simple way to make assets available to your users.

## Basic Usage

The function signature is `express.static(root, [options])`.

The `root` argument specifies the root directory from which to serve static assets. For example, if you keep your images, CSS, and JavaScript files in a directory named `public`, you can use `express.static` like this:

```javascript app.js icon=logos:javascript
import express from 'express';

const app = express();

app.use(express.static('public'));

app.listen(3000, () => {
  console.log('App listening on port 3000');
});
```

Now, you can load the files that are in the `public` directory. For example, if you have a file at `public/images/logo.png`, you can access it at `http://localhost:3000/images/logo.png`.

### Complete Example

Let's create a simple project to demonstrate this. Assume your project has the following file structure:

```bash File Structure icon=mdi:folder-outline
. 
├── app.js
└── public
    ├── index.html
    └── css
        └── style.css
```

1.  **Create the server file:**

    ```javascript app.js icon=logos:javascript
    import express from 'express';
    import path from 'path';
    import { fileURLToPath } from 'url';

    // Use __dirname in ES modules
    const __filename = fileURLToPath(import.meta.url);
    const __dirname = path.dirname(__filename);

    const app = express();

    // Serve static files from the 'public' directory
    app.use(express.static(path.join(__dirname, 'public')));

    app.listen(3000, () => {
      console.log('App listening on port 3000 at http://localhost:3000');
    });
    ```

2.  **Create your static assets:**

    ```html public/index.html icon=logos:html-5
    <!DOCTYPE html>
    <html>
    <head>
      <title>Static Files</title>
      <link rel="stylesheet" type="text/css" href="/css/style.css">
    </head>
    <body>
      <h1>Hello from a Static HTML file!</h1>
    </body>
    </html>
    ```

    ```css public/css/style.css icon=logos:css-3
    body {
      font-family: sans-serif;
      background-color: #f0f0f0;
      color: #333;
    }
    h1 {
      color: #005a9c;
    }
    ```

3.  **Run the application and view the output.** When you visit `http://localhost:3000`, the `index.html` file will be served automatically, and it will correctly load `style.css`.

## Using a Virtual Path Prefix

To create a virtual path prefix (where the path in the URL does not exist in the file system), specify a mount path for the static directory, as shown below:

```javascript app.js icon=logos:javascript
app.use('/static', express.static('public'));
```

Now, you can load the files that are in the `public` directory from the `/static` path prefix.

For example, you would access a file at `public/images/logo.png` by visiting `http://localhost:3000/static/images/logo.png`.

## Best Practice: Use Absolute Paths

It is highly recommended to use an absolute path for the directory that you serve. This prevents issues that can arise from starting the app from different directories. You can use the `path` module and the `__dirname` global variable for this:

```javascript app.js icon=logos:javascript
import path from 'path';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// ...

app.use('/static', express.static(path.join(__dirname, 'public')));
```

This approach ensures that your application will find the `public` directory regardless of where you launch the process.

---

Now that you understand how to serve static files, you might want to learn more about creating your own middleware. Proceed to the [Writing Middleware](./guides-writing-middleware.md) guide to learn more.