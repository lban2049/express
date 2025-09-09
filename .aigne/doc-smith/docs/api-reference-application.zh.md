# 应用程序

`app` 对象通常表示 Express 应用程序。通过调用 Express 模块导出的顶级 `express()` 函数来创建它。

```javascript app.js icon=logos:javascript
const express = require('express')
const app = express()

app.get('/', (req, res) => {
  res.send('Hello World!')
})

app.listen(3000)
```

`app` 对象具有以下方法：

*   路由 HTTP 请求；例如，请参阅 [app.get()](#appgetpath-callback-callback-)
*   配置中间件；请参阅 [app.use()](#appusepath-callback-callback-)
*   渲染 HTML 视图；请参阅 [app.engine()](#appengineext-callback)
*   注册模板引擎；请参阅 [app.set()](#appsetname-value)

它还有一些影响应用程序行为的设置。有关更多信息，请参阅[应用程序设置](#application-settings)。

有关 `request` 和 `response` 对象的更多详细信息，请参阅[请求](./api-reference-request.md)和[响应](./api-reference-response.md)。

## 属性

### app.locals

`app.locals` 对象是一个 JavaScript 对象，其属性是应用程序中的局部变量。一旦设置，`app.locals` 属性的值将在应用程序的整个生命周期内持续存在，而 `res.locals` 属性仅在请求的生命周期内有效。

你可以在应用程序内渲染的模板中访问局部变量。这对于向模板提供辅助函数以及应用程序级数据非常有用。

```javascript
// 在你的应用程序设置中
app.locals.title = 'My Awesome App';
app.locals.strftime = require('strftime');

// 在路由中，可以访问这些变量
app.get('/settings', (req, res) => {
  console.log(app.locals.title); // "My Awesome App"
  res.send('Settings page');
});
```

### app.mountpath

`app.mountpath` 属性包含挂载子应用时使用的一个或多个路径模式。

```javascript
const express = require('express');

const app = express(); // 主应用
const admin = express(); // 子应用

admin.get('/', (req, res) => {
  console.log(admin.mountpath); // /admin
  res.send('Admin Homepage');
});

app.use('/admin', admin); // 挂载子应用
```

## 事件

### 事件：'mount'

当子应用挂载到父应用上时，会触发 `mount` 事件。父应用会作为参数传递给回调函数。

```javascript
const admin = express();

admin.on('mount', (parent) => {
  console.log('Admin App Mounted');
  // parent 是主应用实例
  console.log(parent.mountpath); // undefined
});

admin.get('/', (req, res) => {
  res.send('Admin Homepage');
});

app.use('/admin', admin);
```

## 方法

<x-cards data-columns="2">
<x-card data-title="app.all()" data-icon="lucide:asterisk">用于在指定路径为所有 HTTP 请求方法加载中间件函数。</x-card>
<x-card data-title="app.delete()" data-icon="lucide:trash-2">将 HTTP DELETE 请求路由到指定路径，并使用指定的回调函数。</x-card>
<x-card data-title="app.disable()" data-icon="lucide:toggle-left">将布尔设置 name 设置为 false。</x-card>
<x-card data-title="app.disabled()" data-icon="lucide:x-circle">如果布尔设置 name 被禁用 (false)，则返回 true。</x-card>
<x-card data-title="app.enable()" data-icon="lucide:toggle-right">将布尔设置 name 设置为 true。</x-card>
<x-card data-title="app.enabled()" data-icon="lucide:check-circle">如果设置 name 被启用 (true)，则返回 true。</x-card>
<x-card data-title="app.engine()" data-icon="lucide:blinds">将给定的模板引擎回调注册为 ext。</x-card>
<x-card data-title="app.get()" data-icon="lucide:arrow-down-circle">返回设置 name 的值，或路由一个 HTTP GET 请求。</x-card>
<x-card data-title="app.listen()" data-icon="lucide:server">启动一个 UNIX 套接字并在给定路径上监听连接。</x-card>
<x-card data-title="app.param()" data-icon="lucide:link-2">为路由参数添加回调触发器。</x-card>
<x-card data-title="app.path()" data-icon="lucide:path">返回应用的规范路径。</x-card>
<x-card data-title="app.post()" data-icon="lucide:plus-circle">将 HTTP POST 请求路由到指定路径。</x-card>
<x-card data-title="app.put()" data-icon="lucide:arrow-up-circle">将 HTTP PUT 请求路由到指定路径。</x-card>
<x-card data-title="app.render()" data-icon="lucide:layout-template">渲染一个视图，并将渲染后的 HTML 字符串发送给回调函数。</x-card>
<x-card data-title="app.route()" data-icon="lucide:route">返回单个路由的实例，然后可用于处理 HTTP 动词。</x-card>
<x-card data-title="app.set()" data-icon="lucide:settings-2">将设置 name 赋值为 value。</x-card>
<x-card data-title="app.use()" data-icon="lucide:layers">挂载指定的中间件函数。</x-card>
</x-cards>

### app.all(path, callback [, callback ...])

此方法类似于标准的 `app.METHOD()` 方法，但它匹配所有 HTTP 动词。这对于为特定路径前缀或任意匹配项映射全局逻辑非常有用。

```javascript
app.all('/api/*', requireAuthentication);
```

### app.delete(path, callback [, callback ...])

将 HTTP DELETE 请求路由到指定路径，并使用指定的回调函数。

```javascript
app.delete('/user/:id', (req, res) => {
  // 删除用户的逻辑
  res.sendStatus(204);
});
```

### app.disable(name)

`app.set(name, false)` 的快捷方式。

```javascript
app.disable('x-powered-by');
```

### app.disabled(name)

如果布尔设置 `name` 为 `false`，则返回 `true`。

```javascript
if (app.disabled('trust proxy')) {
  console.log('Trust proxy is disabled.');
}
```

### app.enable(name)

`app.set(name, true)` 的快捷方式。

```javascript
app.enable('view cache');
```

### app.enabled(name)

如果设置 `name` 被启用 (`true`)，则返回 `true`。

```javascript
if (app.enabled('view cache')) {
  console.log('View caching is enabled.');
}
```

### app.engine(ext, callback)

将给定的模板引擎 `callback` 注册为 `ext`。默认情况下，Express 将根据文件扩展名 `require()` 引擎。例如，如果你尝试渲染一个“foo.ejs”文件，Express 将在内部调用以下内容：

```javascript
app.engine('ejs', require('ejs').__express);
```

对于那些不直接提供 `.__express` 的引擎，或者如果你希望将不同的扩展名映射到模板引擎，请使用此方法。

```javascript
app.engine('html', require('ejs').renderFile);
```

### app.get(name)

返回应用设置 `name` 的值。

```javascript
const trustProxy = app.get('trust proxy');
```

> **注意：** 此方法不应与执行路由的 `app.get(path, ...)` 混淆。

### app.get(path, callback [, callback ...])

将 HTTP GET 请求路由到指定路径，并使用指定的回调函数。

```javascript
app.get('/', (req, res) => {
  res.send('root');
});
```

### app.listen(port, [hostname], [backlog], [callback])

在指定的主机和端口上绑定并监听连接。此方法与 Node 的 `http.Server.listen()` 相同。

```javascript
const port = 3000;
app.listen(port, () => {
  console.log(`Express app listening on port ${port}`);
});
```

`express()` 返回的 `app` 是一个 JavaScript `Function`，旨在作为处理请求的回调函数传递给 Node 的 HTTP 服务器。

### app.param([name], callback)

为路由参数添加回调触发器，其中 `name` 是参数的名称或一个参数名称数组，`callback` 是回调函数。回调函数的参数是请求对象、响应对象、下一个中间件以及参数的值。

```javascript
app.param('user', (req, res, next, id) => {
  // 尝试从 User 模型中获取用户详细信息并将其附加到请求对象上
  User.find(id, (err, user) => {
    if (err) {
      next(err);
    } else if (user) {
      req.user = user;
      next();
    } else {
      next(new Error('failed to load user'));
    }
  });
});
```

### app.path()

返回应用的规范路径，这是一个字符串。这对于嵌套应用创建相对于其挂载点的路径非常有用。

```javascript
const app = express();
const blog = express();
const blogAdmin = express();

app.use('/blog', blog);
blog.use('/admin', blogAdmin);

console.log(app.path()); // ''
console.log(blog.path()); // '/blog'
console.log(blogAdmin.path()); // '/blog/admin'
```

### app.post(path, callback [, callback ...])

将 HTTP POST 请求路由到指定路径，并使用指定的回调函数。

```javascript
app.post('/profile', (req, res) => {
  // 创建个人资料的逻辑
  res.status(201).send('Profile created');
});
```

### app.put(path, callback [, callback ...])

将 HTTP PUT 请求路由到指定路径，并使用指定的回调函数。

```javascript
app.put('/user/:id', (req, res) => {
  // 更新用户的逻辑
  res.send(`User ${req.params.id} updated`);
});
```

### app.render(view, [locals], callback)

渲染一个 `view`，并将渲染后的 HTML 字符串发送给 `callback` 函数。`locals` 对象为视图提供属性。

```javascript
app.render('email', { name: 'John' }, (err, html) => {
  if (err) {
    console.error(err);
    return;
  }
  // 将渲染后的 HTML 作为电子邮件发送
  sendEmail(html);
});
```

### app.route(path)

返回单个路由的实例，然后你可以使用它来处理带有可选中间件的 HTTP 动词。使用 `app.route()` 可以避免重复的路由名称，从而减少拼写错误。

```javascript
app.route('/events')
  .all((req, res, next) => {
    // 首先为所有 HTTP 动词运行
    next();
  })
  .get((req, res) => {
    res.json(/* ... */);
  })
  .post((req, res) => {
    // ...
  });
```

### app.set(name, value)

将设置 `name` 赋值为 `value`。你可以存储任何你想要的值，但某些名称可用于配置服务器的行为。

```javascript
app.set('title', 'My Site');
app.get('title'); // "My Site"

app.set('trust proxy', true);
```

#### 应用程序设置

下表列出了应用程序设置。

| 设置 | 描述 |
|---|---|
| `case sensitive routing` | 为路由启用大小写敏感。默认禁用。 |
| `env` | 环境模式，默认为 `process.env.NODE_ENV` 或 "development"。 |
| `etag` | ETag 生成函数。默认为 `weak`。 |
| `jsonp callback name` | 指定默认的 JSONP 回调名称。默认为 `callback`。 |
| `query parser` | 查询字符串解析函数。可以是 `simple` (默认)、`extended` 或自定义函数。 |
| `strict routing` | 启用严格路由。启用后，路由器会将 `/foo` 和 `/foo/` 视为不同。默认禁用。 |
| `subdomain offset` | 为了访问子域名而需要从主机中移除的点分隔部分的数量。默认为 2。 |
| `trust proxy` | 启用反向代理支持。默认禁用。 |
| `view cache` | 启用视图模板编译缓存。在生产环境中默认启用。 |
| `view engine` | 省略时使用的默认引擎扩展名。 |
| `views` | 应用程序视图的一个目录或目录数组。默认为 `process.cwd() + '/views'`。 |

### app.use([path], callback [, callback ...])

在指定路径上挂载指定的中间件函数：当请求路径的基部与 `path` 匹配时，将执行该中间件函数。

```javascript
// 没有挂载路径的中间件，会对应用的每个请求执行
app.use((req, res, next) => {
  console.log('Time:', Date.now());
  next();
});

// 挂载在特定路径上的中间件
app.use('/user/:id', (req, res, next) => {
  console.log('Request Type:', req.method);
  next();
});

// 一个路由处理器
app.get('/user/:id', (req, res, next) => {
  res.send('USER');
});
```

---

接下来，了解代表 HTTP 请求的[请求](./api-reference-request.md)对象。
