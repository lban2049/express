# API 参考

Express API 的设计旨在实现最小化和灵活性，为构建 Web 和移动应用程序提供了一套强大的功能。本参考文档介绍了该框架的核心组件：应用程序对象、请求和响应对象以及路由器。

每个组件都有详细的文档，涵盖其属性、方法和事件。请浏览以下部分，了解如何充分利用 Express API 的强大功能。

<x-cards data-columns="2">
  <x-card data-title="应用程序" data-icon="lucide:box" data-href="/api-reference/application">
    `app` 对象代表 Express 应用程序。它提供了用于路由 HTTP 请求、配置中间件、渲染 HTML 视图、注册模板引擎以及管理应用程序设置的方法。
  </x-card>
  <x-card data-title="请求" data-icon="lucide:arrow-down-left" data-href="/api-reference/request">
    `req` 对象代表 HTTP 请求，并包含请求查询字符串、参数、正文、HTTP 标头等属性。它是 Node 自带请求对象的增强版本。
  </x-card>
  <x-card data-title="响应" data-icon="lucide:arrow-up-right" data-href="/api-reference/response">
    `res` 对象代表 Express 应用在收到请求时发送的 HTTP 响应。它提供了向客户端发送各类响应的方法。
  </x-card>
  <x-card data-title="路由器" data-icon="lucide:milestone" data-href="/api-reference/router">
    `Router` 对象就像一个“迷你应用”，能够执行中间件和路由功能。每个 Express 应用程序都有一个内置的应用路由器。可使用它来创建模块化、可挂载的路由处理器。
  </x-card>
</x-cards>

理解这些核心对象是掌握 Express 的关键。请深入阅读每个组件的详细文档，以了解其具体的方法和属性。一个很好的起点是 [应用程序](./api-reference-application.md) 文档，因为它是每个 Express 应用的核心。