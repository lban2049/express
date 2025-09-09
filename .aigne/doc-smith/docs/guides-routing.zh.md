# 路由

路由是指应用程序的端点（URI）如何响应客户端请求。它是 Express 用来确定如何处理对特定 URL 和 HTTP 方法的请求的机制。本指南将深入探讨路由，内容涵盖从基本路由定义到使用模块化 `Router` 的高级技术。

有关 `Router` 对象的详细信息，请参阅 [Router API 参考](./api-reference-router.md)。

## 基本路由

路由定义采用以下结构：

```javascript
app.METHOD(PATH, HANDLER)
```

其中：
- `app` 是 `express` 的一个实例。
- `METHOD` 是一个 HTTP 请求方法，小写形式（例如 `get`、`post`、`put`）。
- `PATH` 是服务器上的一个路径（一个 URI）。
- `HANDLER` 是在路由匹配时执行的函数。它通常被称为回调函数，并接收 `request` 和 `response` 对象作为参数。

以下是两个简单的示例：

在主页上响应 `Hello World!`：
```javascript app.js icon=logos:javascript
const express = require('express');
const app = express();
const port = 3000;

// 响应对根路由 (/) 的 GET 请求
app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => {
  console.log(`示例应用正在监听 http://localhost:${port}`);
});
```

响应对 `/` 路由的 `POST` 请求：
```javascript app.js icon=logos:javascript
app.post('/', (req, res) => {
  res.send('收到一个 POST 请求');
});
```

## 路由方法

Express 支持所有标准的 HTTP 请求方法。你可以在 Express 使用的 `methods` 模块中找到完整列表。最常用的方法是 `get`、`post`、`put`、`delete`、`patch` 和 `options`。

还有一个特殊的路由方法 `app.all()`，它并非派生自任何 HTTP 方法。此方法用于在某个路径上为所有请求方法加载中间件函数。

例如，对于发往 `/secret` 的请求，无论使用 GET、POST、PUT、DELETE 还是任何其他受支持的 HTTP 请求方法，下面的处理程序都将被执行。

```javascript app.js icon=logos:javascript
app.all('/secret', (req, res, next) => {
  console.log('正在访问秘密部分 ...');
  next(); // 将控制权传递给下一个处理程序
});
```

## 路由路径

路由路径与请求方法相结合，定义了可以发起请求的端点。路由路径可以是字符串、字符串模式或正则表达式。

字符 `?`、`+`、`*` 和 `()` 是它们在正则表达式中对应功能的子集。

以下是一些基于字符串的路由路径示例：

```javascript Route path examples icon=logos:javascript
// 这将匹配对根路由 / 的请求
app.get('/', (req, res) => {
  res.send('root');
});

// 这将匹配对 /about 的请求
app.get('/about', (req, res) => {
  res.send('about');
});

// 这将匹配对 /random.text 的请求
app.get('/random.text', (req, res) => {
  res.send('random.text');
});
```

以下是一些基于字符串模式的路由路径示例：

```javascript String pattern examples icon=logos:javascript
// 这将匹配 acd 和 abcd
app.get('/ab?cd', (req, res) => {
  res.send('ab?cd');
});

// 这将匹配 abcd、abbcd、abbbcd 等
app.get('/ab+cd', (req, res) => {
  res.send('ab+cd');
});

// 这将匹配 abcd、abxcd、abRANDOMcd、ab123cd 等
app.get('/ab*cd', (req, res) => {
  res.send('ab*cd');
});

// 这将匹配 /abe 和 /abcde
app.get('/ab(cd)?e', (req, res) => {
  res.send('ab(cd)?e');
});
```

基于正则表达式的路由路径示例：

```javascript Regex examples icon=logos:javascript
// 这将匹配任何包含“a”的字符串
app.get(/a/, (req, res) => {
  res.send('/a/');
});

