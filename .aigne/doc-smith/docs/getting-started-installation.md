# Installation

This guide provides step-by-step instructions for installing Express in your Node.js project. Express is a module available through the npm registry, the standard package manager for Node.js.

## Prerequisites

Before you can install Express, you need to have Node.js and npm (Node Package Manager) installed on your system.

- **Node.js**: Express requires **Node.js version 18 or higher**. You can download and install it from the official [Node.js website](https://nodejs.org/en/download/).

To check if you have Node.js and npm installed, you can run the following commands in your terminal:

```bash Check Node.js and npm versions
node -v
npm -v
```

## Installation Steps

Follow these steps to add Express to your project.

### Step 1: Initialize Your Project

If you are starting a new project, first create a directory for it and navigate into it. Then, initialize a Node.js project by running the `npm init` command. This will create a `package.json` file, which manages your project's dependencies and other metadata.

```bash Initialize a Node.js project icon=mdi:folder-open
mkdir my-express-app
cd my-express-app
npm init -y
```

The `-y` flag accepts the default settings for the `package.json` file.

### Step 2: Install Express

Now, you can install Express using the `npm install` command. This will download the Express package and add it as a dependency in your `package.json` file.

```bash Install Express icon=logos:npm-icon
npm install express
```

After the command completes, you will see Express listed under the `dependencies` section of your `package.json` file, and a `node_modules` directory will be created in your project containing the Express package and its dependencies.

## Next Steps

With Express successfully installed, you're ready to build your first web application. Continue to the [Quick Start](./getting-started-quick-start.md) guide to create a simple "Hello World" server.