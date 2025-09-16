# Installation

Welcome to Express! Installing the framework is a straightforward process. As a [Node.js](https://nodejs.org/en/) module, Express is managed through the [npm registry](https://www.npmjs.com/). This guide will walk you through the necessary steps to get it set up in your development environment.

## Prerequisites

Before you can install Express, you must have Node.js and npm (Node Package Manager) installed on your system.

<x-card data-title="Node.js Version Requirement" data-icon="lucide:milestone">
Express requires **Node.js version 18 or higher**. If you don't have it installed, please [download and install the latest version from the official Node.js website](https://nodejs.org/en/download/). The Node Package Manager (npm) is included with every Node.js installation.
</x-card>

You can verify your installed versions by running the following commands in your terminal:

```bash Check Node.js and npm versions icon=mdi:nodejs
node -v
npm -v
```

## Installation Steps

Once the prerequisites are in place, you can proceed with installing Express into your project.

### 1. Initialize Your Project

If you are starting a new project, first create a directory for it and navigate inside. Then, initialize a new Node.js project to create a `package.json` file. This file will manage your project's dependencies and scripts.

```bash Initialize a new project icon=mdi:folder-outline
mkdir my-express-app
cd my-express-app
npm init -y
```

The `-y` flag automatically accepts the default settings, which is perfect for getting started quickly.

### 2. Install Express

Now, use the `npm install` command to add Express to your project. This will download the package into a `node_modules` directory and list it as a dependency in your `package.json` file.

```bash Install Express icon=mdi:npm
npm install express
```

After the command finishes, you can check your `package.json` file. You should see `express` listed under the `dependencies` section.

## Next Steps

Congratulations, you have successfully installed Express! You are now ready to create your first web server.

Continue to the next section to build a simple '[Hello World](./getting-started-hello-world.md)' application.