// 这将匹配 butterfly 和 dragonfly，但不会匹配 butterflyman、dragonflyman 等
app.get(/.*fly$/, (req, res) => {
  res.send('/.*fly$/');
});
```

## 路由参数

路由参数是命名的 URL 段，用于捕获在 URL 中特定位置上指定的值。捕获的值会填充到 `req.params` 对象中，其中路径中指定的路由参数名称作为键。

```
路由路径: /users/:userId/books/:bookId
请求 URL: http://localhost:3000/users/34/books/8989
req.params: { "userId": "34", "bookId": "8989" }
```

要定义带有路由参数的路由，只需在路由路径中指定路由参数，如下所示。

```javascript Route parameter example icon=logos:javascript
app.get('/users/:userId/books/:bookId', (req, res) => {
  res.send(req.params);
});
```

### `app.param()`

`app.param()` 方法允许你定义回调函数，当路由中存在特定参数时这些回调函数会被触发。这对于在主路由处理程序执行之前验证参数或加载与参数相关的数据非常有用。

```javascript app.param() example icon=logos:javascript
// 当 'userId' 是路由参数时，将调用此函数
app.param('userId', (req, res, next, id) => {
  // 例如，从数据库中获取用户详细信息
  console.log(`正在获取用户 ${id} 的详细信息`);
  req.user = { id: id, name: '示例用户' }; // 将用户数据附加到请求中
  next(); // 将控制权传递给下一个处理程序
});

app.get('/users/:userId', (req, res) => {
  res.send(`你好，${req.user.name}！`);
});
```

## 路由处理程序

你可以提供多个行为类似于中间件的回调函数来处理请求。唯一的例外是，这些回调可以调用 `next('route')` 来绕过同一路由中余下的回调。

路由处理程序可以是一个函数、一个函数数组，或两者的组合形式，如下例所示。

单个回调函数可以处理一个路由。
```javascript
app.get('/example/a', (req, res) => {
  res.send('来自 A 的问候！');
});
```

多个回调函数可以处理一个路由（确保你指定了 `next` 对象）。
```javascript
app.get('/example/b', (req, res, next) => {
  console.log('响应将由下一个函数发送 ...');
  next();
}, (req, res) => {
  res.send('来自 B 的问候！');
});
```

一个回调函数数组可以处理一个路由。
```javascript
const cb0 = function (req, res, next) {
  console.log('CB0');
  next();
}

const cb1 = function (req, res, next) {
  console.log('CB1');
  next();
}

app.get('/example/c', [cb0, cb1], (req, res, next) => {
  console.log('响应将由下一个函数发送 ...');
  next();
}, (req, res) => {
  res.send('来自 C 的问候！');
});
```

## `app.route()`

你可以使用 `app.route()` 为路由路径创建可链接的路由处理程序。由于路径在单一位置指定，这有助于创建模块化路由，并减少冗余和拼写错误。

以下是使用 `app.route()` 定义的可链接路由处理程序的示例。

```javascript app.route() example icon=logos:javascript
app.route('/book')
  .get((req, res) => {
    res.send('获取一本随机的书');
  })
  .post((req, res) => {
    res.send('添加一本书');
  })
  .put((req, res) => {
    res.send('更新这本书');
  });
```

## `express.Router`

使用 `express.Router` 类创建模块化的、可挂载的路由处理程序。一个 `Router` 实例是一个完整的中间件和路由系统，因此它通常被称为“迷你应用”。

以下示例创建一个作为模块的路由器，在其中加载一个中间件函数，定义一些路由，并将该路由器模块挂载到主应用程序的路径上。

在应用目录中创建一个名为 `birds.js` 的路由器文件，内容如下：

```javascript birds.js icon=logos:javascript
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

// 定义 about 路由
router.get('/about', (req, res) => {
  res.send('关于鸟类');
});

module.exports = router;
```

然后，在主应用程序中加载路由器模块：

```javascript app.js icon=logos:javascript
const express = require('express');
const app = express();
const birds = require('./birds');

// 将路由器挂载到 /birds 路径上
app.use('/birds', birds);

app.listen(3000, () => {
  console.log('服务器正在 3000 端口上运行');
});
```

现在，该应用程序将能够处理对 `/birds` 和 `/birds/about` 的请求，并对路由器的每个请求调用时间记录中间件。

## 后续步骤

现在你对 Express 中的路由有了扎实的了解，你可能希望深入研究中间件如何增强你的请求处理流程。

<x-cards>
  <x-card data-title="编写中间件" data-icon="lucide:file-cog" data-href="/guides/writing-middleware">学习如何创建自定义中间件以向你的应用程序添加功能。</x-card>
  <x-card data-title="Router API 参考" data-icon="lucide:book-open" data-href="/api-reference/router">探索 Express Router 的完整 API，了解更高级的路由场景。</x-card>
</x-cards>