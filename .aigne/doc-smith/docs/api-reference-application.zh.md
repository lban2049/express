# 应用

`app` 对象代表 Express 应用。你可以通过调用顶层的 `express()` 函数来创建它。它拥有用于路由 HTTP 请求、配置中间件、渲染 HTML 视图以及注册模板引擎的方法。

```javascript app.js icon=logos:express
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(3000, () => {
  console.log('示例应用正在监听 3000 端口');
});
```

`app` 对象是 `EventEmitter` 的一个实例，因此你可以使用像 `app.on()` 这样的事件监听方法来订阅事件。

## 属性

### app.locals

`app.locals` 对象持有在应用内作为局部变量的属性。一旦设置，这些属性在应用内渲染的所有模板中都可用，并且它们也会在每次请求时合并到 `res.locals` 中。

```javascript Using app.locals icon=logos:express
// 你可以在 app.locals 上设置属性
app.locals.title = 'My Awesome App';
app.locals.email = 'contact@example.com';

// 在路由处理程序中，这些属性在 res.locals 上可用
app.get('/admin', (req, res) => {
  console.log(res.locals.title); // 输出 'My Awesome App'
});
```

### app.mountpath

此属性包含子应用被挂载的路径模式。它类似于 `req` 对象的 `baseUrl` 属性，不同之处在于 `req.baseUrl` 返回匹配的 URL 路径，而 `app.mountpath` 返回匹配的路径模式。

```javascript Sub-app mountpath icon=logos:express
const express = require('express');

const app = express(); // 主应用
const admin = express(); // 子应用

admin.get('/', (req, res) => {
  console.log(admin.mountpath); // /admin
  res.send('Admin Homepage');
});

app.use('/admin', admin);
app.listen(3000);
```

### app.request

此属性是对请求对象（`req`）原型的引用。你可以使用它来添加自定义属性或方法，这些属性或方法将在应用处理的所有请求对象上可用。

```javascript Extending app.request icon=logos:express
// 向请求原型添加一个自定义属性
app.request.ip = function() {
  return this.get('X-Forwarded-For') || this.socket.remoteAddress;
};

app.get('/', (req, res) => {
  res.send(`Your IP is ${req.ip()}`);
});
```

### app.response

此属性是对响应对象（`res`）原型的引用。你可以使用它来添加自定义属性或方法，这些属性或方法将在应用内的所有响应对象上可用。

```javascript Extending app.response icon=logos:express
// 向响应原型添加一个自定义方法
app.response.sendJsonError = function(message, statusCode = 400) {
  this.status(statusCode).json({ error: message });
};

app.get('/user', (req, res) => {
  // 假设未找到用户
  res.sendJsonError('User not found', 404);
});
```

## 事件

### mount

当子应用被挂载到父应用上时，`mount` 事件会在子应用上触发。父应用会作为参数传递给回调函数。这对于从父应用继承设置很有用。

```javascript mount event listener icon=logos:express
const admin = express();

admin.on('mount', function (parent) {
  console.log('Admin App Mounted');
  // parent 是主应用
  console.log(parent.get('title')); // 继承一个设置
});

admin.get('/', (req, res) => {
  res.send('Admin Homepage');
});

app.use('/admin', admin);
```

## 方法

### app.all(path, callback [, callback ...])

此方法类似于标准的 `app.METHOD()` 方法，但它匹配所有的 HTTP 动词（GET、POST、PUT、DELETE 等）。它对于为所有请求方法向特定路由应用中间件非常有用。

<x-field data-name="path" data-type="string" data-required="true" data-desc="路由路径。"></x-field>
<x-field data-name="callback" data-type="function" data-required="true" data-desc="处理请求的回调函数。"></x-field>

```javascript app.all() example icon=logos:express
app.all('/secret', (req, res, next) => {
  console.log('Accessing the secret section ...');
  next(); // 将控制权传递给下一个处理程序
});
```

### app.delete(path, callback [, callback ...])

将 HTTP DELETE 请求路由到指定路径，并使用指定的回调函数进行处理。更多详情，请参见关于[路由](./guides-routing.md)的文档。

### app.disable(name)

`app.set(name, false)` 的快捷方式。

```javascript
app.disable('trust proxy');
console.log(app.get('trust proxy')); // false
```

### app.disabled(name)

如果设置 `name` 被禁用（值为 `false` 或 `undefined`），则返回 `true`。

```javascript
app.disabled('trust proxy'); // 默认为 true

app.enable('trust proxy');
app.disabled('trust proxy'); // false
```

### app.enable(name)

`app.set(name, true)` 的快捷方式。

```javascript
app.enable('trust proxy');
console.log(app.get('trust proxy')); // true
```

### app.enabled(name)

如果设置 `name` 被启用（值为真），则返回 `true`。

```javascript
app.enabled('trust proxy'); // 默认为 false

app.enable('trust proxy');
app.enabled('trust proxy'); // true
```

### app.engine(ext, callback)

将给定的模板引擎 `callback` 注册为 `ext`。默认情况下，Express 会根据文件扩展名 `require()` 引擎。此方法对于不提供 `.__express` 导出或需要将不同扩展名映射到引擎的模板引擎非常有用。

<x-field data-name="ext" data-type="string" data-required="true" data-desc="要映射的文件扩展名（例如 '.html'）。"></x-field>
<x-field data-name="callback" data-type="function" data-required="true" data-desc="模板引擎的渲染函数。"></x-field>

```javascript Mapping .html to EJS icon=logos:express
const ejs = require('ejs');

// 注册 EJS 来处理 .html 文件
app.engine('html', ejs.renderFile);
app.set('view engine', 'html');
```
更多信息，请参阅关于[使用模板引擎](./guides-template-engines.md)的指南。

