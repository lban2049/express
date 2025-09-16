# 响应

`res` 对象表示 Express 应用在收到 HTTP 请求时发送的 HTTP 响应。在 Express 中，`res` 对象是 Node.js 自带的 `http.ServerResponse` 对象的增强版本，增加了额外的方法和属性，使构建 Web 应用更加容易。

该对象始终是传递给任何路由处理程序或中间件函数的第二个参数，通常命名为 `res`。它用于向客户端发送数据、设置响应标头、管理 Cookie 以及控制 HTTP 响应的其他方面。

有关传入 HTTP 请求的详细信息，请参阅 [Request](./api-reference-request.md) 对象文档。

## 方法

本节详细介绍了 Response 对象上可用的方法。

### res.append(field, [value])

将指定的 `value` 附加到 HTTP 响应标头 `field` 中。如果该标头尚未设置，则会创建它。`value` 可以是字符串或字符串数组。

**参数**

<x-field data-name="field" data-type="string" data-required="true" data-desc="标头字段的名称。"></x-field>
<x-field data-name="value" data-type="string | string[]" data-required="true" data-desc="要附加到标头的值。"></x-field>

**示例**

```javascript Appending Link Headers icon=logos:javascript
res.append('Link', ['<http://localhost/>', '<http://localhost:3000/>']);
// 将 Link 标头设置为：<http://localhost/>, <http://localhost:3000/>

res.append('Set-Cookie', 'foo=bar; Path=/; HttpOnly');
// 附加一个新的 Set-Cookie 指令
```

### res.attachment([filename])

将 `Content-Disposition` 标头设置为 “attachment”。如果提供了 `filename`，则会根据文件扩展名设置 `Content-Type`，并设置 `Content-Disposition` 标头的 `filename=` 参数。

**参数**

<x-field data-name="filename" data-type="string" data-required="false" data-desc="附件的可选文件名。"></x-field>

**示例**

```javascript Setting an Attachment icon=logos:javascript
// 提示用户下载文件
res.attachment();

// 提示用户下载具有特定名称的文件
res.attachment('path/to/logo.png');
```

### res.clearCookie(name, [options])

清除由 `name` 指定的 Cookie。这是通过将 Cookie 的过期日期设置为过去的时间来实现的。

**参数**

<x-field data-name="name" data-type="string" data-required="true" data-desc="要清除的 Cookie 的名称。"></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="一个选项对象，类似于 res.cookie()，但通常只使用 path。">
  <x-field data-name="path" data-type="string" data-default="/" data-desc="Cookie 的路径。"></x-field>
</x-field>

**示例**

```javascript Clearing a Cookie icon=logos:javascript
res.clearCookie('rememberme');
res.status(200).send('Cookie cleared');
```

### res.cookie(name, value, [options])

设置一个具有给定 `name` 和 `value` 的 Cookie。`value` 参数可以是一个字符串或一个对象，该对象将被序列化为 JSON。

**参数**

<x-field data-name="name" data-type="string" data-required="true" data-desc="Cookie 的名称。"></x-field>
<x-field data-name="value" data-type="string | object" data-required="true" data-desc="Cookie 的值。"></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="一个 Cookie 选项对象。">
  <x-field data-name="maxAge" data-type="number" data-desc="Cookie 的最大生命周期（以毫秒为单位）。它将被转换为 `expires`。"></x-field>
  <x-field data-name="signed" data-type="boolean" data-desc="如果为 true，则将使用 `cookieParser` 中间件的密钥对 Cookie 进行签名。"></x-field>
  <x-field data-name="path" data-type="string" data-default="/" data-desc="Cookie 的路径。"></x-field>
  <x-field data-name="expires" data-type="Date" data-desc="Cookie 的绝对过期日期。"></x-field>
  <x-field data-name="httpOnly" data-type="boolean" data-desc="如果为 true，则 Cookie 无法通过客户端 JavaScript 访问。"></x-field>
  <x-field data-name="secure" data-type="boolean" data-desc="如果为 true，则 Cookie 仅通过 HTTPS 发送。"></x-field>
</x-field>

**示例**

```javascript Setting a Cookie icon=logos:javascript
// 设置一个 15 分钟后过期的 Cookie
res.cookie('rememberme', '1', { maxAge: 900000, httpOnly: true });

// 设置一个签名的 Cookie
res.cookie('user', 'tj', { signed: true });
```

### res.download(path, [filename], [options], [callback])

将 `path` 处的文件作为“附件”传输，这将提示客户端下载该文件。此方法内部使用 `res.sendFile()`。

**参数**

