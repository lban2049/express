# 性能和基准测试

对于生产应用而言，优化性能至关重要。Express 提供了一个内置的基准测试套件，帮助你在各种条件下测量和分析应用的性能。本节将指导你如何设置和运行这些基准测试。

## 先决条件

在运行基准测试之前，你需要安装 `wrk`，一个现代的 HTTP 基准测试工具。

你可以在其官方 GitHub 仓库中找到安装说明：[https://github.com/wg/wrk/blob/master/INSTALL](https://github.com/wg/wrk/blob/master/INSTALL)。

## 设置和执行

安装 `wrk` 后，你就可以继续设置和运行 Express 基准测试了。

### 1. 安装依赖

首先，进入 Express 项目中的 benchmarks 目录，并安装必要的 Node.js 依赖。

```bash
npm i
```

### 2. 运行基准测试

依赖安装完成后，你可以使用一个命令来运行整个基准测试套件：

```bash
make
```

该脚本将运行一系列具有不同数量中间件和并发连接的测试。输出将为每个测试用例提供指标，看起来像这样：

```text 基准测试输出示例
  50 connections
  1 middleware
 7.15ms
 6784.01

  50 connections
  5 middleware
 7.58ms
 6462.98

  50 connections
  10 middleware
 8.35ms
 5865.71

  [...]

  1000 connections
  10 middleware
 139.21ms
 6155.19
```

## 实用技巧

以下是一些技巧，可以使你的基准测试过程更有效。

#### 包含 Node.js 版本

为确保你的结果具有可比性和适当的上下文，一个好的做法是在输出中包含 Node.js 版本。你可以通过链接 `node -v` 命令来实现这一点：

```bash
make && node -v
```

#### 将结果保存到文件

为了便于分析并记录你的基准测试运行情况，你可以将输出重定向到一个日志文件：

```bash
make > results.log
```

这会将完整的输出保存到当前目录下一个名为 `results.log` 的文件中。

## 工作原理

基准测试套件由一个简单的 Express 应用和一个用于自动化测试运行的 `Makefile` 组成。

### 基准测试应用

基准测试的核心是一个小型的 Express 服务器，它会加载可配置数量的空中间件函数。中间件的数量由 `MW` 环境变量决定。这允许测试中间件堆栈大小如何影响请求延迟和吞吐量。

```javascript middleware.js icon=logos:javascript
var express = require('..');
var app = express();

// 中间件数量

var n = parseInt(process.env.MW || '1', 10);
console.log('  %s middleware', n);

while (n--) {
  app.use(function(req, res, next){
    next();
  });
}

app.use(function(req, res){
  res.send('Hello World')
});

app.listen(3333);
```

### 测试运行器 (`Makefile`)

`Makefile` 定义了各种测试场景，通过为中间件数量和连接数设置不同参数来协调对基准测试运行器的调用。

```makefile Makefile icon=devicon:makefile
all:
	@./run 1 middleware 50
	@./run 5 middleware 50
	@./run 10 middleware 50
	@./run 15 middleware 50
	@./run 20 middleware 50
	@./run 30 middleware 50
	@./run 50 middleware 50
	@./run 100 middleware 50
	@./run 10 middleware 100
	@./run 10 middleware 250
	@./run 10 middleware 500
	@./run 10 middleware 1000
	@echo

.PHONY: all
```