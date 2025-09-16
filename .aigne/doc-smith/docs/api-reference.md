# API Reference

This section provides a comprehensive and detailed reference for all public APIs available in Express. The core of the framework is structured around four main objects that handle the lifecycle of a web request. Understanding these objects is key to mastering Express.

Each of the following sections provides detailed information about the properties and methods of the respective object, complete with parameters, return values, and practical code examples.

<x-cards data-columns="2">
  <x-card data-title="Application" data-href="/api-reference/application" data-icon="lucide:box">
    The main `app` object, which represents the Express application. Learn about its properties and methods for routing, middleware configuration, template rendering, and starting the server.
  </x-card>
  <x-card data-title="Request" data-href="/api-reference/request" data-icon="lucide:arrow-down-circle">
    The `req` object, which represents the incoming HTTP request. Discover how to access route parameters, query strings, headers, the request body, and more.
  </x-card>
  <x-card data-title="Response" data-href="/api-reference/response" data-icon="lucide:arrow-up-circle">
    The `res` object, which represents the HTTP response that the application sends. Learn how to send responses, set status codes, cookies, and headers.
  </x-card>
  <x-card data-title="Router" data-href="/api-reference/router" data-icon="lucide:git-fork">
    The `express.Router` object, a complete middleware and routing system. Use it to create modular, mountable route handlers to organize your application.
  </x-card>
</x-cards>

Dive into the specific sections to get detailed information for each part of the Express API. For practical examples and guides on how to use these APIs together, please see our [Guides](./guides.md) section.