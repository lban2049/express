# 响应

`res` 对象表示 Express 应用在收到 HTTP 请求时发送的 HTTP 响应。`res` 对象是 Node.js 自身的 `response` 对象的增强版本，支持其所有内置字段和方法。

在 Express 的上下文中，响应对象通常命名为 `res`。有关请求端的详细信息，请参阅[请求 (`req`) 文档](./api-reference-request.md)。

本文档详细介绍了 Express 应用中最常用的 `res` 对象的属性和方法。

## 属性

### res.app

此属性持有正在使用该中间件的 Express 应用实例的引用。它与[请求对象](./api-reference-request.md)中的 `req.app` 属性相同。

```javascript app.js icon=logos:javascript
app.get('/' (req, res) => {
  console.log(res.app.get('trust proxy')); // Access app settings
  res.send('Hello World!');
});
```

### res.headersSent

一个布尔属性，如果应用已发送响应的 HTTP 标头，则为 `true`。发送后，将无法再设置标头或状态码。

```javascript
app.get('/', (req, res) => {
  console.log(res.headersSent); // false
  res.send('OK');
  console.log(res.headersSent); // true
});
```

### res.locals

一个对象，包含作用域限定于当前请求的响应局部变量，因此仅在本次请求/响应周期（如有）中渲染的视图中可用。除此之外，此属性与 `app.locals` 相同。

此属性对于公开请求级别的信息（如请求路径名、已认证用户、用户设置等）非常有用。

```javascript
app.use((req, res, next) => {
  res.locals.user = req.user;
  res.locals.authenticated = !req.user.anonymous;
  next();
});
```

## 方法

### res.append(field, [value])

将指定的 `value` 附加到 HTTP 响应标头 `field`。如果该标头尚未设置，则会创建该标头并设置指定的值。

| Argument | Type | Description |
|---|---|---|
| `field` | `String` | 标头字段名称。 |
| `value` | `String` or `Array` | 要附加到标头的一个或多个值。 |

```javascript
res.append('Link', '<http://localhost/>');
// Sets 'Link' header to '<http://localhost/>'

res.append('Link', '<http://localhost:8080/>');
// Appends to 'Link' header: '<http://localhost/>, <http://localhost:8080/>'

res.append('Set-Cookie', 'foo=bar; Path=/; HttpOnly');
// Adds a new Set-Cookie header
```

### res.attachment([filename])

将 HTTP 响应的 `Content-Disposition` 标头字段设置为 “attachment”。如果提供了 `filename`，则会根据扩展名设置 `Content-Type`，并设置 `Content-Disposition` 字段的 `filename=` 参数。

```javascript
res.attachment();
// Content-Disposition: attachment

res.attachment('path/to/logo.png');
// Content-Disposition: attachment; filename="logo.png"
// Content-Type: image/png
```

### res.cookie(name, value, [options])

将名为 `name` 的 Cookie 设置为 `value`。`value` 参数可以是一个字符串或一个转换为 JSON 的对象。

`options` 参数是一个对象，可以包含以下属性：

