# 使用模板引擎

模板引擎使你能够在应用程序中使用静态模板文件。在运行时，模板引擎会将模板文件中的变量替换为实际值，并将模板转换为发送给客户端的 HTML 文件。这种方法使得设计 HTML 页面变得更加容易。

Express 支持许多流行的模板引擎，本指南将引导你完成将它们集成到应用程序中的过程。

## 配置

要渲染模板文件，你需要设置以下应用程序设置：

*   `views`：模板文件所在的目录。例如：`app.set('views', './views')`。此设置默认为应用程序根目录中的 `views` 目录。
*   `view engine`：要使用的默认模板引擎。例如：`app.set('view engine', 'pug')`。无需指定引擎的文件扩展名。

在生产环境中，还建议启用 `view cache`，该设置在生产模式下默认开启。此设置会缓存模板，防止在每次请求时重新解析，从而提高性能。

```javascript app.js icon=logos:javascript
// 在生产环境中，视图缓存默认开启。
if (process.env.NODE_ENV === 'production') {
  app.enable('view cache');
}
```

## 集成模板引擎

以下是集成模板引擎的分步指南。我们将以 EJS 为例。

### 第 1 步：安装引擎

首先，你需要使用 npm 安装该引擎的包。

```bash Terminal icon=lucide:terminal
npm install ejs
```

### 第 2 步：配置 Express

接下来，配置 Express 以使用你选择的模板引擎。你需要设置 `views` 目录和 `view engine`。

```javascript app.js icon=logos:express
const express = require('express');
const path = require('path');
const app = express();

// 1. 设置视图目录
app.set('views', path.join(__dirname, 'views'));

// 2. 将视图引擎设置为 ejs
app.set('view engine', 'ejs');

app.get('/', (req, res) => {
  // 渲染视图
});

app.listen(3000, () => console.log('服务器已在 3000 端口启动'));
```

### 第 3 步：创建模板文件

现在，在你的 `views` 目录中创建一个模板文件。在本例中，创建 `views/index.ejs`。

```html views/index.ejs icon=lucide:file-code
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title><%= title %></title>
</head>
<body>
  <h1><%= message %></h1>
  <p>Welcome to our page!</p>
</body>
</html>
```

注意 `<%= ... %>` 标签。这些是用于输出变量值的 EJS 标签。

### 第 4 步：渲染视图

最后，在路由中使用 `res.render()` 方法来渲染你的模板。第一个参数是视图文件的名称（不带扩展名），第二个参数是包含要传递给模板的数据的对象。

```javascript app.js icon=logos:express
// ... (之前的设置)

app.get('/', (req, res) => {
  const data = {
    title: 'My Awesome Page',
    message: 'Hello from Express!'
  };
  
  res.render('index', data);
});

// ... (监听调用)
```

当你访问根 URL（`/`）时，Express 将渲染 `index.ejs` 模板，用数据对象中的值替换 `title` 和 `message`，并将生成的 HTML 发送给浏览器。

## 使用 `app.engine()` 自定义引擎注册

按照惯例，Express 会自动 `require` 在 `app.set('view engine', ...)` 中指定的引擎。例如，将视图引擎设置为 'ejs' 等同于 `app.engine('ejs', require('ejs').__express)`。

但是，你可能希望对特定引擎使用不同的文件扩展名，例如 `.html`。你可以使用 `app.engine(ext, callback)` 方法来实现这一点。该方法允许你将任何文件扩展名映射到模板引擎。

例如，要将 `.html` 扩展名映射到 EJS 引擎：

```javascript app.js icon=logos:express
const express = require('express');
const app = express();

// 将 ejs 注册为 .html 文件的引擎
app.engine('html', require('ejs').renderFile);

// 将视图引擎设置为 html
app.set('view engine', 'html');
app.set('views', __dirname + '/views');

app.get('/', (req, res) => {
  // 现在 Express 将在 views 目录中查找 'index.html'
  res.render('index', { title: 'HTML with EJS' });
});
```

一些模板引擎不遵循 Express 所期望的 `(path, options, callback)` 签名。[Consolidate.js](https://github.com/ladjs/consolidate) 库为众多流行的 Node.js 模板引擎提供了一个标准化的接口，使它们能够与 Express 无缝兼容。

---

既然你已经了解了如何渲染动态内容，你可能想学习如何提供 CSS 和客户端 JavaScript 等静态资源。请继续阅读[提供静态文件](./guides-serving-static-files.md)指南以了解更多信息。