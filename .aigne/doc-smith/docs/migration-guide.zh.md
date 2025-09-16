# 迁移指南

本指南提供了详细的说明，帮助你在 Express 应用的主版本之间进行迁移。它重点介绍了重大变更、已弃用的功能以及重要的更新，以确保平稳过渡。

## 迁移到 Express 5

Express 5 是最新的主版本，带来了显著的改进，包括代码库的现代化、移除已弃用的功能以及性能和安全性的增强。有关完整的变更列表，强烈建议阅读官方的 [v5 迁移指南](https://expressjs.com/en/guide/migrating-5)。

### v5 中的主要重大变更

| 功能 | 变更描述 |
|---|---|
| `res.status()` | 现在只接受 100 到 999 之间的整数状态码。非整数输入将抛出 `TypeError`，超出范围的数字将抛出 `RangeError`。 |
| `res.redirect('back')` | `res.redirect()` 和 `res.location()` 不再支持 `'back'` 这个魔法字符串。现在必须显式使用 `req.get('Referrer') || '/'`。 |
| 默认查询解析器 | 默认的“查询解析器”设置已更改为 `'simple'`。 |
| `router` 模块 | 路由系统已更新，增加了新的参数修饰符（`?`、`*`、`+`），并对路由中的正则表达式采用了更严格的规则。 |
| `req.body` | 如果没有要解析的主体，`req.body` 默认不再初始化为 `{}`。 |
| `urlencoded` 解析器 | `urlencoded` 解析器的 `extended` 选项现在默认为 `false`。 |
| `res.clearCookie` | 用户提供的 `maxAge` 和 `expires` 选项现在将被忽略。`res.clearCookie` 将始终设置一个过期日期在过去的 cookie。 |

### 移除和弃用

在版本 4 中已弃用的几个方法和签名已在版本 5 中被移除。

- **移除的方法**：
  - `app.del()`：请改用 `app.delete()`。
  - `req.param()`：请直接使用 `req.params`、`req.body` 或 `req.query`。
  - `res.sendfile()`：请改用 `res.sendFile()`。

- **移除的签名**：
  - `res.send(status, body)`：请改用 `res.status(status).send(body)`。
  - `res.json(status, obj)`：请改用 `res.status(status).json(obj)`。
  - `res.jsonp(status, obj)`：请改用 `res.status(status).jsonp(obj)`。

### 新功能

- **Promise 支持**：路由器现在对返回被拒绝的 Promise 的路由处理程序提供了基本支持。
- **`res.send()` 改进**：增加了对 `Uint8Array` 的支持。
- **`res.sendFile()` 改进**：增加了对 `ETag` 选项的支持。

---

## 从 Express 3 迁移到 Express 4

Express 4 是一个重要的版本，它从核心框架中移除了所有捆绑的中间件。这一变化使 Express 更快、更模块化、更灵活。如果你是从 3.x 版本升级，你需要手动添加应用所需的中间件。

### 核心变更

1.  **中间件解耦**：所有内置中间件（除了 `express.static`）都已被移除。你现在必须将它们作为单独的包安装，并在应用中引入。
2.  **移除 `app.router`**：`app.router` 对象已被移除。路由器现在是一个隐式中间件，在你首次定义路由时添加。
3.  **移除 `app.configure()`**：此方法已被移除。你可以使用简单的 `if` 语句或其他控制流来为不同环境配置你的应用。
4.  **`req.params`**：现在是一个对象，而不是数组。
5.  **`res.locals`**：不再是一个函数，而是一个普通的 JavaScript 对象。

### 升级你的应用

以下是一个如何更新应用的概念性示例：

**之前 (Express 3)：**
```javascript Express 3 Example
var express = require('express');
var app = express();

app.configure(function() {
  app.use(express.bodyParser());
  app.use(express.cookieParser('your secret'));
  app.use(app.router);
});

app.get('/', function(req, res) {
  res.send('Hello World');
});
```

**之后 (Express 4)：**

你首先需要安装所需的中间件：
```bash
npm install body-parser cookie-parser
```

然后，更新你的应用代码：
```javascript Express 4 Example icon=logos:javascript
var express = require('express');
var bodyParser = require('body-parser');
var cookieParser = require('cookie-parser');

var app = express();

app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false }));
app.use(cookieParser('your secret'));

app.get('/', function(req, res) {
  res.send('Hello World');
});
```

---

## 从 Express 2 迁移到 Express 3

Express 3 引入了一个更清晰、更强大的 API，专注于提供更好的视图和内容协商支持。

### 主要变更

| 功能 | 变更描述 |
|---|---|
| `app.locals` | 替换了 `app.helpers()` 和 `app.dynamicHelpers()`。`app.locals` 是一个对象，用于向应用渲染的所有视图公开数据。 |
| `res.locals` | 一个用于向视图公开请求级别数据的新对象。 |
| 视图引擎 | `app.register()` 被 `app.engine()` 替代，用于注册模板引擎。 |
| `res.set()` | 一个设置响应头的新方法，别名为 `res.header()`。 |
| `req.ip` | 一个获取请求 IP 地址的新属性，它会遵循 `trust proxy` 设置。 |
| `req.protocol` | 一个用于确定请求协议（`http` 或 `https`）的新属性。 |
| `res.redirect()` | 现在支持相对路径。 |

有关特定版本的更详细信息，请参阅项目仓库中完整的 `History.md` 文件。