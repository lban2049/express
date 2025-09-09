# API Reference

The Express API is designed to be minimal and flexible, providing a robust set of features for building web and mobile applications. This reference documents the core components of the framework: the application object, the request and response objects, and the router.

Each component has detailed documentation covering its properties, methods, and events. Explore the following sections to learn how to leverage the full power of the Express API.

<x-cards data-columns="2">
  <x-card data-title="Application" data-icon="lucide:box" data-href="/api-reference/application">
    The `app` object represents the Express application. It has methods for routing HTTP requests, configuring middleware, rendering HTML views, registering a template engine, and managing application settings.
  </x-card>
  <x-card data-title="Request" data-icon="lucide:arrow-down-left" data-href="/api-reference/request">
    The `req` object represents the HTTP request and has properties for the request query string, parameters, body, HTTP headers, and much more. It's an enhanced version of Node's own request object.
  </x-card>
  <x-card data-title="Response" data-icon="lucide:arrow-up-right" data-href="/api-reference/response">
    The `res` object represents the HTTP response that an Express app sends when it gets a request. It provides methods for sending various types of responses to the client.
  </x-card>
  <x-card data-title="Router" data-icon="lucide:milestone" data-href="/api-reference/router">
    The `Router` object is like a 'mini-app,' capable of performing middleware and routing functions. Every Express application has a built-in app router. Use it to create modular, mountable route handlers.
  </x-card>
</x-cards>

Understanding these core objects is key to mastering Express. Dive into the detailed documentation for each component to learn about their specific methods and properties. A great place to start is the [Application](./api-reference-application.md) documentation, as it's the heart of every Express app.