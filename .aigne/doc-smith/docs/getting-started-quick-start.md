# Quick Start

This guide will show you the fastest ways to get an Express application up and running. We'll cover a basic 'Hello World' example and how to use the application generator for a more structured start.

Before you begin, ensure you have Node.js and npm installed. For detailed instructions, please see our [Installation guide](./getting-started-installation.md).

## Hello World

The most straightforward way to start with Express is to create a minimal 'Hello World' application. This will help you understand the basic structure of an Express app.

1.  **Create a Project Directory**

    First, create a new directory for your project and navigate into it. Then, initialize a `package.json` file using the `-y` flag to accept all the defaults.

    ```bash Create and initialize project
    mkdir my-express-app
    cd my-express-app
    npm init -y
    ```

2.  **Install Express**

    Install Express as a dependency in your project.

    ```bash Install Express icon=logos:npm
    npm install express
    ```

3.  **Create the Application File**

    Create a file named `app.js` and add the following code. This code starts a server, defines a single route for the homepage, and listens on port 3000 for connections.

    ```javascript app.js icon=logos:javascript
    import express from 'express'

    const app = express()
    const port = 3000

    app.get('/', (req, res) => {
      res.send('Hello World!')
    })

    app.listen(port, () => {
      console.log(`Example app listening at http://localhost:${port}`)
    })
    ```

4.  **Run the Application**

    Execute the application using Node.js.

    ```bash Run the app
    node app.js
    ```

    You will see the message `Example app listening at http://localhost:3000` in your console. Open your web browser and navigate to that address to see the 'Hello World!' output.

## Application Generator

For a more robust starting point, you can use the Express application generator tool. It quickly creates an application skeleton with a standard structure, routes, and view templates.

1.  **Install the Generator**

    The generator's major version matches Express's. Install it globally using npm so you can use the `express` command from anywhere.

    ```bash Install Generator Globally icon=logos:npm
    npm install -g express-generator@4
    ```

2.  **Create the Application**

    Generate a new project in a directory of your choice. This command creates a new directory called `my-structured-app` with the generated project files.

    ```bash Create the app
    express my-structured-app
    ```

3.  **Install Dependencies**

    Navigate into the newly created directory and install the required dependencies listed in `package.json`.

    ```bash Install Dependencies
    cd my-structured-app
    npm install
    ```

4.  **Start the Server**

    Run the application using the `npm start` command, which is a script defined in the generated `package.json`.

    ```bash Start the server
    npm start
    ```

    You can now view the default website by navigating to `http://localhost:3000` in your browser.

## Next Steps

Congratulations! You've successfully created and run your first Express application. Now that you have a basic setup, you're ready to explore more advanced topics.

We recommend diving into our [Guides](./guides.md) to learn about core concepts like [Routing](./guides-routing.md) and [Writing Middleware](./guides-writing-middleware.md).