<x-field data-name="path" data-type="string" data-required="true" data-desc="文件的完整路径。"></x-field>
<x-field data-name="filename" data-type="string" data-required="false" data-desc="下载的可选文件名。如果未提供，则从路径中推断。"></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="传递给 `res.sendFile()` 的选项对象。"></x-field>
<x-field data-name="callback" data-type="function" data-required="false" data-desc="一个可选的回调函数 `fn(err)`，在传输完成或出错时调用。"></x-field>

**示例**

```javascript Downloading a File icon=logos:javascript
res.download('/report-12345.pdf');

res.download('/report-12345.pdf', 'user-report.pdf', (err) => {
  if (err) {
    // 处理错误，但要检查 res.headersSent
  } else {
    // 减少下载积分等
  }
});
```

### res.format(object)

对请求的 `Accept` HTTP 标头执行内容协商。它使用 `req.accepts()` 根据可接受的类型为请求选择一个处理程序。

**参数**

<x-field data-name="object" data-type="object" data-required="true" data-desc="一个对象，其中键是 MIME 类型（或其简写），值是处理函数。"></x-field>

**示例**

```javascript Content Negotiation icon=logos:javascript
res.format({
  'text/plain': function(){
    res.send('hey');
  },

  'text/html': function(){
    res.send('<p>hey</p>');
  },

  'application/json': function(){
    res.send({ message: 'hey' });
  },

  default: function() {
    // 记录请求并以 406 响应
    res.status(406).send('Not Acceptable');
  }
});
```

### res.get(field)

返回由 `field` 指定的 HTTP 响应标头的值。

**参数**

<x-field data-name="field" data-type="string" data-required="true" data-desc="标头字段的名称。"></x-field>

**示例**

```javascript Getting a Header icon=logos:javascript
res.set('Content-Type', 'text/html');
const contentType = res.get('Content-Type'); // 'text/html'
```

### res.json([body])

发送一个 JSON 响应。此方法发送一个响应（具有正确的内容类型），该响应是使用 `JSON.stringify()` 转换为 JSON 字符串的参数。

**参数**

<x-field data-name="body" data-type="any" data-required="false" data-desc="要序列化为 JSON 的对象。"></x-field>

**示例**

```javascript Sending JSON icon=logos:javascript
res.json(null);
res.json({ user: 'tj' });
res.status(500).json({ error: 'message' });
```

### res.jsonp([body])

发送支持 JSONP 的 JSON 响应。此方法与 `res.json()` 相同，只是它选择了 JSONP 回调支持。

**示例**

```javascript Sending JSONP icon=logos:javascript
// 请求为 ?callback=foo
res.jsonp({ user: 'tj' });
// 响应正文将是：/**/ typeof foo === 'function' && foo({"user":"tj"});
```

### res.links(links)

连接作为参数属性提供的 `links`，以填充响应的 `Link` HTTP 标头字段。

**参数**

<x-field data-name="links" data-type="object" data-required="true" data-desc="一个对象，其中键是 `rel` 值，值是 URL。"></x-field>

**示例**

```javascript Setting Link Headers icon=logos:javascript
res.links({
  next: 'http://api.example.com/users?page=2',
  last: 'http://api.example.com/users?page=5'
});
```

### res.location(path)

将响应的 `Location` HTTP 标头设置为指定的 `path` 参数。

**参数**

<x-field data-name="path" data-type="string" data-required="true" data-desc="Location 标头的 URL 路径。"></x-field>

**示例**

```javascript Setting Location Header icon=logos:javascript
res.location('/foo/bar');
res.location('http://example.com');
```

### res.redirect([status,] path)

重定向到从指定 `path` 派生的 URL，并带有 HTTP 状态码 `status`。

**参数**

<x-field data-name="status" data-type="number" data-default="302" data-required="false" data-desc="重定向的 HTTP 状态码。"></x-field>
<x-field data-name="path" data-type="string" data-required="true" data-desc="要重定向到的 URL。"></x-field>

**示例**

```javascript Redirecting a Request icon=logos:javascript
// 默认 302 重定向
res.redirect('/foo/bar');

// 永久 301 重定向
res.redirect(301, 'http://example.com');

// 相对重定向
res.redirect('../login');
```

### res.render(view, [locals], [callback])

渲染一个 `view` 并将渲染后的 HTML 字符串发送给客户端。它使用为应用程序配置的模板引擎。

**参数**

<x-field data-name="view" data-type="string" data-required="true" data-desc="要渲染的视图文件的名称。"></x-field>
<x-field data-name="locals" data-type="object" data-required="false" data-desc="一个对象，其属性为视图定义了局部变量。"></x-field>
<x-field data-name="callback" data-type="function" data-required="false" data-desc="一个回调函数 `fn(err, html)`。如果提供，渲染后的 HTML 将传递给回调函数，而不是发送给客户端。"></x-field>

