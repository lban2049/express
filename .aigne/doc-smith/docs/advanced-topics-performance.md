# Performance and Benchmarking

Optimizing performance is crucial for production applications. Express provides a built-in benchmarking suite to help you measure and analyze the performance of your application under various conditions. This section guides you on how to set up and run these benchmarks.

## Prerequisites

Before you can run the benchmarks, you need to install `wrk`, a modern HTTP benchmarking tool. 

You can find installation instructions on the official GitHub repository: [https://github.com/wg/wrk/blob/master/INSTALL](https://github.com/wg/wrk/blob/master/INSTALL).

## Setup and Execution

Once `wrk` is installed, you can proceed with setting up and running the Express benchmarks.

### 1. Install Dependencies

First, navigate to the benchmarks directory in your Express project and install the necessary Node.js dependencies.

```bash
npm i
```

### 2. Run Benchmarks

After the dependencies are installed, you can run the entire benchmark suite using a single command:

```bash
make
```

The script will run a series of tests with varying numbers of middleware and concurrent connections. The output will provide metrics for each test case, looking something like this:

```text Sample Benchmark Output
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

## Useful Tips

Here are a couple of tips to make your benchmarking process more effective.

#### Include Node.js Version

To ensure your results are comparable and have proper context, it's good practice to include the Node.js version in your output. You can do this by chaining the `node -v` command:

```bash
make && node -v
```

#### Save Results to a File

For easier analysis and to keep a record of your benchmark runs, you can redirect the output to a log file:

```bash
make > results.log
```

This will save the complete output to a file named `results.log` in your current directory.

## How It Works

The benchmark suite consists of a simple Express application and a `Makefile` that automates the test runs.

### Benchmark Application

The core of the benchmark is a small Express server that loads a configurable number of empty middleware functions. The number of middleware is determined by the `MW` environment variable. This allows testing how the middleware stack size impacts request latency and throughput.

```javascript middleware.js icon=logos:javascript
var express = require('..');
var app = express();

// number of middleware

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

### Test Runner (`Makefile`)

The `Makefile` defines the various test scenarios, orchestrating calls to the benchmark runner with different parameters for middleware count and connection numbers.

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