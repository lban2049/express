# 发行历史

本文档详细记录了 Express 各个版本的变更、新功能和错误修复。它是一份宝贵的资源，可用于追踪框架的演变、理解更新的影响以及为迁移做准备。

## 5.1.0 / 2025-03-31

* 在 `res.send()` 中添加对 `Uint8Array` 的支持
* 在 `res.sendFile()` 中添加对 ETag 选项的支持
* 在 `res.links()` 中添加对具有相同 rel 的多个链接的支持
* 在 package.json 中添加 funding 字段
* perf: 使用循环处理 acceptParams
* refactor: 为内置的 node 模块导入添加前缀
* deps: 移除 `setprototypeof`
* deps: 移除 `safe-buffer`
* deps: 移除 `utils-merge`
* deps: 移除 `methods`
* deps: 移除 `depd`
* deps: `debug@^4.4.0`
* deps: `body-parser@^2.2.0`
* deps: `router@^2.2.0`
* deps: `content-type@^1.0.5`
* deps: `finalhandler@^2.1.0`
* deps: `qs@^6.14.0`
* deps: `server-static@2.2.0`
* deps: `type-is@2.0.1`

## 5.0.1 / 2024-10-08

* 更新 `cookie` semver 锁以解决 [CVE-2024-47764](https://nvd.nist.gov/vuln/detail/CVE-2024-47764) 问题

## 5.0.0 / 2024-09-10

* 移除：
  - `path-is-absolute` 依赖项 - 改用 `path.isAbsolute`
* 重大变更：
  * `res.status()` 只接受整数，且输入值必须大于 99 且小于 1000
    * 对于超出此范围的输入，将抛出 `RangeError: Invalid status code: ${code}. Status code must be greater than 99 and less than 1000.`
    * 对于非整数输入，将抛出 `TypeError: Invalid status code: ${code}. Status code must be an integer.`
  * deps: send@1.0.0
  * `res.redirect('back')` 和 `res.location('back')` 不再是受支持的魔法字符串，请显式使用 `req.get('Referrer') || '/'`。
* 变更：
  - `res.clearCookie` 将忽略用户提供的 `maxAge` 和 `expires` 选项
* deps: cookie-signature@^1.2.1
* deps: debug@4.3.6
* deps: merge-descriptors@^2.0.0
* deps: serve-static@^2.1.0
* deps: qs@6.13.0
* deps: accepts@^2.0.0
* deps: mime-types@^3.0.0
  - `application/javascript` => `text/javascript`
* deps: type-is@^2.0.0
* deps: content-disposition@^1.0.0
* deps: finalhandler@^2.0.0
* deps: fresh@^2.0.0
* deps: body-parser@^2.0.1
* deps: send@^1.1.0

## 5.0.0-beta.3 / 2024-03-25

此版本包含了 4.19.1 之后到 4.19.2 之前的所有变更。

## 5.0.0-beta.2 / 2024-03-20

此版本包含了 4.17.2 之后到 4.19.1 之前的所有变更。

## 5.0.0-beta.1 / 2022-02-14

这是 Express 5.0 的第一个 beta 版本，基于 4.17.2，并包含了 5.0.0-alpha.8 的变更。

  * 变更：
    - “查询解析器”的默认设置改为 `'simple'`
    - 要求 Node.js 4+
    - 使用 `mime-types` 进行文件到内容类型的映射
  * deps: array-flatten@3.0.0
  * deps: body-parser@2.0.0-beta.1
    - `req.body` 不再总是初始化为 `{}`
    - `urlencoded` 解析器现在将 `extended` 默认设置为 `false`
    - 使用 `on-finished` 来确定请求体何时被读取
  * deps: router@2.0.0-beta.1
    - 添加新的 `?`、`*` 和 `+` 参数修饰符
    - 内部化私有 `router.process_params` 方法
    - 匹配组表达式仅为 RegExp 语法
    - 命名匹配组在 `req.params` 中不再可通过位置访问
    - 正则表达式只能在匹配组中使用
    - 移除 `debug` 依赖项
    - 移除了特殊的 `*` 路径段行为
    - deps: array-flatten@3.0.0
    - deps: parseurl@~1.3.3
    - deps: path-to-regexp@3.2.0
    - deps: setprototypeof@1.2.0
  * deps: send@1.0.0-beta.1
    - 将 `dotfiles` 选项的默认值更改为 `'ignore'`
    - 移除 `hidden` 选项；改用 `dotfiles` 选项
    - 使用 `mime-types` 进行文件到内容类型的映射
    - deps: debug@3.1.0
  * deps: serve-static@2.0.0-beta.1
    - 将 `dotfiles` 选项的默认值更改为 `'ignore'`
    - 移除 `hidden` 选项；改用 `dotfiles` 选项
    - 使用 `mime-types` 进行文件到内容类型的映射
    - 移除 `express.static.mime` 导出；改用 `mime-types` 包
    - deps: send@1.0.0-beta.1

## 5.0.0-alpha.8 / 2020-03-25

这是 Express 5.0 的第八个 alpha 版本，基于 4.17.1，并包含了 5.0.0-alpha.7 的变更。

## 5.0.0-alpha.7 / 2018-10-26

这是 Express 5.0 的第七个 alpha 版本，基于 4.16.4，并包含了 5.0.0-alpha.6 的变更。

此 alpha 版本的主要变更是，在路由器中对返回和拒绝的 Promise 提供了基本支持。

  * 移除：
    - `path-to-regexp` 依赖项
  * deps: debug@3.1.0
    - 添加 `DEBUG_HIDE_DATE` 环境变量
    - 将计时器从全局改为每个命名空间
    - 更改非 TTY 日期格式
    - 移除对 `DEBUG_FD` 环境变量的支持
    - 支持 256 种命名空间颜色
  * deps: router@2.0.0-alpha.1
    - 添加对返回和拒绝的 Promise 的基本支持
    - 修复 `Router` 构造函数的 JSDoc
    - deps: debug@3.1.0
    - deps: parseurl@~1.3.2
    - deps: setprototypeof@1.1.0
    - deps: utils-merge@1.0.1

## 5.0.0-alpha.6 / 2017-09-24

这是 Express 5.0 的第六个 alpha 版本，基于 4.15.5，并包含了 5.0.0-alpha.5 的变更。

  * 移除：
    - `res.redirect(url, status)` 签名 - 改用 `res.redirect(status, url)`
    - `res.send(status, body)` 签名 - 改用 `res.status(status).send(body)`
  * deps: router@~1.3.1
    - deps: debug@2.6.8

## 5.0.0-alpha.5 / 2017-03-06

这是 Express 5.0 的第五个 alpha 版本，基于 4.15.2，并包含了 5.0.0-alpha.4 的变更。

## 5.0.0-alpha.4 / 2017-03-01

这是 Express 5.0 的第四个 alpha 版本，基于 4.15.0，并包含了 5.0.0-alpha.3 的变更。

  * 移除：
    - 移除 Express 3.x 中间件的错误存根
  * deps: router@~1.3.0
    - 添加 `next("router")` 以退出路由器
    - 修复 `router.use` 跳过请求路由未处理的情况
    - 当 `req.url` 未设置时跳过路由
    - 在路径调试中使用 `%o` 来区分类型
    - deps: debug@2.6.1
    - deps: setprototypeof@1.0.3
    - perf: 为 `*` 路由添加快速匹配路径

## 5.0.0-alpha.3 / 2017-01-28

这是 Express 5.0 的第三个 alpha 版本，基于 4.14.1，并包含了 5.0.0-alpha.2 的变更。

  * 移除：
    - `res.json(status, obj)` 签名 - 改用 `res.status(status).json(obj)`
    - `res.jsonp(status, obj)` 签名 - 改用 `res.status(status).jsonp(obj)`
    - `res.vary()`（无参数）-- 提供字段名作为参数
  * deps: array-flatten@2.1.1
  * deps: path-is-absolute@1.0.1
  * deps: router@~1.1.5
    - deps: array-flatten@2.0.1
    - deps: methods@~1.1.2
    - deps: parseurl@~1.3.1
    - deps: setprototypeof@1.0.2

## 5.0.0-alpha.2 / 2015-07-06

这是 Express 5.0 的第二个 alpha 版本，基于 4.13.1，并包含了 5.0.0-alpha.1 的变更。

  * 移除：
    - `app.param(fn)`
    - `req.param()` -- 改用 `req.params`、`req.body` 或 `req.query`
  * 变更：
    - `res.render` 回调总是异步的，即使对于同步视图引擎也是如此
    - `app.param(name, fn)` 中 `name` 的前导 `:` 字符将不再被移除
    - 使用 `router` 模块进行路由
    - 使用 `path-is-absolute` 模块进行绝对路径检测

## 5.0.0-alpha.1 / 2014-11-06

这是 Express 5.0 的第一个 alpha 版本，基于 4.10.1。

  * 移除：
    - `app.del` - 改用 `app.delete`
    - `req.acceptsCharset` - 改用 `req.acceptsCharsets`
    - `req.acceptsEncoding` - 改用 `req.acceptsEncodings`
    - `req.acceptsLanguage` - 改用 `req.acceptsLanguages`
    - `res.json(obj, status)` 签名 - 改用 `res.json(status, obj)`
    - `res.jsonp(obj, status)` 签名 - 改用 `res.jsonp(status, obj)`
    - `res.send(body, status)` 签名 - 改用 `res.send(status, body)`
    - `res.send(status)` 签名 - 改用 `res.sendStatus(status)`
    - `res.sendfile` - 改用 `res.sendFile`
    - `express.query` 中间件
  * 变更：
    - `req.host` 现在返回主机（`hostname:port`）- 仅需主机名时请使用 `req.hostname`
    - `req.query` 现在是一个 getter，而不是一个普通属性
  * 新增：
    - `app.router` 是对基础路由器的引用

# 版本 4

## 4.20.0 / 2024-09-10

  * deps: serve-static@0.16.0
    * 重定向时移除 HTML 中的链接渲染
  * deps: send@0.19.0
    * 重定向时移除 HTML 中的链接渲染
  * deps: body-parser@0.6.0
    * 添加 `depth` 选项以自定义解析器的深度级别
    * 重要提示：解析 URL 编码数据的默认 `depth` 级别现在是 `32`（之前是 `Infinity`）
  * 使用 `res.redirect` 时移除 HTML 中的链接渲染
  * deps: path-to-regexp@0.1.10
    - 在使用正则表达式的路由中，添加了对命名匹配组的支持
    - 为未定义正则表达式的参数添加了回溯保护
  * deps: encodeurl@~2.0.0
    - 移除了对 `\`、`|` 和 `^` 的编码，以更好地符合 URL 规范
  * 弃用向 `res.clearCookie` 传递 `options.maxAge` 和 `options.expires`
    - 在 v5 中将被忽略，clearCookie 将设置一个过期时间在过去的 cookie，以指示客户端删除该 cookie

## 4.19.2 / 2024-03-25

  * 改进了对开放重定向白名单绕过问题的修复

## 4.19.1 / 2024-03-20

  * 通过新的编码处理检查，允许向 res.location 传递非字符串

## 4.19.0 / 2024-03-20

  * 防止因 encodeurl 导致的开放重定向白名单绕过问题
  * deps: cookie@0.6.0

## 4.18.3 / 2024-02-29

  * 修复了没有方法的请求的路由问题
  * deps: body-parser@1.20.2
    - 修复了 Node.js 19+ 上严格 JSON 错误信息的问题
    - deps: content-type@~1.0.5
    - deps: raw-body@2.5.2
  * deps: cookie@0.6.0
    - 添加 `partitioned` 选项

## 4.18.2 / 2022-10-08

  * 修复了在单个路由中路由大型堆栈的回归问题
  * deps: body-parser@1.20.1
    - deps: qs@6.11.0
    - perf: 移除不必要的对象克隆
  * deps: qs@6.11.0

## 4.18.1 / 2022-04-29

  * 修复了在处理大量同步路由时挂起的问题

## 4.18.0 / 2022-04-25

  * 为 `res.download` 添加 “root” 选项
  * 在 `res.download` 中允许不带 `filename` 的 `options`
  * 弃用向 `res.status` 传递字符串和非整数参数
  * 修复 `res.cookie` 中 `null`/`undefined` 作为 `maxAge` 的行为
  * 修复处理非常大的同步中间件堆栈的问题
  * 通过 `app.set`/`app.get` 忽略设置中的 `Object.prototype` 值
  * 在 `res.format` 中使用与类型相同的参数调用 `default`
  * 为 `res.format` 错误使用 `http-errors`
  * deps: body-parser@1.20.0
    - 修复了在 `strict` 模式下解析 JSON 空白字符的错误信息
    - 修复了当 inflated body 超过限制时的内部错误
    - 防止异步钩子上下文丢失
    - 防止在请求已被读取时挂起
    - deps: depd@2.0.0
    - deps: http-errors@2.0.0
    - deps: on-finished@2.4.1
    - deps: qs@6.10.3
    - deps: raw-body@2.5.1
  * deps: cookie@0.5.0
    - 添加 `priority` 选项
    - 修复 `expires` 选项以拒绝无效日期
  * deps: depd@2.0.0
    - 使用 `Function` 构造函数替换内部的 `eval` 用法
    - 在 `process` 上使用实例方法检查监听器
  * deps: finalhandler@1.2.0
    - 移除会破坏响应的 set content headers
    - deps: on-finished@2.4.1
    - deps: statuses@2.0.1
  * deps: on-finished@2.4.1
    - 防止异步钩子上下文丢失
  * deps: qs@6.10.3
  * deps: send@0.18.0
    - 修复了发出的 416 错误缺少 headers 属性的问题
    - 限制为 304 响应移除的标头
    - deps: depd@2.0.0
    - deps: destroy@1.2.0
    - deps: http-errors@2.0.0
    - deps: on-finished@2.4.1
    - deps: statuses@2.0.1
  * deps: serve-static@1.15.0
    - deps: send@0.18.0
  * deps: statuses@2.0.1
    - 移除代码 306
    - 将 `425 Unordered Collection` 重命名为标准的 `425 Too Early`

## 4.17.3 / 2022-02-16

  * deps: accepts@~1.3.8
    - deps: mime-types@~2.1.34
    - deps: negotiator@0.6.3
  * deps: body-parser@1.19.2
    - deps: bytes@3.1.2
    - deps: qs@6.9.7
    - deps: raw-body@2.4.3
  * deps: cookie@0.4.2
  * deps: qs@6.9.7
    * 修复处理 `__proto__` 键的问题
  * pref: 移除不必要的正则表达式以信任代理

## 4.17.2 / 2021-12-16

  * 修复 `res.jsonp` 中对 `undefined` 的处理
  * 修复启用 `"json escape"` 时对 `undefined` 的处理
  * 修复使用未锚定的 `RegExp` 时中间件执行不正确的问题
  * 修复 `res.jsonp(obj, status)` 的弃用消息
  * 修复 `res.is` JSDoc 中的拼写错误
  * deps: body-parser@1.19.1
    - deps: bytes@3.1.1
    - deps: http-errors@1.8.1
    - deps: qs@6.9.6
    - deps: raw-body@2.4.2
    - deps: safe-buffer@5.2.1
    - deps: type-is@~1.6.18
  * deps: content-disposition@0.5.4
    - deps: safe-buffer@5.2.1
  * deps: cookie@0.4.1
    - 修复 `maxAge` 选项以拒绝无效值
  * deps: proxy-addr@~2.0.7
    - 使用 `req.socket` 替代已弃用的 `req.connection`
    - deps: forwarded@0.2.0
    - deps: ipaddr.js@1.9.1
  * deps: qs@6.9.6
  * deps: safe-buffer@5.2.1
  * deps: send@0.17.2
    - deps: http-errors@1.8.1
    - deps: ms@2.1.3
    - pref: 忽略空的 http 令牌
  * deps: serve-static@1.14.2
    - deps: send@0.17.2
  * deps: setprototypeof@1.2.0

## 4.17.1 / 2019-05-25

  * 撤销“改进 `res.status` 中 `null`/`undefined` 的错误消息”

## 4.17.0 / 2019-05-16

  * 添加 `express.raw` 以将请求体解析为 `Buffer`
  * 添加 `express.text` 以将请求体解析为字符串
  * 改进 `res.sendFile` 中非字符串的错误消息
  * 改进 `res.status` 中 `null`/`undefined` 的错误消息
  * 支持 `X-Forwarded-Host` 中的多个主机
  * deps: accepts@~1.3.7
  * deps: body-parser@1.19.0
    - 添加 MIK 编码
    - 添加 PB 级（`pb`）支持
    - 修复解析索引后的数组括号问题
    - deps: bytes@3.1.0
    - deps: http-errors@1.7.2
    - deps: iconv-lite@0.4.24
    - deps: qs@6.7.0
    - deps: raw-body@2.4.0
    - deps: type-is@~1.6.17
  * deps: content-disposition@0.5.3
  * deps: cookie@0.4.0
    - 添加 `SameSite=None` 支持
  * deps: finalhandler@~1.1.2
    - 设置更严格的 `Content-Security-Policy` 标头
    - deps: parseurl@~1.3.3
    - deps: statuses@~1.5.0
  * deps: parseurl@~1.3.3
  * deps: proxy-addr@~2.0.5
    - deps: ipaddr.js@1.9.0
  * deps: qs@6.7.0
    - 修复解析索引后的数组括号问题
  * deps: range-parser@~1.2.1
  * deps: send@0.17.1
    - 在重定向和错误响应中设置更严格的 CSP 标头
    - deps: http-errors@~1.7.2
    - deps: mime@1.6.0
    - deps: ms@2.1.1
    - deps: range-parser@~1.2.1
    - deps: statuses@~1.5.0
    - perf: 移除多余的 `path.normalize` 调用
  * deps: serve-static@1.14.1
    - 在重定向响应中设置更严格的 CSP 标头
    - deps: parseurl@~1.3.3
    - deps: send@0.17.1
  * deps: setprototypeof@1.1.1
  * deps: statuses@~1.5.0
    - 添加 `103 Early Hints`
  * deps: type-is@~1.6.18
    - deps: mime-types@~2.1.24
    - perf: 防止在无效类型上产生内部 `throw`

## 4.16.4 / 2018-10-10

  * 修复 `res.sendfile` 中可能记录 `"Request aborted"` 的问题
  * 修复 `Router` 构造函数的 JSDoc
  * deps: body-parser@1.18.3
    - 修复 Node.js 10+ 上的弃用警告
    - 修复严格 JSON 解析错误的堆栈跟踪
    - deps: depd@~1.1.2
    - deps: http-errors@~1.6.3
    - deps: iconv-lite@0.4.23
    - deps: qs@6.5.2
    - deps: raw-body@2.3.3
    - deps: type-is@~1.6.16
  * deps: proxy-addr@~2.0.4
    - deps: ipaddr.js@1.8.0
  * deps: qs@6.5.2
  * deps: safe-buffer@5.1.2

## 4.16.3 / 2018-03-12

  * deps: accepts@~1.3.5
    - deps: mime-types@~2.1.18
  * deps: depd@~1.1.2
    - perf: 移除参数重分配
  * deps: encodeurl@~1.0.2
    - 修复 `%` 作为最后一个字符时的编码问题
  * deps: finalhandler@1.1.1
    - 修复错误/缺失路径名的 404 输出
    - deps: encodeurl@~1.0.2
    - deps: statuses@~1.4.0
  * deps: proxy-addr@~2.0.3
    - deps: ipaddr.js@1.6.0
  * deps: send@0.16.2
    - 修复默认错误和重定向中不正确的结束标签
    - deps: depd@~1.1.2
    - deps: encodeurl@~1.0.2
    - deps: statuses@~1.4.0
  * deps: serve-static@1.13.2
    - 修复重定向中不正确的结束标签
    - deps: encodeurl@~1.0.2
    - deps: send@0.16.2
  * deps: statuses@~1.4.0
  * deps: type-is@~1.6.16
    - deps: mime-types@~2.1.18

## 4.16.2 / 2017-10-09

  * 修复在给定 `Buffer` 且设置了 `ETag` 标头时 `res.send` 中的 `TypeError`
  * perf: 跳过对整个 `X-Forwarded-Proto` 标头的解析

## 4.16.1 / 2017-09-29

  * deps: send@0.16.1
  * deps: serve-static@1.13.1
    - 修复当 `root` 错误地设置为文件时的回归问题
    - deps: send@0.16.1

## 4.16.0 / 2017-09-28

  * 为 `res.json` 和 `res.jsonp` 添加 `"json escape"` 设置
  * 添加 `express.json` 和 `express.urlencoded` 来解析请求体
  * 为 `res.download` 添加 `options` 参数
  * 改进自动加载无效视图引擎时的错误消息
  * 改进将非函数作为中间件提供时的错误消息
  * 在为小型响应生成 ETag 时跳过 `Buffer` 编码
  * 使用 `safe-buffer` 以改进 Buffer API
  * deps: accepts@~1.3.4
    - deps: mime-types@~2.1.16
  * deps: content-type@~1.0.4
    - perf: 移除参数重分配
    - perf: 在没有参数时跳过参数解析
  * deps: etag@~1.8.1
    - perf: 用子字符串替换正则表达式
  * deps: finalhandler@1.1.0
    - 在可用时使用 `res.headersSent`
  * deps: parseurl@~1.3.2
    - perf: 减少完整 URL 的开销
    - perf: 展开“快速路径”的 `RegExp`
  * deps: proxy-addr@~2.0.2
    - 修复 `X-Forwarded-For` 中修剪前导/尾随 OWS 的问题
    - deps: forwarded@~0.1.2
    - deps: ipaddr.js@1.5.2
    - perf: 在没有 `X-Forwarded-For` 标头时减少开销
  * deps: qs@6.5.1
    - 修复解析和压缩非常深的对象的问题
  * deps: send@0.16.0
    - 为文件扩展名添加 70 种新类型
    - 添加 `immutable` 选项
    - 修复默认错误和重定向中缺失的 `</html>`
    - 为 .js 和 .json 设置字符集为 “UTF-8”
    - 在 steam 上使用实例方法检查监听器
    - deps: mime@1.4.1
    - perf: 提高路径验证速度
  * deps: serve-static@1.13.0
    - 为文件扩展名添加 70 种新类型
    - 添加 `immutable` 选项
    - 为 .js 和 .json 设置字符集为 “UTF-8”
    - deps: send@0.16.0
  * deps: setprototypeof@1.1.0
  * deps: utils-merge@1.0.1
  * deps: vary@~1.1.2
    - perf: 提高标头令牌解析速度
  * perf: 生成 ETag 时重用选项对象
  * perf: 移除 `res.jsonp` 中无效的 `.charset` 设置

... 以此类推，涵盖了所有版本，直到 0.0.1。