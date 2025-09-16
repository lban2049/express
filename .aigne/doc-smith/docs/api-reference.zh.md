# API 参考

本节为 Express 中所有可用的公共 API 提供了全面而详细的参考。该框架的核心围绕处理 Web 请求生命周期的四个主要对象构建。理解这些对象是掌握 Express 的关键。

以下各节提供了关于相应对象属性和方法的详细信息，包括参数、返回值和实际代码示例。

<x-cards data-columns="2">
  <x-card data-title="应用程序" data-href="/api-reference/application" data-icon="lucide:box">
    主要的 `app` 对象，代表 Express 应用程序。了解其用于路由、中间件配置、模板渲染和启动服务器的属性和方法。
  </x-card>
  <x-card data-title="请求" data-href="/api-reference/request" data-icon="lucide:arrow-down-circle">
    `req` 对象，代表传入的 HTTP 请求。了解如何访问路由参数、查询字符串、请求头、请求体等。
  </x-card>
  <x-card data-title="响应" data-href="/api-reference/response" data-icon="lucide:arrow-up-circle">
    `res` 对象，代表应用程序发送的 HTTP 响应。了解如何发送响应、设置状态码、Cookie 和响应头。
  </x-card>
  <x-card data-title="路由器" data-href="/api-reference/router" data-icon="lucide:git-fork">
    `express.Router` 对象，一个完整的中间件和路由系统。使用它来创建模块化、可挂载的路由处理程序，以组织你的应用程序。
  </x-card>
</x-cards>

深入了解特定部分，以获取 Express API 各个部分的详细信息。有关如何结合使用这些 API 的实际示例和指南，请参阅我们的 [指南](./guides.md) 部分。