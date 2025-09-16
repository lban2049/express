# Request

`req` 对象表示 HTTP 请求，并具有请求查询字符串、参数、正文、HTTP 标头等属性。在此文档中，`req` 是传递给中间件函数或路由处理程序的请求对象的常规名称。默认情况下，Express 通过添加有用的属性和方法来增强 Node 的 `http.IncomingMessage`。

此对象允许你检查来自客户端的传入数据，包括 URL 参数、查询字符串、POST 正文和 HTTP 标头。有关 Express 如何将数据发送回客户端的详细信息，请参阅 [Response](./api-reference-response.md) 文档。

## 属性

本节详细介绍了请求对象上可用的属性。

### req.app

此属性持有对正在使用中间件的 Express 应用程序实例的引用。它对于在路由处理程序中访问应用程序级别的设置很有用。

```javascript app.js
app.get('/view-settings', (req, res) => {
  const trustProxy = req.app.get('trust proxy');
  res.send(`Trust Proxy setting is: ${trustProxy}`);
});
```

### req.baseUrl

路由器实例挂载的 URL 路径。`req.baseUrl` 类似于 `app.mountpath`，不同之处在于 `app.mountpath` 返回匹配的路径模式。

### req.body

包含在请求正文中提交的数据的键值对。默认情况下，它为 `undefined`，并在你使用诸如 `express.json()` 或 `express.urlencoded()` 之类的正文解析中间件时填充。

### req.cookies

当使用 cookie-parser 中间件时，此属性是一个包含请求发送的 cookie 的对象。如果请求不包含 cookie，则默认为 `{}`。

### req.fresh

指示请求是否为“新”的。它与 `req.stale` 相反。如果客户端的缓存仍然有效，则为 `true`。这是通过比较请求的 `If-None-Match` / `If-Modified-Since` 标头与响应的 `ETag` / `Last-Modified` 标头来确定的。

```javascript icon=logos:javascript
// 如果客户端拥有最新版本，则返回 true
if (req.fresh) {
  res.sendStatus(304); // 未修改
} else {
  // 发送资源
  res.send(resource);
}
```

### req.host

包含从 `Host` HTTP 标头派生的主机。当启用 `trust proxy` 设置时，此属性将改用 `X-Forwarded-Host` 标头中的值（如果存在）。

```javascript icon=logos:javascript
// Host: "example.com:3000"
console.log(req.host); // "example.com:3000"
```

### req.hostname

包含从 `Host` HTTP 标头派生的主机名。这是 `req.host` 去掉端口号后的部分。当启用 `trust proxy` 设置时，此属性将改用 `X-Forwarded-Host` 标头中的值（如果存在）。

```javascript icon=logos:javascript
// Host: "example.com:3000"
console.log(req.hostname); // "example.com"
```

### req.ip

包含请求的远程 IP 地址。当启用 `trust proxy` 设置时，此属性的值派生自 `X-Forwarded-For` 标头中最左边的条目。

### req.ips

当 `trust proxy` 设置为 true 时，此属性包含 `X-Forwarded-For` 请求标头中指定的 IP 地址数组。否则，它包含一个空数组。

### req.method

请求的 HTTP 方法，大写形式。例如：`GET`、`POST`、`PUT`。

### req.originalUrl

此属性与 `req.url` 非常相似；但是，它保留了原始请求 URL，允许你为了内部路由目的自由重写 `req.url`。例如，`app.use()` 的“挂载”功能将重写 `req.url` 以去除挂载点。

### req.params

一个包含映射到命名路由“参数”的属性的对象。例如，如果你有路由 `/user/:name`，那么 `name` 属性可以通过 `req.params.name` 获得。

### req.path

包含请求 URL 的路径部分。这派生自 `url.parse(req.url).pathname`。

```javascript icon=logos:javascript
// 请求 http://example.com/users?sort=desc
console.log(req.path); // "/users"
```

### req.protocol

包含请求协议字符串，`http` 或 `https`。当启用 `trust proxy` 设置时，它将信任 `X-Forwarded-Proto` 标头并使用其值。

### req.query

此属性是一个对象，其中包含路由中每个查询字符串参数的属性。如果没有查询字符串，它是一个空对象 `{}`。此属性由“query parser”应用程序设置填充。

```javascript icon=logos:javascript
// GET /search?q=tobi+ferret
req.query.q
// => "tobi ferret"
```

### req.route

包含当前匹配的路由，一个字符串。

### req.secure

一个布尔值，如果建立了 TLS 连接（`req.protocol` 为 `https`），则为 `true`，否则为 `false`。

### req.stale

指示请求是否为“旧”的。它与 `req.fresh` 相反。

### req.subdomains

