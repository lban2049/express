# 概述

![Express Logo](https://i.cloudup.com/zfY6lL7eFa-3000x3000.png)

Express 是一个基于 [Node.js](https://nodejs.org) 平台的快速、简洁、灵活的 Web 框架。它提供了一系列强大的 Web 应用基本功能，同时又不会掩盖你所熟悉的 Node.js 的原生特性。它已成为 Node.js 事实上的标准服务器框架。

本概述将介绍 Express 的核心理念、主要功能，并为你提供进一步学习的资源。

## 理念

Express 的理念是为 HTTP 服务器提供小巧而强大的工具集，使其成为单页应用、网站、混合应用或公共 HTTP API 的理想解决方案。

Express 不会强制你使用任何特定的 ORM 或模板引擎。它支持超过 14 种模板引擎，让你可以快速打造出完美的框架。这种灵活性是其被广泛采用的关键原因。

## 初识

Express 应用的核心是一系列中间件和路由函数的调用。下面这个简单的 "Hello World" 示例展示了 Express 应用的基本结构。

```javascript Hello World Server icon=logos:javascript
import express from 'express'

const app = express()

// 为根 URL 定义路由处理程序
app.get('/', (req, res) => {
  res.send('Hello World')
})

// 启动服务器并监听 3000 端口
app.listen(3000, () => {
  console.log('Server is listening on port 3000');
});
```
这段代码创建了一个 Web 服务器，它会监听对根 URL（`/`）的 GET 请求，并以文本 "Hello World" 进行响应。对于任何其他路径，它将返回 `404 Not Found`。

## 核心功能

Express 为 Web 和移动应用提供了一套强大的功能：

*   **强大的路由：** 一套完善的路由系统，用于处理动态 URL 和 HTTP 方法。
*   **卓越的性能：** 专注于性能，确保你的应用快速且可扩展。
*   **高测试覆盖率：** 通过极高的测试覆盖率来保证质量。
*   **HTTP 辅助工具：** 内置用于重定向、缓存等的辅助工具。
*   **视图系统：** 支持超过 14 种模板引擎，用于渲染动态内容。
*   **内容协商：** 提供根据客户端请求响应不同内容格式的工具。

## 生态系统与社区

Express 拥有丰富的生态系统和活跃的社区。无论你需要帮助、希望做出贡献，还是在寻找官方中间件，这些资源都将是你的起点。

<x-cards data-columns="3">
  <x-card data-title="网站与文档" data-icon="lucide:book-open" data-href="https://expressjs.com/">
    文档、指南和 API 参考的官方来源。
  </x-card>
  <x-card data-title="官方中间件" data-icon="lucide:github" data-href="https://github.com/expressjs">
    在 GitHub 组织中探索官方中间件和模块。
  </x-card>
  <x-card data-title="社区讨论" data-icon="lucide:message-square-plus" data-href="https://github.com/expressjs/discussions">
    参与关于 Express 开发和使用的讨论。
  </x-card>
</x-cards>

## 后续步骤

现在你已经对 Express 有了宏观的了解，继续学习的最佳方式是构建你的第一个应用。我们的[入门指南](./getting-started.md)将引导你完成安装过程，并从零开始创建一个简单的服务器。