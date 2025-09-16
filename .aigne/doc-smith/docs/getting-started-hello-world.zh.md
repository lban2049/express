# 你好，世界

本示例是使用 Express 创建应用程序的最简单方法。它演示了 Express 应用程序的基本结构，并验证了您的环境是否已正确设置。

在开始之前，请确保您已按照我们[安装指南](./getting-started-installation.md)中的步骤安装 Node.js 和 Express。

### 代码

首先，我们来创建一个文件来存放我们的应用程序代码。创建一个名为 `app.js` 的新文件，并添加以下代码：

```javascript app.js icon=logos:javascript
import express from 'express'

const app = express()
const port = 3000

app.get('/', (req, res) => {
  res.send('Hello World!')
})

app.listen(port, () => {
  console.log(`Example app listening at http://localhost:${port}`)
})
```

### 运行应用程序

要运行该应用程序，请按照以下步骤操作：

1.  将以上代码保存在一个名为 `app.js` 的文件中。
2.  打开您的终端，并导航到您保存文件的目录。
3.  使用以下命令运行应用程序：

    ```bash
    node app.js
    ```

4.  您将在终端中看到以下消息，表明您的服务器正在运行：

    ```
    Example app listening at http://localhost:3000
    ```

### 查看输出

现在您的服务器正在运行，请打开 Web 浏览器并访问 [http://localhost:3000](http://localhost:3000)。您应该会看到一个显示文本“Hello World!”的页面。

### 代码解析

我们来分解一下代码，以了解每个部分的作用：

-   **`import express from 'express'`**：此行代码导入 Express 框架模块，使其功能在您的文件中可用。
-   **`const app = express()`**：这会创建一个 Express 应用程序的实例。`app` 对象拥有用于路由 HTTP 请求、配置中间件、渲染 HTML 视图等多种方法。
-   **`const port = 3000`**：这定义了服务器将监听传入请求的端口号。
-   **`app.get('/', (req, res) => { ... })`**：这定义了一个路由处理器。它告诉应用程序响应针对根 URL（`/`）的 HTTP GET 请求。
    -   `req`（请求）和 `res`（响应）是回调函数的两个参数。`req` 是一个包含有关传入 HTTP 请求信息的对象，而 `res` 是一个用于向客户端发回响应的对象。
-   **`res.send('Hello World!')`**：这在路由处理器的回调函数内部。它将字符串 "Hello World!" 作为响应主体发送给发出请求的客户端。
-   **`app.listen(port, () => { ... })`**：此方法启动服务器。它告诉 `app` 在指定的 `port` 上监听连接。一旦服务器成功启动，回调函数就会被执行。

### 后续步骤

恭喜，您已经创建并运行了您的第一个 Express 应用程序！现在您已经了解了基础知识，可以继续阅读[应用程序生成器](./getting-started-generator.md)指南，学习如何构建一个更完整的应用程序结构。