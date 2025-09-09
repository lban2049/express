# Getting Started

Welcome to Express! This guide will walk you through the essential steps to get your first Node.js web application up and running. We'll cover everything from installation to creating a simple "Hello World" server.

Express is a minimalist and flexible Node.js web application framework that provides a robust set of features for web and mobile applications. With a myriad of HTTP utility methods and middleware at your disposal, creating a robust API is quick and easy.

A basic Express app looks like this:

```javascript Hello World Example icon=logos:javascript
import express from 'express'

const app = express()

app.get('/', (req, res) => {
  res.send('Hello World')
})

app.listen(3000)
```

To begin, follow our detailed guides for installation and creating your first application.

<x-cards>
  <x-card data-title="Installation" data-icon="lucide:download" data-href="/getting-started/installation">
    Step-by-step instructions on how to set up your environment and install Express into a new or existing Node.js project.
  </x-card>
  <x-card data-title="Quick Start" data-icon="lucide:rocket" data-href="/getting-started/quick-start">
    Build your first 'Hello World' application or use the application generator to quickly scaffold a complete project structure.
  </x-card>
</x-cards>

Once you have your basic application running, you'll be ready to explore the core concepts of Express. A great next step is to dive into the [API Reference](./api-reference.md) to understand the application, request, response, and router objects that form the foundation of any Express app.