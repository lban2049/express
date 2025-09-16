# 路由器

`express.Router` 类是一个完整的中间件和路由系统；因此，它通常被称为“迷你应用”。你可以使用路由器为应用程序的特定部分对路由处理程序进行分组，从而使代码保持模块化和井然有序。

有关路由的更多概念性概述和实际示例，请参阅我们的[路由指南](./guides-routing.md)。

## 创建路由器

你可以通过调用 `express.Router()` 函数来创建一个新的路由器对象。

```javascript 创建一个路由器实例 icon=logos:javascript
const express = require('express');
const router = express.Router();
```

`express.Router()` 函数可以接受一个选项对象来自定义其行为。

<x-field data-name="options" data-type="object" data-required="false" data-desc="一个可选对象，用于配置路由器的行为。">
  <x-field data-name="caseSensitive" data-type="boolean" data-default="false" data-desc="为路径启用大小写敏感。默认情况下，'/Foo' 和 '/foo' 被视为相同。"></x-field>
  <x-field data-name="mergeParams" data-type="boolean" data-default="false" data-desc="保留来自父级路由器的 req.params 值。如果父级和子级有冲突的参数名称，则子级的值优先。"></x-field>
  <x-field data-name="strict" data-type="boolean" data-default="false" data-desc="启用严格路由。如果启用，路由器不会将 '/foo' 和 '/foo/' 视为相同的路径。"></x-field>
</x-field>

### 带选项的示例

这是一个创建将从其父路由器继承参数的路由器的示例。

```javascript 带 mergeParams 的路由器 icon=logos:javascript
// 在 posts.js 中
// 此路由器将可以访问来自父级的 :userId 参数
const postsRouter = express.Router({ mergeParams: true });

postsRouter.get('/', (req, res) => {
  // req.params.userId 在此处可用
  res.send(`Posts for user ${req.params.userId}`);
});

// 在 app.js 中
// 在带有参数的路径下挂载 postsRouter
app.use('/users/:userId/posts', postsRouter);
```

## 路由器方法

路由器对象具有用于路由 HTTP 请求、附加中间件和创建子路由器的方法。

### router.use([path], ...callbacks)

此方法在指定路径上挂载指定的中间件函数。如果未指定路径，则默认为 `/`，这意味着该中间件将为路由器的每个请求执行。

这是添加中间件或挂载子路由器的主要方式。

**参数**

<x-field data-name="path" data-type="string" data-required="false" data-default="/" data-desc="挂载中间件的路径。"></x-field>
<x-field data-name="callbacks" data-type="function | function[]" data-required="true" data-desc="一个或多个中间件函数，或另一个路由器实例。"></x-field>

**示例**

没有挂载路径的中间件函数。此代码将为路由器的每个请求执行。

```javascript 通用中间件 icon=logos:javascript
router.use((req, res, next) => {
  console.log('Time:', Date.now());
  next();
});
```

挂载在 `/user/:id` 路径上的中间件函数。它将为此路径上的任何 HTTP 方法执行。

```javascript 特定路径中间件 icon=logos:javascript
router.use('/user/:id', (req, res, next) => {
  console.log('Request URL:', req.originalUrl);
  next();
}, (req, res, next) => {
  console.log('Request Type:', req.method);
  next();
});
```

将另一个路由器作为子路由器挂载。

```javascript 挂载子路由器 icon=logos:javascript
const userRouter = express.Router();

userRouter.get('/:id', (req, res) => {
  res.send(`User profile for ${req.params.id}`);
});

// 在 /users 路径上挂载用户路由器
router.use('/users', userRouter);
```

### router.METHOD(path, ...callbacks)

此方法路由一个 HTTP 请求，其中 `METHOD` 是请求的小写 HTTP 方法（例如，`get`、`post`、`put`、`delete` 等）。

**参数**

<x-field data-name="path" data-type="string" data-required="true" data-desc="调用中间件函数的路径。"></x-field>
<x-field data-name="callbacks" data-type="function | function[]" data-required="true" data-desc="一个或多个用于处理请求的中间件函数。"></x-field>

**示例**

```javascript 定义 GET 路由 icon=logos:javascript
router.get('/profile', (req, res) => {
  res.send('User profile page.');
});

router.post('/login', (req, res) => {
  // 处理登录逻辑
  res.json({ status: 'success' });
});
```

### router.all(path, ...callbacks)

此方法类似于 `router.METHOD()`，但它匹配所有 HTTP 方法。它对于将中间件应用于特定路径的所有动词类型非常有用。

```javascript 使用 router.all icon=logos:javascript
router.all('/secret', (req, res, next) => {
  console.log('Accessing the secret section ...');
  // 在此处添加身份验证逻辑
  next();
});
```

### router.route(path)

返回单个路由的实例，然后可用于通过可链接的路由处理程序来处理 HTTP 动词。这避免了为不同的 HTTP 动词重复路由名称。

**示例**

```javascript 可链接的路由处理程序 icon=logos:javascript
router.route('/users/:id')
  .get((req, res) => {
    res.send(`Get user with ID: ${req.params.id}`);
  })
  .put((req, res) => {
    res.send(`Update user with ID: ${req.params.id}`);
  })
  .delete((req, res) => {
    res.send(`Delete user with ID: ${req.params.id}`);
  });
```

### router.param(name, callback)

向路由参数添加回调触发器。当 `name` 出现在路由路径中时，将触发 `callback`。

回调函数被调用时，会传入请求对象、响应对象、`next` 中间件、参数的值以及参数的名称。

这对于验证参数格式或加载与参数关联的数据非常有用。

**示例**

```javascript 参数中间件 icon=logos:javascript
// 处理 'id' 参数的中间件
router.param('id', (req, res, next, id) => {
  console.log('CALLED ONLY ONCE');
  // 你可以在此处从数据库获取用户数据
  req.user = { id: id, name: 'Sample User' };
  next();
});

// 使用 'id' 参数的路由
router.get('/user/:id', (req, res) => {
  // req.user 对象由 .param() 中间件填充
  res.send(`Hello, ${req.user.name}!`);
});
```

---

现在你已经了解如何使用 `express.Router` 来创建模块化的路由处理程序，你可以浏览主要的[应用程序 API 参考](./api-reference-application.md)以了解如何将这些路由器集成到一个完整的 Express 应用中。