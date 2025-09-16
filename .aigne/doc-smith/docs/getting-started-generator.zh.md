# 应用程序生成器

为了快速上手，你可以使用 `express-generator` 工具快速创建一个基本的应用程序骨架。这是一种无需从头编写样板代码即可搭建并运行标准项目结构的绝佳方式。

请按照以下步骤生成、安装并运行一个新的 Express 应用程序。

### 1. 安装生成器

首先，使用 `npm` 安装该可执行命令行工具。`-g` 标志会全局安装该软件包，使 `express` 命令在你的终端中可用。

```bash Install Generator icon=logos:npm
npm install -g express-generator@4
```

注意：生成器的主版本号应与你计划使用的 Express 主版本号相匹配。

### 2. 创建应用程序

安装生成器后，你就可以创建一个新的应用程序。以下命令将在一个名为 `my-express-app` 的目录中生成一个新的 Express 项目，然后进入该目录。

```bash Create App icon=mdi:folder-plus-outline
express my-express-app && cd my-express-app
```

该命令会创建一个具有标准结构的新目录，其中包括 `app.js` 文件、`routes` 和 `views` 目录以及 `package.json` 文件。

### 3. 安装依赖

生成的 `package.json` 文件包含了新应用程序运行所需的所有依赖项。使用 `npm install` 命令来安装它们。

```bash Install Dependencies icon=logos:npm
npm install
```

### 4. 启动服务器

你的应用程序现在已准备就绪。生成的 `package.json` 文件中包含一个便捷的 `start` 脚本，用于运行服务器。

```bash Start Server icon=lucide:play
npm start
```

### 5. 查看你的应用程序

打开你的网络浏览器并访问以下地址，即可看到你新创建的 Express 应用程序正在运行：

[http://localhost:3000](http://localhost:3000)

## 后续步骤

现在你已经拥有一个功能齐全、通过脚手架搭建的 Express 应用程序。接下来，一个很好的步骤是探索如何定义应用程序的 URL 并处理传入的请求。请在 [路由指南](./guides-routing.md) 中了解更多信息。