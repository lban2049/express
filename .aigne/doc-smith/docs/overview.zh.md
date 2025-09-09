# 概述

![Express Logo](https://i.cloudup.com/zfY6lL7eFa-3000x3000.png)

Express 是一个为 [Node.js](https://nodejs.org/) 设计的快速、灵活、极简的 Web 框架。它为构建单页和多页 Web 应用以及功能强大的 API 提供了一套强大的功能。借助庞大的中间件包生态系统，Express 允许您按需添加功能，而无需强加任何固定的结构。

以下是一个 Express 应用的简单示例，该示例启动一个服务器并在 3000 端口上监听连接：

```javascript Hello World 示例 icon=logos:javascript
import express from 'express'

const app = express()

app.get('/', (req, res) => {
  res.send('Hello World')
})

app.listen(3000)
```

## 设计理念

The Express 的设计理念是为 HTTP 服务器提供小巧、强大的工具，使其成为单页应用、网站、混合应用或公共 HTTP API 的绝佳解决方案。Express 不会强迫您使用任何特定的 ORM 或模板引擎。通过支持超过 14 种模板引擎，您可以快速打造完美的框架。

## 主要特性

Express 在 Node.js 原有特性的基础上，提供了一层轻量级的基础 Web 应用功能，而不会掩盖这些您所熟悉和喜爱的特性。

<x-cards data-columns="3">
  <x-card data-title="强大的路由功能" data-icon="lucide:milestone">
    全面的路由系统，用于处理动态 URL 和 HTTP 方法。
  </x-card>
  <x-card data-title="高性能" data-icon="lucide:gauge-circle">
    专注于性能，确保您的应用快速且响应灵敏。
  </x-card>
  <x-card data-title="HTTP 辅助工具" data-icon="lucide:webhook">
    内置用于重定向、缓存和其他常见 HTTP 任务的辅助工具。
  </x-card>
  <x-card data-title="灵活的中间件" data-icon="lucide:layers">
    庞大的中间件生态系统，用于处理解析、日志记录和身份验证等任务。
  </x-card>
  <x-card data-title="模板引擎支持" data-icon="lucide:layout-template">
    支持超过 14 种模板引擎，以简化 HTML 的生成。
  </x-card>
  <x-card data-title="内容协商" data-icon="lucide:file-symlink">
    提供工具，帮助在同一 URI 上为资源提供不同版本。
  </x-card>
</x-cards>

## 如何使用本文档

本文档旨在帮助您快速入门，并在需要时找到详细信息。以下是导航方法：

<x-cards>
  <x-card data-title="入门指南" data-icon="lucide:rocket" data-href="/getting-started">
    遵循我们的分步指南来安装 Express 并运行您的第一个应用。
  </x-card>
  <x-card data-title="API 参考" data-icon="lucide:book-marked" data-href="/api-reference">
    深入了解 Application、Request、Response 和 Router 对象的详细信息。
  </x-card>
  <x-card data-title="指南" data-icon="lucide:compass" data-href="/guides">
    查找针对路由、中间件和提供文件等常见场景的实用、基于任务的指南。
  </x-card>
  <x-card data-title="社区与贡献" data-icon="lucide:users" data-href="/community">
    了解如何参与、为项目做贡献以及报告问题。
  </x-card>
</x-cards>

准备好开始构建了吗？请前往 [安装](./getting-started-installation.md) 指南来设置您的项目。