# 提供静态文件服务

要提供图片、CSS 文件和 JavaScript 文件等静态文件，请在 Express 中使用 `express.static` 内置中间件函数。该函数基于 [serve-static](https://github.com/expressjs/serve-static)，提供了一种向用户提供静态资源的简单方法。

## 基本用法

函数签名为 `express.static(root, [options])`。

`root` 参数指定提供静态资源的根目录。例如，如果你将图片、CSS 和 JavaScript 文件保存在名为 `public` 的目录中，可以像这样使用 `express.static`：

```javascript app.js icon=logos:javascript
import express from 'express';

const app = express();

app.use(express.static('public'));

app.listen(3000, () => {
  console.log('App listening on port 3000');
});
```

现在，你就可以加载 `public` 目录中的文件了。例如，如果 `public/images/logo.png` 处有一个文件，你可以通过 `http://localhost:3000/images/logo.png` 访问它。

### 完整示例

我们来创建一个简单的项目来演示这一点。假设你的项目具有以下文件结构：

```bash File Structure icon=mdi:folder-outline
. 
├── app.js
└── public
    ├── index.html
    └── css
        └── style.css
```

1.  **创建服务器文件：**

    ```javascript app.js icon=logos:javascript
    import express from 'express';
    import path from 'path';
    import { fileURLToPath } from 'url';

    // 在 ES 模块中使用 __dirname
    const __filename = fileURLToPath(import.meta.url);
    const __dirname = path.dirname(__filename);

    const app = express();

    // 从 'public' 目录提供静态文件服务
    app.use(express.static(path.join(__dirname, 'public')));

    app.listen(3000, () => {
      console.log('App listening on port 3000 at http://localhost:3000');
    });
    ```

2.  **创建静态资源：**

    ```html public/index.html icon=logos:html-5
    <!DOCTYPE html>
    <html>
    <head>
      <title>Static Files</title>
      <link rel="stylesheet" type="text/css" href="/css/style.css">
    </head>
    <body>
      <h1>Hello from a Static HTML file!</h1>
    </body>
    </html>
    ```

    ```css public/css/style.css icon=logos:css-3
    body {
      font-family: sans-serif;
      background-color: #f0f0f0;
      color: #333;
    }
    h1 {
      color: #005a9c;
    }
    ```

3.  **运行应用程序并查看输出。** 当你访问 `http://localhost:3000` 时，`index.html` 文件将被自动提供，并且它将正确加载 `style.css`。

## 使用虚拟路径前缀

要创建虚拟路径前缀（即 URL 中的路径在文件系统中不存在），请为静态目录指定一个挂载路径，如下所示：

```javascript app.js icon=logos:javascript
app.use('/static', express.static('public'));
```

现在，你可以从 `/static` 路径前缀加载 `public` 目录中的文件。

例如，你可以通过访问 `http://localhost:3000/static/images/logo.png` 来访问 `public/images/logo.png` 处的文件。

## 最佳实践：使用绝对路径

强烈建议为你提供服务的目录使用绝对路径。这可以防止因从不同目录启动应用程序而可能出现的问题。你可以为此使用 `path` 模块和 `__dirname` 全局变量：

```javascript app.js icon=logos:javascript
import path from 'path';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// ...

app.use('/static', express.static(path.join(__dirname, 'public')));
```

这种方法可以确保无论你在何处启动进程，你的应用程序都能找到 `public` 目录。

---

现在你已经了解了如何提供静态文件，可能想了解更多关于创建自己的中间件的知识。请继续阅读 [编写中间件](./guides-writing-middleware.md) 指南以了解更多信息。