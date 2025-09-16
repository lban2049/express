# 路由

路由是指应用程序的端点 (URI) 如何响应客户端请求。本指南深入介绍了如何定义路由、处理路由参数以及使用 Express `Router` 创建模块化且可维护的路由处理程序。

有关中间件（一个与路由密切相关的概念）的一般概述，请参阅 [编写中间件](./guides-middleware.md) 指南。

## 基本路由

路由是使用 Express `app` 对象上与 HTTP 方法相对应的方法来定义的。基本结构是：

`app.METHOD(PATH, HANDLER)`

其中：
- `app` 是 Express 的一个实例。
- `METHOD` 是小写的 HTTP 请求方法（例如 `get`、`post`、`put`）。
- `PATH` 是服务器上的路径。
- `HANDLER` 是在路由匹配时执行的函数。

以下是一些简单的示例：

```javascript Basic Routing Example icon=logos:javascript
const express = require('express');
const app = express();

// 在主页上响应 'Hello World!'
app.get('/', (req, res) => {
  res.send('Hello World!');
});

// 处理对根路由的 POST 请求
app.post('/', (req, res) => {
  res.send('收到一个 POST 请求');
});

// 处理对 /user 路由的 PUT 请求
app.put('/user', (req, res) => {
  res.send('在 /user 收到一个 PUT 请求');
});

// 处理对 /user 路由的 DELETE 请求
app.delete('/user', (req, res) => {
  res.send('在 /user 收到一个 DELETE 请求');
});
```

## 路由路径

路由路径与请求方法相结合，定义了可以发出请求的端点。路由路径可以是字符串、字符串模式或正则表达式。

以下是一些基于字符串模式的路由路径示例：

此路由路径将匹配对 `/users/:userId/books/:bookId` 的请求。

```javascript Route with Parameters icon=logos:javascript
app.get('/users/:userId/books/:bookId', (req, res) => {
  // 通过 req.params 对象访问参数
  res.send(req.params);
});
```
如果你向 `/users/34/books/8989` 发出请求，`req.params` 将是 `{"userId":"34","bookId":"8989"}`。

## 路由处理程序

你可以提供多个行为类似于中间件的回调函数来处理一个请求。唯一的例外是，这些回调函数可以调用 `next('route')` 来绕过剩余的路由回调函数。你可以使用此机制对路由施加前置条件，然后在没有理由继续执行当前路由时将控制权传递给后续路由。

```javascript Multiple Route Handlers icon=logos:javascript
app.get('/example/b', (req, res, next) => {
  console.log('响应将由下一个函数发送...');
  next();
}, (req, res) => {
  res.send('来自 B 的问候！');
});
```

## app.route() 方法

你可以使用 `app.route()` 为一个路由路径创建可链接的路由处理程序。由于路径是在单个位置指定的，因此创建模块化路由很有帮助，同时也能减少冗余和拼写错误。

以下是使用 `app.route()` 定义的链式路由处理程序的示例：

```javascript Chained Routes with app.route() icon=logos:javascript
app.route('/book')
  .get((req, res) => {
    res.send('获取一本随机书籍');
  })
  .post((req, res) => {
    res.send('添加一本书籍');
  })
  .put((req, res) => {
    res.send('更新这本书籍');
  });
```

## 使用 express.Router 实现模块化路由

`express.Router` 类可用于创建模块化的、可挂载的路由处理程序。一个 `Router` 实例是一个完整的中间件和路由系统；因此，它通常被称为“迷你应用程序”。

以下示例将路由器创建为一个模块，在其中加载一个中间件函数，定义一些路由，然后将路由器模块挂载到主应用程序的路径上。

在应用程序目录中创建一个名为 `birds.js` 的路由器文件，内容如下：

```javascript birds.js icon=mdi:bird
const express = require('express');
const router = express.Router();

// 特定于此路由器的中间件
router.use((req, res, next) => {
  console.log('时间: ', Date.now());
  next();
});

// 定义主页路由
router.get('/', (req, res) => {
  res.send('鸟类主页');
});

// 定义关于路由
router.get('/about', (req, res) => {
  res.send('关于鸟类');
});

module.exports = router;
```

然后，在主应用程序中加载路由器模块：

```javascript Main Application File icon=logos:javascript
const express = require('express');
const app = express();
const birds = require('./birds');

// 将路由器挂载到 /birds 路径
app.use('/birds', birds);

app.listen(3000, () => {
  console.log('服务器正在端口 3000 上运行');
});
```

现在，该应用程序将能够处理对 `/birds` 和 `/birds/about` 的请求，并将调用特定于该路由器的 `timeLog` 中间件函数。

## app.param()

`app.param(name, callback)` 函数用于在路由中存在特定路由参数时触发回调函数。这允许你运行预处理逻辑，例如验证参数或从数据库加载用户数据。

```javascript app.param() Example icon=logos:javascript
app.param('userId', (req, res, next, id) => {
  // 在实际应用中，你会从数据库中获取用户数据
  // 并将其附加到请求对象上。
  req.user = {
    id: id,
    name: '示例用户'
  };
  console.log(`已为 userId 加载用户数据: ${id}`);
  next();
});

app.get('/user/:userId', (req, res) => {
  // 用户数据现在可以在 req.user 上获取
  res.send(`你好，${req.user.name}!`);
});
```
当向 `/user/123` 发出请求时，`app.param` 回调将首先执行，在控制台打印“已为 userId 加载用户数据: 123”。然后，路由处理程序将执行，发送“你好，示例用户!”作为响应。

---

现在你已经了解了如何定义路由，下一步是学习处理请求的函数。继续阅读 [编写中间件](./guides-middleware.md) 指南以了解更多信息。