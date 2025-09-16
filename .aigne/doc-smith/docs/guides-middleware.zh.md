# 编写中间件

中间件函数是 Express 应用程序的构建块。它们是在应用程序的请求-响应周期中可以访问请求对象 (`req`)、响应对象 (`res`) 和 `next` 函数的函数。`next` 函数是 Express 路由器中的一个函数，当它被调用时，会执行堆栈中的下一个中间件。

中间件可以执行以下任务：

- 执行任何代码。
- 对请求和响应对象进行更改。
- 结束请求-响应周期。
- 调用堆栈中的下一个中间件。

如果当前中间件函数不结束请求-响应周期，它必须调用 `next()` 将控制权传递给下一个中间件函数。否则，请求将被挂起。

## 一个简单的示例

这是一个名为 `requestTime` 的简单中间件函数的示例。该函数向请求对象添加一个名为 `requestTime` 的属性。这是一种向请求添加信息的常见模式，这些信息可供后续的中间件或路由处理程序使用。

```javascript An example middleware function icon=logos:javascript
const express = require('express');
const app = express();

const requestTime = function (req, res, next) {
  req.requestTime = Date.now();
  next();
};

app.use(requestTime);

app.get('/', (req, res) => {
  let responseText = 'Hello World!<br>';
  responseText += `<small>Requested at: ${new Date(req.requestTime).toUTCString()}</small>`;
  res.send(responseText);
});

app.listen(3000, () => {
  console.log('App listening on port 3000');
});
```

每当应用程序收到请求时，它都会向请求对象添加一个时间戳。关键在于调用 `next()`。这次调用将控制权传递给堆栈中的下一个中间件函数。在本例中，下一个函数是 `/` 路径的路由处理程序，它现在可以访问 `req.requestTime` 属性。

## 使用中间件

`app.use()` 方法用于挂载指定的中间件函数。当请求路径的基部与其挂载的 `path` 匹配时，将执行该中间件函数。

### 应用层级中间件

通过使用 `app.use()` 函数将应用层级中间件绑定到 `app` 对象的实例上。上面的示例是应用层级中间件的一个简单案例。如果不指定路径，该中间件将对应用程序的每个请求执行。

```javascript Loading middleware for all requests icon=logos:javascript
// 此中间件函数将对应用的每个请求执行
app.use(function (req, res, next) {
  console.log('Time:', Date.now());
  next();
});
```

中间件的加载顺序至关重要。首先加载的中间件函数也会首先执行。如果在结束请求-响应周期的路由处理程序之后加载中间件，则请求将永远不会到达该中间件。

### 特定路径的中间件

你也可以在特定路径上挂载中间件。该中间件将对该路径及其子路径的任何类型的 HTTP 请求执行。

```javascript Loading middleware for a specific path icon=logos:javascript
// 此中间件函数将对任何以 /user/:id 开头的请求执行
app.use('/user/:id', function (req, res, next) {
  console.log('Request Type:', req.method);
  next();
});
```

### 错误处理中间件

错误处理中间件总是接受四个参数：`(err, req, res, next)`。你必须提供四个参数才能将其识别为错误处理中间件函数。即使你不需要使用 `next` 对象，也必须指定它以保持签名一致。否则，该函数将被解释为常规中间件，不会处理错误。

有关更多详细信息，请参阅 [错误处理](./guides-error-handling.md) 指南。

```javascript An error-handling middleware icon=logos:javascript
app.use(function (err, req, res, next) {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```

## 总结

编写中间件是构建健壮且可扩展的 Express 应用程序的核心技能。通过理解如何创建和使用中间件函数，你可以以模块化和可重用的方式向应用程序添加日志记录、身份验证、数据处理和错误处理功能。

## 后续步骤

现在你已经掌握了编写中间件的基础，可以探索更高级的主题。

<x-cards>
  <x-card data-title="路由" data-icon="lucide:milestone" data-href="/guides/routing">
    学习如何使用 Express 路由器创建模块化、可挂载的路由处理程序，并经常与中间件结合使用。
  </x-card>
  <x-card data-title="错误处理" data-icon="lucide:shield-alert" data-href="/guides/error-handling">
    深入研究如何创建集中的错误处理中间件，以优雅地管理应用程序中的异常。
  </x-card>
</x-cards>