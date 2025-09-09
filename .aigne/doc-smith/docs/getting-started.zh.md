# 快速入门

欢迎使用 Express！本指南将引导您完成基本步骤，以启动并运行您的第一个 Node.js Web 应用程序。我们将涵盖从安装到创建简单的“Hello World”服务器的所有内容。

Express 是一个极简且灵活的 Node.js Web 应用程序框架，为 Web 和移动应用程序提供了一套强大的功能。借助无数可用的 HTTP 实用工具方法和中间件，您可以快速轻松地创建强大的 API。

一个基本的 Express 应用程序如下所示：

```javascript Hello World Example icon=logos:javascript
import express from 'express'

const app = express()

app.get('/', (req, res) => {
  res.send('Hello World')
})

app.listen(3000)
```

首先，请遵循我们关于安装和创建第一个应用程序的详细指南。

<x-cards>
  <x-card data-title="安装" data-icon="lucide:download" data-href="/getting-started/installation">
    关于如何设置环境并将 Express 安装到新的或现有的 Node.js 项目中的分步说明。
  </x-card>
  <x-card data-title="快速入门" data-icon="lucide:rocket" data-href="/getting-started/quick-start">
    构建您的第一个“Hello World”应用程序，或使用应用程序生成器快速搭建一个完整的项目结构。
  </x-card>
</x-cards>

待基本应用程序运行后，您就可以开始探索 Express 的核心概念了。接下来，一个很好的步骤是深入研究 [API 参考](./api-reference.md)，以了解构成所有 Express 应用程序基础的应用程序、请求、响应和路由器对象。