请求域名中的子域数组。应用程序属性 `subdomain offset` 用于确定子域段的起始位置。

```javascript icon=logos:javascript
// Host: "tobi.ferrets.example.com"
// 默认 'subdomain offset' 为 2
console.log(req.subdomains); // ['ferrets', 'tobi']
```

### req.xhr

一个布尔属性，如果请求的 `X-Requested-With` 标头字段为 `XMLHttpRequest`，则为 `true`，表示该请求是由 jQuery 等客户端库发出的。

## 方法

本节详细介绍了请求对象上可用的方法。

### req.accepts(types)

根据请求的 `Accept` HTTP 标头字段，检查指定的内容类型是否可接受。该方法返回最佳匹配，如果指定的内容类型都不可接受，则返回 `undefined`（在这种情况下，你应该以 `406 "Not Acceptable"` 响应）。

<x-field data-name="types" data-type="String|Array" data-required="true" data-desc="单个 MIME 类型字符串、像 'html' 这样的扩展名、逗号分隔的列表或类型数组。"></x-field>

**返回**

<x-field data-name="bestMatch" data-type="String|undefined" data-desc="最佳匹配的内容类型，如果未找到匹配项，则为 undefined。"></x-field>

**示例**

```javascript 带有 Accept 标头的请求 icon=logos:javascript
// Accept: text/html
req.accepts('html');
// => "html"

// Accept: text/*, application/json
req.accepts('json');
// => "json"

req.accepts(['json', 'text']);
// => "json"

req.accepts('image/png');
// => undefined
```

### req.acceptsCharsets(charsets)

根据请求的 `Accept-Charset` HTTP 标头字段，检查指定的字符集是否可接受。

### req.acceptsEncodings(encodings)

根据请求的 `Accept-Encoding` HTTP 标头字段，检查指定的编码是否可接受。

### req.acceptsLanguages(languages)

根据请求的 `Accept-Language` HTTP 标头字段，检查指定的语言是否可接受。

### req.get(name)

返回指定的 HTTP 请求标头字段。`Referrer` 和 `Referer` 字段是可互换的。此方法也别名为 `req.header(name)`。

<x-field data-name="name" data-type="String" data-required="true" data-desc="HTTP 标头字段的名称。"></x-field>

**返回**

<x-field data-name="headerValue" data-type="String|undefined" data-desc="标头字段的值，如果未设置，则为 undefined。"></x-field>

**示例**

```javascript icon=logos:javascript
req.get('Content-Type');
// => "text/plain"

req.get('Referrer');
// => "http://example.com/"
```

### req.is(types)

如果传入请求的 `Content-Type` HTTP 标头字段与 `type` 参数指定的 MIME 类型匹配，则返回匹配的内容类型。如果请求没有正文，则返回 `null`。否则返回 `false`。

<x-field data-name="types" data-type="String|Array" data-required="true" data-desc="单个 MIME 类型字符串、扩展名或类型数组。"></x-field>

**返回**

<x-field data-name="match" data-type="String|false|null" data-desc="匹配的类型，如果不匹配则为 false，如果没有正文则为 null。"></x-field>

**示例**

```javascript 带有 Content-Type 标头的请求 icon=logos:javascript
// With Content-Type: text/html; charset=utf-8
req.is('html');        // => "html"
req.is('text/html');   // => "text/html"
req.is('text/*');      // => "text/*"

// 当 Content-Type 为 application/json 时
req.is('json');        // => "json"
req.is('html');        // => false
```

### req.range(size, [options])

解析 `Range` HTTP 请求标头。`size` 参数是资源的最大大小。

<x-field data-name="size" data-type="Number" data-required="true" data-desc="所请求资源的总大小。"></x-field>
<x-field data-name="options" data-type="Object" data-required="false" data-desc="可选的配置对象。">
  <x-field data-name="combine" data-type="Boolean" data-default="false" data-desc="设置为 true 以合并重叠和相邻的范围。"></x-field>
</x-field>

**返回**

- 如果 `Range` 标头不存在，则为 `undefined`。
- 如果范围不可满足，则为 `-1`。
- 如果标头语法无效，则为 `-2`。
- 一个范围数组，其中每个元素都是具有 `start` 和 `end` 属性的对象。该数组还有一个 `type` 属性，通常为 `"bytes"`。

**示例**

```javascript icon=logos:javascript
// Range 标头示例：bytes=0-50
const ranges = req.range(1000);

if (ranges && ranges.type === 'bytes') {
  // ranges[0] 将是 { start: 0, end: 50 }
  // 发送回资源的指定范围。
}
```

---

现在你已经了解了请求对象，请继续阅读 [Response](./api-reference-response.md) 文档，以学习如何构建响应并将其发送给客户端。