# Hello World

This example is the simplest way to create an application with Express. It demonstrates the basic structure of an Express app and verifies that your environment is set up correctly.

Before you begin, ensure you have followed the steps in our [Installation guide](./getting-started-installation.md) to install Node.js and Express.

### The Code

First, let's create a file to hold our application code. Create a new file named `app.js` and add the following code:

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

### Running the Application

To run the application, follow these steps:

1.  Save the code above in a file named `app.js`.
2.  Open your terminal and navigate to the directory where you saved the file.
3.  Run the application using the following command:

    ```bash
    node app.js
    ```

4.  You will see the following message in your terminal, indicating that your server is running:

    ```
    Example app listening at http://localhost:3000
    ```

### Viewing the Output

Now that your server is running, open a web browser and navigate to [http://localhost:3000](http://localhost:3000). You should see a page displaying the text "Hello World!".

### Code Breakdown

Let's break down the code to understand what each part does:

-   **`import express from 'express'`**: This line imports the Express framework module, making its functionality available in your file.
-   **`const app = express()`**: This creates an instance of the Express application. The `app` object has methods for routing HTTP requests, configuring middleware, rendering HTML views, and more.
-   **`const port = 3000`**: This defines the port number on which the server will listen for incoming requests.
-   **`app.get('/', (req, res) => { ... })`**: This defines a route handler. It tells the application to respond to HTTP GET requests for the root URL (`/`).
    -   `req` (request) and `res` (response) are the two arguments to the callback function. `req` is an object containing information about the incoming HTTP request, and `res` is an object used to send a response back to the client.
-   **`res.send('Hello World!')`**: This is inside the route handler's callback. It sends the string "Hello World!" as the response body to the client that made the request.
-   **`app.listen(port, () => { ... })`**: This method starts the server. It tells the `app` to listen for connections on the specified `port`. The callback function is executed once the server has successfully started.

### Next Steps

Congratulations, you've created and run your first Express application! Now that you understand the basics, you can learn how to scaffold a more complete application structure by moving on to the [Application Generator](./getting-started-generator.md) guide.