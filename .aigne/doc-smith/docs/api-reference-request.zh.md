# 请求

`req` 对象表示 HTTP 请求，并提供用于访问请求查询字符串、参数、正文、HTTP 标头等内容的属性。在 Express 应用程序中，此对象通常命名为 `req`，并作为第一个参数传递给中间件和路由处理程序。

从技术上讲，`req` 对象是 Node.js 的 `http.IncomingMessage` 原型的扩展，为方便在 Web 框架环境中使用而增强了额外的属性和方法。

有关 Express 如何处理路由并将请求定向到相应处理程序的详细信息，请参阅[路由指南](./guides-routing.md)。要了解如何制定和发送响应，请参阅[响应 API 参考](./api-reference-response.md)。

## 属性

`req` 对象包含多种属性，提供有关传入请求的信息。以下是常用属性的摘要。

| 属性 | 描述 |
|---|---|
| `req.path` | 包含请求 URL 的路径部分。 |
| `req.hostname` | 包含来自 "Host" HTTP 标头的主机名。 |
| `req.host` | 包含来自 "Host" HTTP 标头的主机（主机名和端口）。 |
| `req.protocol` | 请求协议字符串，`http` 或 `https`。 |
| `req.secure` | 一个布尔值，如果 `req.protocol` 为 `https`，则为 `true`。 |
| `req.ip` | 请求的远程 IP 地址。 |
| `req.ips` | 当启用 `trust proxy` 时，来自 `X-Forwarded-For` 标头的 IP 地址数组。 |
| `req.query` | 一个包含已解析查询字符串的对象，默认为 `{}`。 |
| `req.subdomains` | 请求域名中的子域数组。 |
| `req.fresh` | 一个布尔值，指示请求是否为“新”（缓存仍然有效）。 |
| `req.stale` | 一个布尔值，指示请求是否为“旧”（与 `req.fresh` 相反）。 |
| `req.xhr` | 一个布尔值，如果 `X-Requested-With` 标头为 “XMLHttpRequest”，则为 `true`。 |

### 示例：访问请求属性

```javascript Request Properties icon=logos:javascript
// 示例请求：GET https://api.example.co.uk/users/profile?active=true
// 标头：Host: api.example.co.uk, X-Requested-With: XMLHttpRequest

app.get('/users/profile', (req, res) => {
  console.log(req.path);       // "/users/profile"
  console.log(req.hostname);   // "api.example.co.uk"
  console.log(req.protocol);   // "https"
  console.log(req.secure);     // true
  console.log(req.query);      // { active: 'true' }
  console.log(req.subdomains); // ["api"]
  console.log(req.xhr);        // true
});
```
注意：`req.ip`、`req.ips`、`req.hostname` 和 `req.protocol` 等属性的行为可以通过应用程序的 `trust proxy` 设置进行配置。

## 方法

`req` 对象还提供了检查请求标头和内容特性的方法。

### req.get(name)

返回指定 HTTP 请求标头字段的值。`name` 不区分大小写。它也可用作 `req.header(name)`。

`Referrer` 和 `Referer` 字段可以互换使用。

```javascript req.get() Example icon=logos:javascript
// 获取 Content-Type 标头
const contentType = req.get('Content-Type');
// => "application/json"

// 获取 Referer 标头（处理两种拼写）
const referrer = req.get('Referrer');
// => "http://example.com/previous-page"

// 获取一个不存在的标头
const something = req.get('Something');
// => undefined
```

### req.accepts(type)

根据请求的 `Accept` HTTP 标头字段，检查指定的内容 `type` 是否可接受。它返回最佳匹配项，如果没有任何类型可接受，则返回 `false`。

`type` 值可以是单个 MIME 类型字符串、扩展名、逗号分隔的列表或数组。

```javascript req.accepts() Example icon=logos:javascript
// Accept 标头：text/html, application/json;q=0.9, image/webp, */*;q=0.8

// 检查单个类型
req.accepts('html');
// => "html"

// 检查类型列表
req.accepts(['json', 'text']);
// => "json"

// 检查不可接受的类型
req.accepts('image/png');
// => false
```

### req.is(type)

如果传入请求的 `Content-Type` HTTP 标头字段与给定的 MIME `type` 匹配，则返回匹配的内容类型。如果请求没有正文，则返回 `null`。否则，返回 `false`。

你可以在类型字符串中使用通配符 (`*`)。

```javascript req.is() Example icon=logos:javascript
// 请求的 Content-Type 为：text/html; charset=utf-8

req.is('html');
// => "html"

req.is('text/html');
// => "text/html"

req.is('text/*');
// => "text/html"

req.is('json');
// => false
```

### 其他接受方法

Express 提供了其他几种基于 `Accept-*` 标头进行内容协商的方法：

- `req.acceptsCharsets()`：检查指定的字符集是否可接受。
- `req.acceptsEncodings()`：检查指定的编码是否可接受。
- `req.acceptsLanguages()`：检查指定的语言是否可接受。

这些方法的工作方式与 `req.accepts()` 类似。

```javascript Acceptance Methods Example icon=logos:javascript
// Accept-Charset: utf-8, iso-8859-1;q=0.5
req.acceptsCharsets('utf-8', 'sjis');
// => "utf-8"

// Accept-Encoding: gzip, deflate
req.acceptsEncodings('gzip', 'br');
// => "gzip"

// Accept-Language: en;q=0.8, es
req.acceptsLanguages('es', 'en');
// => "es"
```

---

以上内容涵盖了 Express 请求对象的核心属性和方法。掌握这些知识后，你就可以有效地检查和处理传入的客户端请求。要了解如何构建和发送响应，请继续阅读[响应对象文档](./api-reference-response.md)。