**示例**

```javascript Rendering a View icon=logos:javascript
// 将渲染后的视图发送给客户端
res.render('index');

// 向视图传递一个局部变量
res.render('user', { name: 'Tobi' }, (err, html) => {
  if (err) {
    // 处理错误
  } else {
    res.send(html);
  }
});
```

### res.send([body])

发送 HTTP 响应。`body` 参数可以是 `Buffer` 对象、`String`、对象、`Boolean` 或 `Array`。

**参数**

<x-field data-name="body" data-type="any" data-required="false" data-desc="响应的正文。"></x-field>

**示例**

```javascript Sending Various Responses icon=logos:javascript
res.send(Buffer.from('whoop'));
res.send({ some: 'json' });
res.send('<p>some html</p>');
res.status(404).send('Sorry, we cannot find that!');
```

### res.sendFile(path, [options], [callback])

传输给定 `path` 处的文件。根据文件名的扩展名设置 `Content-Type` 响应 HTTP 标头字段。

**参数**

<x-field data-name="path" data-type="string" data-required="true" data-desc="文件的路径。除非设置了 `root` 选项，否则必须是绝对路径。"></x-field>
<x-field data-name="options" data-type="object" data-required="false" data-desc="一个选项对象。">
  <x-field data-name="root" data-type="string" data-desc="相对文件名的根目录。"></x-field>
  <x-field data-name="headers" data-type="object" data-desc="与文件一起提供的标头对象。"></x-field>
  <x-field data-name="dotfiles" data-type="string" data-default="deny" data-desc="用于提供点文件的选项（'allow', 'deny', 'ignore'）。"></x-field>
</x-field>
<x-field data-name="callback" data-type="function" data-required="false" data-desc="一个回调函数 `fn(err)`。"></x-field>

**示例**

```javascript Sending a File icon=logos:javascript
res.sendFile(fileName, { root: path.join(__dirname, 'public') }, (err) => {
  if (err) {
    next(err);
  } else {
    console.log('Sent:', fileName);
  }
});
```

### res.sendStatus(statusCode)

将响应的 HTTP 状态码设置为 `statusCode`，并将注册的状态消息作为响应正文发送。

**参数**

<x-field data-name="statusCode" data-type="number" data-required="true" data-desc="一个 HTTP 状态码。"></x-field>

**示例**

```javascript Sending a Status Code icon=logos:javascript
res.sendStatus(200); // 等同于 res.status(200).send('OK')
res.sendStatus(403); // 等同于 res.status(403).send('Forbidden')
res.sendStatus(404); // 等同于 res.status(404).send('Not Found')
```

### res.set(field, [value])

将响应的 HTTP 标头 `field` 设置为 `value`。你也可以传递一个对象来一次性设置多个字段。

**参数**

<x-field data-name="field" data-type="string | object" data-required="true" data-desc="标头字段名称或字段-值对的对象。"></x-field>
<x-field data-name="value" data-type="string | string[]" data-required="false" data-desc="标头字段的值。"></x-field>

**示例**

```javascript Setting Response Headers icon=logos:javascript
res.set('Content-Type', 'text/plain');

res.set({
  'Accept': 'application/json',
  'X-API-Key': 'tobi'
});
```

### res.status(code)

设置响应的 HTTP 状态。它是 Node 的 `response.statusCode` 的可链接别名。

**参数**

<x-field data-name="code" data-type="number" data-required="true" data-desc="一个 3 位数的 HTTP 状态码。"></x-field>

**示例**

```javascript Setting the Status Code icon=logos:javascript
res.status(404).sendFile('/absolute/path/to/404.html');
```

### res.type(type)

将 `Content-Type` HTTP 标头设置为由 `type` 字符串决定的 MIME 类型。如果 `type` 包含 `/`，则直接设置。否则，它被视为文件扩展名。

**参数**

<x-field data-name="type" data-type="string" data-required="true" data-desc="文件扩展名或完整的 MIME 类型字符串。"></x-field>

**示例**

```javascript Setting the Content-Type icon=logos:javascript
res.type('.html');              // => 'text/html'
res.type('html');               // => 'text/html'
res.type('json');               // => 'application/json'
res.type('application/json');   // => 'application/json'
res.type('png');                // => 'image/png'
```

### res.vary(field)

将 `field` 添加到 `Vary` 响应标头。这用于通知缓存，响应依赖于此请求标头的值。

**参数**

<x-field data-name="field" data-type="string | string[]" data-required="true" data-desc="一个标头字段名称或名称数组。"></x-field>

**示例**

```javascript Setting the Vary Header icon=logos:javascript
// 响应根据 Accept-Encoding 标头而变化
res.vary('Accept-Encoding');
```