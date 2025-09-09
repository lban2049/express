# 安装

本指南提供了在 Node.js 项目中安装 Express 的分步说明。Express 是一个可通过 npm 注册表（Node.js 的标准包管理器）获取的模块。

## 前提条件

在安装 Express 之前，您需要在系统上安装 Node.js 和 npm (Node Package Manager)。

- **Node.js**：Express 需要 **Node.js 18 或更高版本**。您可以从 [Node.js 官方网站](https://nodejs.org/en/download/)下载并安装。

您可以在终端中运行以下命令，检查是否已安装 Node.js 和 npm：

```bash 检查 Node.js 和 npm 版本
node -v
npm -v
```

## 安装步骤

请按照以下步骤将 Express 添加到您的项目中。

### 步骤 1：初始化项目

如果您要开始一个新项目，请先为其创建一个目录并进入该目录。然后，运行 `npm init` 命令来初始化一个 Node.js 项目。该命令会创建一个 `package.json` 文件，用于管理项目的依赖项和其他元数据。

```bash 初始化 Node.js 项目 icon=mdi:folder-open
mkdir my-express-app
cd my-express-app
npm init -y
```

`-y` 标志表示接受 `package.json` 文件的默认设置。

### 步骤 2：安装 Express

现在，您可以使用 `npm install` 命令安装 Express。该命令会下载 Express 包并将其作为依赖项添加到 `package.json` 文件中。

```bash 安装 Express icon=logos:npm-icon
npm install express
```

命令完成后，您将在 `package.json` 文件的 `dependencies` 部分看到 Express，同时项目中会创建一个 `node_modules` 目录，其中包含 Express 包及其依赖项。

## 后续步骤

成功安装 Express 后，您就可以开始构建您的第一个 Web 应用程序了。请继续阅读[快速入门](./getting-started-quick-start.md)指南，创建一个简单的“Hello World”服务器。