### app.get(name)

返回应用设置 `name` 的值。

```javascript
// 默认设置
app.get('env'); // 'development'

// 自定义设置
app.set('title', 'My Site');
app.get('title'); // 'My Site'
```

### app.get(path, callback [, callback ...])

将 HTTP GET 请求路由到指定路径，并使用指定的回调函数进行处理。

### app.listen(port, [hostname], [backlog], [callback])

启动一个 UNIX 套接字并在给定路径上监听连接。此方法与 Node 的 `http.Server.listen()` 完全相同。

<x-field data-name="port" data-type="number" data-required="true" data-desc="要监听的端口号。"></x-field>
<x-field data-name="hostname" data-type="string" data-required="false" data-desc="服务器的域名或 IP 地址。"></x-field>
<x-field data-name="backlog" data-type="number" data-required="false" data-desc="待处理连接队列的最大长度。"></x-field>
<x-field data-name="callback" data-type="function" data-required="false" data-desc="服务器开始监听后要调用的函数。"></x-field>

```javascript Starting the server icon=logos:express
const port = 3000;

app.listen(port, () => {
  console.log(`Express app listening at http://localhost:${port}`);
});
```

### app.METHOD(path, callback [, callback ...])

路由一个 HTTP 请求，其中 METHOD 是 HTTP 方法之一，例如 GET、POST、PUT、DELETE 等，均为小写。完整列表请参见路由文档。

```javascript
app.post('/profile', (req, res) => {
  // ...
});

app.put('/user/:id', (req, res) => {
  // ...
});
```

### app.param([name], callback)

为路由参数添加回调触发器。`name` 可以是字符串或字符串数组。

<x-field data-name="name" data-type="string | string[]" data-required="true" data-desc="参数的名称或名称数组。"></x-field>
<x-field data-name="callback" data-type="function" data-required="true" data-desc="回调函数。"></x-field>

```javascript Parameter middleware icon=logos:express
// 'user' 参数的中间件
app.param('user', (req, res, next, id) => {
  // 根据 ID 查找用户并附加到请求上
  User.find(id, (err, user) => {
    if (err) {
      return next(err);
    } else if (user) {
      req.user = user;
      next();
    } else {
      next(new Error('failed to load user'));
    }
  });
});

// 使用 'user' 参数的路由
app.get('/user/:user', (req, res) => {
  res.send(req.user);
});
```

### app.post(path, callback [, callback ...])

将 HTTP POST 请求路由到指定路径，并使用指定的回调函数进行处理。

### app.put(path, callback [, callback ...])

将 HTTP PUT 请求路由到指定路径，并使用指定的回调函数进行处理。

### app.render(view, [options], callback)

渲染一个 `view` 并将渲染后的 HTML 字符串发送给 `callback` 函数。`options` 对象包含视图的局部变量。

<x-field data-name="view" data-type="string" data-required="true" data-desc="视图文件的路径。"></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="一个包含视图局部变量的对象。"></x-field>
<x-field data-name="callback" data-type="function" data-required="true" data-desc="一个回调函数 `(err, html)`。"></x-field>

```javascript Rendering a view icon=logos:express
app.render('email', { name: 'Tobi' }, (err, html) => {
  if (err) {
    console.error(err);
    return;
  }
  // 在电子邮件中发送渲染后的 HTML
  sendEmail(html);
});
```

### app.route(path)

返回单个路由的实例，然后你可以使用它来处理带有可选中间件的 HTTP 动词。使用 `app.route()` 有助于避免重复的路由名称和拼写错误。

```javascript Chaining route handlers icon=logos:express
app.route('/book')
  .get((req, res) => {
    res.send('Get a random book');
  })
  .post((req, res) => {
    res.send('Add a book');
  })
  .put((req, res) => {
    res.send('Update the book');
  });
```

### app.set(name, value)

将设置 `name` 赋值为 `value`。你可以存储任何你想要的值，但某些名称用于配置服务器的行为。这些特殊名称列在**应用设置**表中。

| Setting | Description |
| :--- | :--- |
| `case sensitive routing` | 启用路由的大小写敏感。默认禁用。 |
| `env` | 环境模式，默认为 `development`。 |
| `etag` | 配置 ETag 标头的生成。 |
| `jsonp callback name` | 更改默认的 JSONP 回调名称。 |
| `query parser` | 配置查询字符串解析器。可以是 `simple` 或 `extended`。 |
| `strict routing` | 启用严格路由。如果禁用，`/foo` 和 `/foo/` 被视为相同。 |
| `subdomain offset` | 访问 `req.subdomains` 时要忽略的主机中以点分隔的部分的数量。 |
| `trust proxy` | 配置对反向代理标头的信任。有关所有选项，请参阅文档。 |
| `view cache` | 启用视图模板编译缓存。在生产环境中默认启用。 |
| `view engine` | 要使用的默认模板引擎扩展。 |
| `views` | 模板文件所在的目录。 |

### app.use([path], callback [, callback ...])

在指定路径上挂载指定的中间件函数。如果 `path` 未指定，则默认为 `/`。路由将匹配其路径之后的所有路径，例如，`app.use('/admin', ...)` 将匹配 `/admin`、`/admin/login`、`/admin/users` 等等。

```javascript Logger middleware icon=logos:express
// 适用于所有请求的简单日志记录器中间件
app.use((req, res, next) => {
  console.log('Time:', Date.now());
  next();
});

// 挂载在 /user/:id 路径上的中间件
app.use('/user/:id', (req, res, next) => {
  console.log('Request Type:', req.method);
  next();
});

// 挂载一个子应用（路由器）
const adminRouter = express.Router();
// ... configure adminRouter ...
app.use('/admin', adminRouter);
```