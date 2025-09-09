# 快速入门

本指南将向你展示启动并运行 Express 应用程序的最快方法。我们将介绍一个基本的“Hello World”示例，以及如何使用应用程序生成器以获得更结构化的开端。

在开始之前，请确保已安装 Node.js 和 npm。有关详细说明，请参阅我们的[安装指南](./getting-started-installation.md)。

## Hello World

开始使用 Express 最直接的方法是创建一个最小化的“Hello World”应用程序。这将帮助你理解 Express 应用的基本结构。

1.  **创建项目目录**

    首先，为你的项目创建一个新目录并进入该目录。然后，使用 `-y` 标志初始化一个 `package.json` 文件，以接受所有默认设置。

    ```bash 创建并初始化项目
    mkdir my-express-app
    cd my-express-app
    npm init -y
    ```

2.  **安装 Express**

    在项目中将 Express 安装为依赖项。

    ```bash 安装 Express icon=logos:npm
    npm install express
    ```

3.  **创建应用程序文件**

    创建一个名为 `app.js` 的文件并添加以下代码。这段代码会启动一个服务器，为主页定义一条路由，并在 3000 端口上监听连接。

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

4.  **运行应用程序**

    使用 Node.js 执行该应用程序。

    ```bash 运行应用
    node app.js
    ```

    你将在控制台中看到 `Example app listening at http://localhost:3000` 这条消息。打开你的网络浏览器并访问该地址，即可看到“Hello World!”的输出。

## 应用程序生成器

如果需要一个更稳健的起点，你可以使用 Express 应用程序生成器工具。它能快速创建一个包含标准结构、路由和视图模板的应用程序骨架。

1.  **安装生成器**

    该生成器的主版本与 Express 的主版本相匹配。使用 npm 进行全局安装，以便你可以在任何地方使用 `express` 命令。

    ```bash 全局安装生成器 icon=logos:npm
    npm install -g express-generator@4
    ```

2.  **创建应用程序**

    在你选择的目录中生成一个新项目。该命令会创建一个名为 `my-structured-app` 的新目录，其中包含生成的项目文件。

    ```bash 创建应用
    express my-structured-app
    ```

3.  **安装依赖项**

    进入新创建的目录，并安装 `package.json` 中列出的所需依赖项。

    ```bash 安装依赖项
    cd my-structured-app
    npm install
    ```

4.  **启动服务器**

    使用 `npm start` 命令运行应用程序，该命令是在生成的 `package.json` 中定义的脚本。

    ```bash 启动服务器
    npm start
    ```

    现在，你可以在浏览器中访问 `http://localhost:3000` 来查看默认网站。

## 后续步骤

恭喜！你已成功创建并运行了你的第一个 Express 应用程序。现在你已经有了基本设置，可以开始探索更高级的主题。

我们建议你深入阅读我们的[指南](./guides.md)，以了解[路由](./guides-routing.md)和[编写中间件](./guides-writing-middleware.md)等核心概念。