| Property | Type | Description |
|---|---|---|
| `domain` | `String` | Cookie 的域名。默认为应用的域名。 |
| `expires` | `Date` | Cookie 的 GMT 过期日期。如果未指定或设置为 0，则创建一个会话 Cookie。 |
| `httpOnly` | `Boolean` | 将 Cookie 标记为只能由 Web 服务器访问。 |
| `maxAge` | `Number` | 一个方便的选项，用于设置相对于当前时间的过期时间（以毫秒为单位）。 |
| `path` | `String` | Cookie 的路径。默认为 “/”。 |
| `secure` | `Boolean` | 将 Cookie 标记为仅用于 HTTPS。 |
| `signed` | `Boolean` | 指示是否应对 Cookie 进行签名。需要 `cookie-parser` 中间件。 |
| `sameSite`| `Boolean` or `String` | `SameSite` `Set-Cookie` 属性的值。更多信息请参阅：[https://tools.ietf.org/html/draft-ietf-httpbis-rfc6265bis-03#section-4.1.2.7](https://tools.ietf.org/html/draft-ietf-httpbis-rfc6265bis-03#section-4.1.2.7) |

```javascript
// Sets a simple cookie
res.cookie('username', 'tobi', { expires: new Date(Date.now() + 900000), httpOnly: true });

// Sets a cookie with maxAge
res.cookie('cart', { items: [1,2,3] }, { maxAge: 900000 });
```

### res.clearCookie(name, [options])

清除由 `name` 指定的 Cookie。有关 `options` 对象的详细信息，请参阅 `res.cookie()`。

```javascript
res.clearCookie('username', { path: '/admin' });
```

### res.download(path, [filename], [options], [callback])

将 `path` 路径下的文件作为“附件”传输。通常，浏览器会提示用户下载。默认情况下，`Content-Disposition` 标头的 “filename=” 参数是 `path`（这可以通过 `filename` 参数覆盖）。

| Argument | Type | Description |
|---|---|---|
| `path` | `String` | 要下载的文件路径。 |
| `filename`| `String` | 为下载设置的可选文件名。 |
| `options` | `Object` | 传递给 `res.sendFile` 的可选对象。 |
| `callback` | `Function`| 可选的回调函数，在传输完成或出错时调用。 |

```javascript
res.download('/report-12345.pdf');

res.download('/report-12345.pdf', 'report.pdf');

res.download('/report-12345.pdf', 'report.pdf', function (err) {
  if (err) {
    // Handle error, but keep in mind the response may be partially sent
  } else {
    // Decrement a download credit, etc.
  }
});
```

### res.end()

结束响应过程。此方法实际上来自 Node 核心，特别是 `http.ServerResponse` 类，`res` 是该类的一个实例。

用于快速结束响应而不发送任何数据。如果需要响应数据，请使用 `res.send()` 或 `res.json()` 等方法。

```javascript
res.status(404).end();
```

### res.format(object)

对请求对象上的 `Accept` HTTP 标头（如果存在）执行内容协商。它使用 `req.accepts()` 根据可接受的类型为请求选择一个处理程序。

| Argument | Type | Description |
|---|---|---|
| `object` | `Object` | 一个对象，其中键是 MIME 类型，值是回调函数。 |

```javascript
res.format({
  'text/plain': function () {
    res.send('hey');
  },

  'text/html': function () {
    res.send('<p>hey</p>');
  },

  'application/json': function () {
    res.send({ message: 'hey' });
  },

  default: function () {
    // log the request and respond with 406
    res.status(406).send('Not Acceptable');
  }
});
```

### res.get(field)

返回由 `field` 指定的 HTTP 响应标头。匹配不区分大小写。

```javascript
const contentType = res.get('Content-Type');
// => "text/html; charset=utf-8"
```

### res.json([body])

发送 JSON 响应。此方法发送一个响应（具有正确的内容类型），该响应是使用 `JSON.stringify()` 将参数转换为 JSON 字符串的结果。

```javascript
res.json(null);
res.json({ user: 'tobi' });
res.status(500).json({ error: 'message' });
```

### res.jsonp([body])

发送支持 JSONP 的 JSON 响应。此方法与 `res.json()` 相同，只是它选择了 JSONP 回调支持。

```javascript
// With a request to /api/user?callback=my_cb
res.jsonp({ user: 'tobi' });
// => /**/ typeof my_cb === 'function' && my_cb({"user":"tobi"});
```

### res.links(links)

连接作为参数属性提供的 `links`，以填充响应的 `Link` HTTP 标头字段。

```javascript
res.links({
  next: 'http://api.example.com/users?page=2',
  last: 'http://api.example.com/users?page=5'
});

// Header becomes:
// Link: <http://api.example.com/users?page=2>; rel="next", <http://api.example.com/users?page=5>; rel="last"
```

### res.location(path)

将响应的 `Location` HTTP 标头设置为指定的 `path` 参数。

```javascript
res.location('/foo/bar');
res.location('http://example.com');
```

### res.redirect([status], path)

重定向到从指定 `path` 派生的 URL，HTTP 状态码为 `status`。

| Argument | Type | Description |
|---|---|---|
| `status` | `Number` | HTTP 状态码。默认为 `302` “Found”。 |
| `path` | `String` | 要重定向到的 URL 路径。 |

```javascript
res.redirect('/foo/bar');
res.redirect('http://example.com');
res.redirect(301, 'http://example.com');
```

### res.render(view, [locals], [callback])

渲染一个 `view` 并将渲染后的 HTML 字符串发送给客户端。 

| Argument | Type | Description |
|---|---|---|
| `view` | `String` | 要渲染的视图文件的路径。 |
| `locals` | `Object` | 一个对象，其属性为视图定义了局部变量。 |
| `callback` | `Function`| 一个回调函数。如果提供，该方法会将渲染后的 HTML 返回给回调函数。 |

```javascript
// send the rendered view to the client
res.render('user', { name: 'Tobi' });

// if a callback is specified, the rendered HTML string is passed to it
res.render('user', { name: 'Tobi' }, function (err, html) {
  if (err) {
    // handle error
  } else {
    res.send(html);
  }
});
```

### res.send([body])

发送 HTTP 响应。`body` 参数可以是 `Buffer` 对象、`String`、`object`、`Boolean` 或 `Array`。

```javascript
res.send(Buffer.from('whoop'));
res.send({ some: 'json' });
res.send('<p>some html</p>');
res.status(404).send('Sorry, we cannot find that!');
```

### res.sendFile(path, [options], [callback])

传输给定 `path` 处的文件。根据文件名的扩展名设置 `Content-Type` 响应 HTTP 标头字段。

| Argument | Type | Description |
|---|---|---|
| `path` | `String` | 必须是文件的绝对路径。 |
| `options`| `Object` | 一个包含选项的对象。见下文。 |
| `callback`| `Function`| 一个回调函数，在传输完成或出错时调用。 |

常用选项包括：
- `root`: 用于解析 `path` 的根目录。
- `maxAge`: 设置 `Cache-Control` 的 max-age 指令（以毫秒为单位）。
- `headers`: 一个与文件一起提供的 HTTP 标头对象。

```javascript
app.get('/file/:name', function (req, res, next) {
  var options = {
    root: path.join(__dirname, 'public'),
    dotfiles: 'deny',
    headers: {
      'x-timestamp': Date.now(),
      'x-sent': true
    }
  }

  var fileName = req.params.name
  res.sendFile(fileName, options, function (err) {
    if (err) {
      next(err)
    } else {
      console.log('Sent:', fileName)
    }
  })
})
```

### res.sendStatus(statusCode)

将响应的 HTTP 状态码设置为 `statusCode`，并将注册的状态消息作为文本响应体发送。

```javascript
res.sendStatus(200); // equivalent to res.status(200).send('OK')
res.sendStatus(403); // equivalent to res.status(403).send('Forbidden')
res.sendStatus(404); // equivalent to res.status(404).send('Not Found')
```

### res.set(field, [value])

将响应的 HTTP 标头 `field` 设置为 `value`。要一次设置多个字段，请传递一个对象作为参数。

此方法也别名为 `res.header(field, [value])`。

```javascript
res.set('Content-Type', 'text/plain');

res.set({
  'Content-Type': 'text/plain',
  'Content-Length': '123',
  'ETag': '12345'
});
```

### res.status(code)

设置响应的 HTTP 状态。它是 Node 的 `response.statusCode` 的可链式调用的别名。

```javascript
res.status(404).send('File not found.');
```

### res.type(type)

将 `Content-Type` HTTP 标头设置为由指定的 `type` 确定的 MIME 类型。如果 `type` 包含 `/`，则直接设置。否则，它被视为文件扩展名，并查找相应的 MIME 类型。

此方法也别名为 `res.contentType(type)`。

```javascript
res.type('.html');              // => 'text/html'
res.type('html');               // => 'text/html'
res.type('json');               // => 'application/json'
res.type('application/json');   // => 'application/json'
res.type('png');                // => 'image/png'
```

### res.vary(field)

将该字段添加到 `Vary` 响应标头中（如果尚不存在）。缓存使用此标头来确定是否可以使用缓存的响应，而不是从源服务器请求新的响应。

```javascript
res.vary('User-Agent').render('docs');
```

---

在对 `res` 对象有了扎实的理解之后，您现在已经具备了向客户端发送各种响应的能力。要精通 Express 路由，下一步是探索[路由器](./api-reference-router.md)，它允许进行模块化和可扩展的路由处理。
