# Router

`router` 对象是中间件和路由的隔离实例。你可以将其视为一个“迷你应用”，仅能执行中间件和路由功能。每个 Express 应用都有一个内置的应用 `router`。

`router` 的行为类似于中间件，因此你可以将其用作 `app.use()` 的参数，或用作另一个 `router` 中路由的处理程序。

顶层 `express` 对象有一个 `Router()` 方法，可以创建一个新的 `router` 对象。

创建 `router` 对象后，你就可以像应用一样向其添加中间件和 HTTP 方法路由（如 `get`、`put`、`post` 等）。

## express.Router([options])

创建一个新的 `router` 对象。

```javascript router.js title="创建一个 Router" icon=logos:javascript
var express = require('express');
var router = express.Router();
```

可选的 `options` 参数指定 `router` 的行为。

| Option            | Description                                                                                                                                                                                            |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `caseSensitive`   | 启用大小写敏感。默认禁用，即将“/Foo”和“/foo”视为相同。启用后，路径将被视为大小写敏感。                                                                                                                         |
| `strict`          | 启用严格路由。默认禁用，即 `router` 将“/foo”和“/foo/”视为相同。启用后，尾部斜杠将具有重要意义。                                                                                                        |

## router.use([path], [function, ...] function)

使用指定的中间件函数或多个函数，其可选的挂载路径默认为“/”。

此方法类似于 `app.use()`。一个简单的示例和用例是创建一个中间件函数，用于记录对 `router` 的请求。

```javascript icon=logos:javascript
var express = require('express');
var router = express.Router();

// 没有挂载路径的中间件函数。该代码将为每个路由到 router 的请求执行
router.use(function (req, res, next) {
  console.log('Time:', Date.now());
  next();
});

// 中间件子堆栈显示对 /user/:id 路径的任何类型的 HTTP 请求的请求信息
router.use('/user/:id', function (req, res, next) {
  console.log('Request URL:', req.originalUrl);
  next();
}, function (req, res, next) {
  console.log('Request Type:', req.method);
  next();
});
```

你还可以使用 `router.use()` 来挂载其他 `router`，为你的应用创建一个模块化结构。

```javascript app.js title="主应用文件" icon=logos:javascript
const express = require('express');
const app = express();

const users = require('./routes/users');
const products = require('./routes/products');

// 将 users router 挂载到 /users 路径
app.use('/users', users);

// 将 products router 挂载到 /products 路径
app.use('/products', products);

app.listen(3000);
```

```javascript ./routes/users.js title="用户路由模块" icon=logos:javascript
const express = require('express');
const router = express.Router();

// 为用户定义路由
router.get('/', (req, res) => {
  res.send('List of users');
});

router.get('/:id', (req, res) => {
  res.send(`Details for user ${req.params.id}`);
});

module.exports = router;
```

## router.param(name, callback)

为路由参数添加回调触发器，其中 `name` 是参数的名称，`callback` 是回调函数。这对于预加载数据或对参数执行验证非常有用。

即使参数出现在多个路由中，回调函数在每个请求-响应周期中也只执行一次。

```javascript icon=logos:javascript
router.param('id', function (req, res, next, id) {
  console.log('CALLED ONLY ONCE with id:', id);
  // 这里你可以根据 ID 从数据库中获取用户
  // 并将其附加到请求对象上。
  req.userId = id;
  next();
});

router.get('/user/:id', function (req, res, next) {
  console.log('although this matches');
  res.send('User ID is ' + req.userId);
});
```

## router.route(path)

返回单个路由的实例，该实例可用于处理带有可选中间件的 HTTP 动词。使用 `router.route()` 可以为路由路径创建可链接的路由处理程序。

```javascript icon=logos:javascript
var router = express.Router();

router.route('/users/:id')
  .all(function (req, res, next) {
    // 首先对所有 HTTP 动词运行
    // 将其视为特定于路由的中间件！
    console.log('Accessing user:', req.params.id);
    next();
  })
  .get(function (req, res, next) {
    res.json({ user: req.params.id });
  })
  .put(function (req, res, next) {
    // 只是一个可能更新用户的示例
    res.send('User updated');
  })
  .post(function (req, res, next) {
    next(new Error('not implemented'));
  })
  .delete(function (req, res, next) {
    res.send('User deleted');
  });
```

## router.all(path, [callback, ...] callback)

此方法类似于标准的 `router.use()` 方法，但它会匹配所有 HTTP 动词。它对于为特定路径前缀或通配符匹配映射全局逻辑非常有用。

```javascript icon=logos:javascript
router.all('/secret', function (req, res, next) {
  console.log('Accessing the secret section ...');
  // 你可以在这里添加身份验证中间件
  next(); // 将控制权传递给下一个处理程序
});
```

## router.METHOD(path, [callback, ...] callback)

`router` 对象为所有支持的 HTTP 动词提供了相应的方法，这些方法派生自 `app.METHOD`。这些方法允许你为特定的路由和 HTTP 方法定义处理程序。

支持的方法包括 `get`、`post`、`put`、`head`、`delete`、`options`、`trace`、`copy`、`lock`、`mkcol`、`move`、`purge`、`propfind`、`proppatch`、`unlock`、`report`、`mkactivity`、`checkout`、`merge`、`m-search`、`notify`、`subscribe`、`unsubscribe`、`patch` 和 `search`。

```javascript icon=logos:javascript
// 将处理任何以 /about 结尾的请求
router.get('/about', function (req, res) {
  res.send('about');
});

// 将处理对 /login 的 POST 请求
router.post('/login', function (req, res) {
  // 处理登录逻辑
  res.send('login successful');
});
```

要更详细地了解 Express 中的路由，请参阅[路由指南](./guides-routing.md)。
