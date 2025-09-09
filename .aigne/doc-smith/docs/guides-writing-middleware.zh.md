# 编写中间件

中间件函数是 Express 应用程序的构建块。这些函数可以访问应用程序请求-响应周期中的请求对象 (`req`)、响应对象 (`res`) 和 `next` 函数。`next` 函数是 Express 路由器中的一个函数，调用它会执行堆栈中的下一个中间件。

中间件函数可以执行以下任务：

- 执行任何代码。
- 修改请求和响应对象。
- 结束请求-响应周期。
- 调用堆栈中的下一个中间件。

如果当前中间件函数没有结束请求-响应周期，则必须调用 `next()` 将控制权传递给下一个中间件函数。否则，请求将被挂起。

## 应用层中间件

通过使用 `app.use()` 和 `app.METHOD()` 函数，将应用层中间件绑定到 `app` 对象的实例上。其中，`METHOD` 是中间件函数处理的请求的 HTTP 方法（如 GET、PUT 或 POST）的小写形式。

### 一个简单的示例

以下是一个名为 `myLogger` 的中间件函数的简单示例。当请求通过应用程序时，此函数仅打印 `LOGGED`。该中间件函数被赋给一个名为 `myLogger` 的变量。

```javascript myLogger Middleware icon=logos:javascript
const express = require('express');
const app = express();

const myLogger = function (req, res, next) {
  console.log('LOGGED');
  next();
};

app.use(myLogger);

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(3000);
```

每当应用程序收到请求时，它都会在终端打印消息 `LOGGED`。中间件的加载顺序很重要：先加载的中间件函数也会先执行。

### 中间件执行顺序

使用 `app.use()` 定义中间件的顺序至关重要。它们是按顺序执行的，因此顺序必须正确，应用程序才能按预期工作。

例如，以下脚本展示了一个中间件子堆栈，它会为指向 `/user/:id` 路径的任何类型的 HTTP 请求打印请求信息。

```javascript Request Info Middleware icon=logos:javascript
const express = require('express');
const app = express();

app.use('/user/:id', (req, res, next) => {
  console.log('Request Type:', req.method);
  next();
});

app.get('/user/:id', (req, res, next) => {
  res.send('USER');
});

app.listen(3000);
```

### 可配置中间件

如果需要使中间件可配置，可以导出一个函数，该函数接受一个选项对象或其他参数，并返回中间件的实现。

```javascript Configurable Middleware Factory icon=logos:javascript
function requestTime(options) {
  return function(req, res, next) {
    req.requestTime = Date.now();
    if (options && options.log) {
      const time = new Date(req.requestTime).toISOString();
      console.log(`Request received at: ${time}`);
    }
    next();
  }
}

// Usage
app.use(requestTime({ log: true }));
```

这允许你创建可重用的中间件，这些中间件可以适应应用程序内的不同用例，或在不同项目之间共享。

## 错误处理中间件

错误处理中间件始终有四个参数。你必须提供四个参数才能将其标识为错误处理中间件函数。即使你不需要使用 `next` 对象，也必须指定它以保持签名一致。否则，`next` 对象将被解释为常规中间件，从而无法处理错误。

定义错误处理中间件函数的方式与其他中间件函数相同，只是它有四个而不是三个参数，具体签名为 `(err, req, res, next)`：

```javascript Error-Handling Middleware icon=logos:javascript
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```

错误处理中间件应在其他 `app.use()` 和路由调用之后最后定义；例如：

```javascript Full Example with Error Handling icon=logos:javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  // Simulate an error
  throw new Error('BROKEN');
});

// Error handler
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something went wrong!');
});

app.listen(3000);
```

了解了中间件之后，你现在可以更深入地研究 Express 中的路由工作原理。

---

接下来，在我们的[路由指南](./guides-routing.md)中学习如何有效地构建应用程序的路由。