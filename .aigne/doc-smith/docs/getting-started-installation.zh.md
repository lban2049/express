# 安装

欢迎使用 Express！安装该框架的过程非常简单。作为一个 [Node.js](https://nodejs.org/en/) 模块，Express 通过 [npm 注册表](https://www.npmjs.com/)进行管理。本指南将引导你完成在开发环境中进行设置的必要步骤。

## 前提条件

在安装 Express 之前，你的系统上必须安装 Node.js 和 npm (Node 包管理器)。

<x-card data-title="Node.js 版本要求" data-icon="lucide:milestone">
Express 需要 **Node.js 18 或更高版本**。如果你尚未安装，请从 [Node.js 官网下载并安装最新版本](https://nodejs.org/en/download/)。Node 包管理器 (npm) 包含在每个 Node.js 安装包中。
</x-card>

你可以通过在终端中运行以下命令来验证已安装的版本：

```bash 检查 Node.js 和 npm 版本 icon=mdi:nodejs
node -v
npm -v
```

## 安装步骤

完成前提条件的准备后，你就可以开始将 Express 安装到你的项目中。

### 1. 初始化你的项目

如果你要开始一个新项目，请先为其创建一个目录并进入该目录。然后，初始化一个新的 Node.js 项目以创建一个 `package.json` 文件。该文件将用于管理你项目的依赖项和脚本。

```bash 初始化一个新项目 icon=mdi:folder-outline
mkdir my-express-app
cd my-express-app
npm init -y
```

`-y` 标志会自动接受默认设置，非常适合快速入门。

### 2. 安装 Express

现在，使用 `npm install` 命令将 Express 添加到你的项目中。这会将该包下载到 `node_modules` 目录中，并将其作为依赖项列在你的 `package.json` 文件中。

```bash 安装 Express icon=mdi:npm
npm install express
```

命令完成后，你可以检查 `package.json` 文件。你应该会看到 `express` 列在 `dependencies` 部分下。

## 后续步骤

恭喜，你已成功安装 Express！现在你可以开始创建你的第一个 Web 服务器了。

继续阅读下一节，构建一个简单的“[Hello World](./getting-started-hello-world.md)”应用程序。