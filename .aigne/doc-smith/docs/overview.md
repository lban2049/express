# Overview

![Express Logo](https://i.cloudup.com/zfY6lL7eFa-3000x3000.png)

Express is a fast, unopinionated, and minimalist web framework for [Node.js](https://nodejs.org/). It provides a robust set of features for building single and multi-page web applications, as well as powerful APIs. With a massive ecosystem of middleware packages, Express allows you to add functionality as you need it, without imposing a rigid structure.

Here's a simple example of an Express application that starts a server and listens on port 3000 for connections:

```javascript Hello World Example icon=logos:javascript
import express from 'express'

const app = express()

app.get('/', (req, res) => {
  res.send('Hello World')
})

app.listen(3000)
```

## Philosophy

The Express philosophy is to provide small, robust tooling for HTTP servers, making it a great solution for single-page applications, websites, hybrid apps, or public HTTP APIs. Express does not force you to use any specific ORM or template engine. With support for over 14 template engines, you can quickly craft your perfect framework.

## Key Features

Express provides a thin layer of fundamental web application features, without obscuring the Node.js features that you know and love.

<x-cards data-columns="3">
  <x-card data-title="Robust Routing" data-icon="lucide:milestone">
    A comprehensive routing system to handle dynamic URLs and HTTP methods.
  </x-card>
  <x-card data-title="High Performance" data-icon="lucide:gauge-circle">
    A focus on performance ensures your applications are fast and responsive.
  </x-card>
  <x-card data-title="HTTP Helpers" data-icon="lucide:webhook">
    Built-in helpers for redirection, caching, and other common HTTP tasks.
  </x-card>
  <x-card data-title="Flexible Middleware" data-icon="lucide:layers">
    An extensive middleware ecosystem to handle tasks like parsing, logging, and authentication.
  </x-card>
  <x-card data-title="Template Engine Support" data-icon="lucide:layout-template">
    Supports over 14 template engines to simplify generating HTML.
  </x-card>
  <x-card data-title="Content Negotiation" data-icon="lucide:file-symlink">
    Tools to help serve different versions of a resource at the same URI.
  </x-card>
</x-cards>

## How to Use These Docs

This documentation is designed to help you get started quickly and find detailed information when you need it. Here’s how to navigate:

<x-cards>
  <x-card data-title="Getting Started" data-icon="lucide:rocket" data-href="/getting-started">
    Follow our step-by-step guide to install Express and run your first application.
  </x-card>
  <x-card data-title="API Reference" data-icon="lucide:book-marked" data-href="/api-reference">
    Dive deep into the details of the Application, Request, Response, and Router objects.
  </x-card>
  <x-card data-title="Guides" data-icon="lucide:compass" data-href="/guides">
    Find practical, task-based guides for common scenarios like routing, middleware, and serving files.
  </x-card>
  <x-card data-title="Community & Contributing" data-icon="lucide:users" data-href="/community">
    Learn how to get involved, contribute to the project, and report issues.
  </x-card>
</x-cards>

Ready to start building? Head over to the [Installation](./getting-started-installation.md) guide to set up your project.