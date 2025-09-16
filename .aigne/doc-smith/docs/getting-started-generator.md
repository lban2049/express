# Application Generator

For a fast start, you can use the `express-generator` tool to quickly create a basic application skeleton. This is an excellent way to get a standard project structure up and running without writing boilerplate code from scratch.

Follow these steps to generate, install, and run a new Express application.

### 1. Install the Generator

First, install the executable command-line tool using `npm`. The `-g` flag installs the package globally, making the `express` command available in your terminal.

```bash Install Generator icon=logos:npm
npm install -g express-generator@4
```

Note: The generator's major version should match the Express major version you intend to use.

### 2. Create the Application

Once the generator is installed, you can create a new application. The following command will generate a new Express project in a directory named `my-express-app` and then navigate into it.

```bash Create App icon=mdi:folder-plus-outline
express my-express-app && cd my-express-app
```

This command creates a new directory with a standard structure, including an `app.js` file, `routes` and `views` directories, and a `package.json` file.

### 3. Install Dependencies

The generated `package.json` file contains a list of all the dependencies your new application needs to run. Install them using the `npm install` command.

```bash Install Dependencies icon=logos:npm
npm install
```

### 4. Start the Server

Your application is now ready to be launched. The generated `package.json` includes a convenient `start` script to run the server.

```bash Start Server icon=lucide:play
npm start
```

### 5. View Your Application

Open your web browser and navigate to the following address to see your new Express application running:

[http://localhost:3000](http://localhost:3000)

## Next Steps

You now have a fully functional, scaffolded Express application! A great next step is to explore how to define your application's URLs and handle incoming requests. Learn more in the [Routing Guide](./guides-routing.md).