# 错误处理

在 Express 中，错误处理是构建健壮 Web 应用程序的一个关键方面。它通过一种特殊类型的中间件来管理，通常称为错误处理中间件。本指南将引导你了解创建和实施集中式系统以有效管理错误的最佳实践。

要全面了解中间件，你可能需要先阅读[编写中间件](./guides-middleware.md)指南。

## 默认错误处理器

Express 自带一个内置的默认错误处理器。当你的应用程序中发生错误且未被自定义错误处理器捕获时，就会触发此处理器。

当发生错误时，Express 的默认行为是：

1.  响应状态码根据 `err.status` 属性设置。如果此值超出 4xx 或 5xx 范围，则会设置为 500。
2.  响应体将是纯文本格式的状态码消息（例如，500 对应“Internal Server Error”）。
3.  在开发环境中（`process.env.NODE_ENV` 不是 'production'），错误的堆栈跟踪信息将发送到响应体中，以便于调试。
4.  错误及其堆栈跟踪会通过 `console.error()` 记录到控制台，正如内部的 `logerror` 函数所做的那样。此行为在 'test' 环境中被禁用。

虽然这个默认处理器在开发中很有用，但通常建议为生产环境的应用程序实现你自己的自定义错误处理逻辑，以提供更好的用户体验和更可控的响应。

## 编写自定义错误处理器

错误处理中间件的决定性特征是其签名，它包含四个参数，而不是通常的三个：`(err, req, res, next)`。

```javascript Error-Handling Middleware Signature icon=logos:javascript
app.use(function (err, req, res, next) {
  // 错误处理逻辑写在这里
});
```

你必须在所有其他 `app.use()` 调用和路由定义之后，最后定义错误处理中间件。这能确保它能捕获前面中间件堆栈中发生的任何错误。

下面是一个自定义错误处理器的基本示例，它会记录错误并向客户端发送一个通用的 500 响应：

```javascript Basic Custom Error Handler icon=logos:javascript
app.use(function (err, req, res, next) {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```

### 错误处理流程

当中间件或路由处理器内部发生错误时，它会中断正常的请求-响应周期。Express 会跳过所有后续的非错误处理中间件和路由，直接跳转到第一个已定义的错误处理中间件。

```d2 Error Propagation Flow
direction: down

客户端

Middleware-Chain: {
  label: "中间件和路由链"
  shape: rectangle
  style.stroke-dash: 2

  中间件-1: "app.use(...)"
  中间件-2: "app.use(...)"
  路由处理器: "app.get(...)"
}

Error-Handler: {
  label: "错误处理中间件\n(err, req, res, next)"
  shape: rectangle
  style.fill: "#f8d7da"
}

响应

客户端 -> Middleware-Chain.中间件-1: "1. 请求"
Middleware-Chain.中间件-1 -> Middleware-Chain.中间件-2: "2. next()"
Middleware-Chain.中间件-2 -> Middleware-Chain.路由处理器: "3. next()"

subgraph: {
  direction: right
  Middleware-Chain.路由处理器 -> Error-Handler: "4. next(error)"
}

Error-Handler -> 响应: "5. 发送错误响应"

```

## 触发错误处理器

要触发错误处理中间件，你只需调用 `next()` 函数，并将一个 `Error` 对象作为其第一个参数传入。

```javascript
next(new Error('Something went wrong.'));
```

### 处理同步错误

对于路由处理器或中间件中同步代码发生的错误，Express 会自动捕获它们并将其转发给你的错误处理器。

```javascript Synchronous Error Example icon=logos:javascript
app.get('/sync-error', (req, res) => {
  throw new Error('This is a synchronous error!');
  // Express 会捕获此错误并将其发送给错误处理器。
});
```

### 处理异步错误

对于源自异步函数（如数据库查询或文件系统操作）的错误，你必须自己捕获错误并将其传递给 `next()`。如果不这样做，请求可能会无限期挂起。

```javascript Asynchronous Error Example icon=logos:javascript
const fs = require('fs');

app.get('/async-error', (req, res, next) => {
  fs.readFile('/file-does-not-exist', (err, data) => {
    if (err) {
      // 将错误传递给链中的下一个中间件。
      return next(err); 
    }
    res.send(data);
  });
});
```

许多 Express 内置方法，如 `res.render` 和 `res.sendFile`，也依赖于此机制。如果在执行过程中发生错误，它们将调用 `next(err)` 将错误传递给你应用程序的错误处理器。

## 处理 404 Not Found

404 响应并非由错误引起。它仅表示没有中间件或路由处理器能够处理该请求。要处理 404，你可以在中间件堆栈的最后（但在任何错误处理器之前）添加一个中间件函数。如果没有其他路由匹配，此函数将被执行。

```javascript 404 Handler icon=logos:javascript
// ... 你所有的其他路由和中间件

app.use(function (req, res, next) {
  res.status(404).send("Sorry, that page doesn't exist!");
});

// ... 你的错误处理中间件（在 404 处理器之后定义）
app.use(function (err, req, res, next) {
  // ...
});
```

通过以这种方式构建你的应用程序，你可以创建一个健壮、集中且可预测的系统来管理成功响应和错误情况。

---

在对错误处理有了扎实的理解后，你就能更好地构建可用于生产环境的应用程序。要了解有关创建模块化路由处理器的更多信息，请继续阅读[路由器 API 参考](./api-reference-router.md)。