# Overview

![Express Logo](https://i.cloudup.com/zfY6lL7eFa-3000x3000.png)

Express is a fast, unopinionated, and minimalist web framework for [Node.js](https://nodejs.org). It provides a thin layer of fundamental web application features, without obscuring Node.js features that you know and love. It's the de facto standard server framework for Node.js.

This overview introduces the core philosophy of Express, its main features, and where to find more information to continue your journey.

## Philosophy

The Express philosophy is to provide small, robust tooling for HTTP servers, making it a great solution for single-page applications, websites, hybrids, or public HTTP APIs.

Express does not force you to use any specific ORM or template engine. With support for over 14 template engines, you can quickly craft your perfect framework. This flexibility is a key reason for its widespread adoption.

## A First Look

At its core, an Express application is a series of middleware and routing function calls. The following is a simple "Hello World" example that demonstrates the basic structure of an Express app.

```javascript Hello World Server icon=logos:javascript
import express from 'express'

const app = express()

// Define a route handler for the root URL
app.get('/', (req, res) => {
  res.send('Hello World')
})

// Start the server and listen on port 3000
app.listen(3000, () => {
  console.log('Server is listening on port 3000');
});
```
This code creates a web server that listens for a GET request to the root URL (`/`) and responds with the text "Hello World". For any other path, it will respond with a `404 Not Found`.

## Core Features

Express provides a powerful set of features for web and mobile applications:

*   **Robust Routing:** A comprehensive routing system for handling dynamic URLs and HTTP methods.
*   **High Performance:** A focus on performance to ensure your applications are fast and scalable.
*   **High Test Coverage:** A commitment to quality with a super-high test coverage.
*   **HTTP Helpers:** Built-in helpers for redirection, caching, and more.
*   **View System:** Supports over 14 template engines for rendering dynamic content.
*   **Content Negotiation:** Tools for responding with different content formats based on client requests.

## Ecosystem and Community

Express has a rich ecosystem and a vibrant community. Whether you need help, want to contribute, or are looking for official middleware, these resources are your starting point.

<x-cards data-columns="3">
  <x-card data-title="Website and Docs" data-icon="lucide:book-open" data-href="https://expressjs.com/">
    The official source for documentation, guides, and API references.
  </x-card>
  <x-card data-title="Official Middleware" data-icon="lucide:github" data-href="https://github.com/expressjs">
    Explore the GitHub organization for official middleware and modules.
  </x-card>
  <x-card data-title="Community Discussions" data-icon="lucide:message-square-plus" data-href="https://github.com/expressjs/discussions">
    Join the discussion on the development and usage of Express.
  </x-card>
</x-cards>

## Next Steps

Now that you have a high-level understanding of Express, the best way to continue is to build your first application. Our [Getting Started](./getting-started.md) guide will walk you through the installation process and creating a simple server from scratch.