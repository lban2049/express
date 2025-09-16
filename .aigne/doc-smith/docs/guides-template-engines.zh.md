# 使用模板引擎

模板引擎允许你在应用程序中使用静态模板文件。在运行时，模板引擎会用实际值替换模板文件中的变量，并将模板转换为发送给客户端的 HTML 文件。这种方法让设计 HTML 页面变得更加容易。

Express 支持许多流行的模板引擎。在本指南中，我们将以 EJS 为例进行说明。

## 设置模板引擎

要渲染模板文件，你需要配置一些应用程序设置。其中最重要的是 `views`（模板文件所在的目录）和 `view engine`（要使用的模板引擎）。

以下是如何将 EJS 设置为视图引擎的方法：

1.  **安装引擎：**

    ```bash Terminal icon=lucide:terminal
    npm install ejs --save
    ```

2.  **配置 Express 设置：**

    在你的应用程序中设置 `views` 目录和 `view engine`。如果你的模板文件位于名为 `views` 的目录中，可以像这样进行设置：

    ```javascript app.js icon=logos:javascript
    const express = require('express');
    const path = require('node:path');
    const app = express();
    
    // 设置模板文件所在的目录
    app.set('views', path.join(__dirname, 'views'));
    
    // 将视图引擎设置为 ejs
    app.set('view engine', 'ejs');
    
    app.get('/', (req, res) => {
      res.render('index', { title: 'Hey', message: 'Hello there!' });
    });
    
    app.listen(3000, () => console.log('服务器已在端口 3000 上启动'));
    ```

3.  **创建模板文件：**

    现在，在 `views` 目录下创建一个名为 `index.ejs` 的 EJS 模板文件：

    ```html views/index.ejs icon=vscode-icons:file-type-ejs
    <!DOCTYPE html>
    <html>
      <head>
        <title><%= title %></title>
      </head>
      <body>
        <h1><%= message %></h1>
      </body>
    </html>
    ```

当你运行应用程序并访问根 URL 时，Express 将渲染 `index.ejs`，用 `res.render()` 调用中提供的值替换局部变量 `title` 和 `message`。最终生成的 HTML 将被发送到浏览器。

## 工作原理：`app.engine()`

在内部，Express 需要知道对给定的文件扩展名应该调用哪个函数。这由 `app.engine(ext, callback)` 方法处理。

当你设置 `view engine` 却未为文件扩展名指定引擎时，Express 会自动加载该引擎并使用其 `__express` 属性。例如，当你尝试渲染一个 `.ejs` 文件时，Express 内部会执行以下操作：

```javascript Internal Express Logic
app.engine('ejs', require('ejs').__express);
```

许多流行的模板引擎都遵循这一约定。

### 使用不同的文件扩展名

如果你想为特定的模板引擎使用不同的文件扩展名（例如 `.html`），该怎么办？你可以使用 `app.engine()` 将该扩展名映射到引擎的渲染函数。

例如，要对扩展名为 `.html` 的文件使用 EJS，可以这样做：

```javascript app.js icon=logos:javascript
const ejs = require('ejs');

// 将 EJS 模板引擎映射到 '.html' 文件
app.engine('html', ejs.renderFile);

// 将视图引擎设置为 'html'
app.set('view engine', 'html');
```

在这种情况下，EJS 提供了一个 `renderFile(path, options, callback)` 方法，其函数签名符合 Express 的要求。完成此设置后，你就可以使用 `res.render()` 渲染 `.html` 文件了。

对于不遵循 `.__express` 约定或具有不同函数签名的引擎，[Consolidate.js](https://github.com/tj/consolidate.js) 库是一个常用的解决方案。它为各种 Node.js 模板引擎提供了标准接口，使它们能够与 Express 无缝协作。

## 视图缓存

Express 提供了一个用于缓存视图模板的设置，这可以通过避免重复的文件系统查找和模板编译来提高生产环境下的性能。

你可以通过以下方式启用它：

```javascript
app.enable('view cache');
```

默认情况下，当你的应用程序在生产环境中运行时（即 `NODE_ENV` 设置为 `'production'`），视图缓存会自动启用。在开发环境中，该功能是禁用的，以确保你总能看到模板的最新版本，而无需重启服务器。

---

现在你已经了解了如何使用模板引擎渲染动态内容，可以开始构建更复杂的网页。要了解更多关于如何组织应用程序端点的信息，请继续阅读 [路由](./guides-routing.md) 指南。