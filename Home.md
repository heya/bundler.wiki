Bundler is a reference implementation of [heya-io](https://github.com/heya/io)'s bundling [protocol](Protocol). It is a customizable endpoint for [Express](http://expressjs.com/) on node.js, with tightly controlled security, and flexible options.

Example of use:

```js
var bundler = require('heya-bundler');
var express = require('express');

var app = express();
var router = express.Router();

router.put('/', instrumentBundle({
  isUrlAcceptable: function (url) {
    // accept only local absolute URLs
    return /^\/\w/.test(url);
  }
}));

app.use('/bundle', router);

// the rest of the setup
```

All supported parameters can be found in [Instrumentation](Instrumentation).

Don't forget to check out code snippets in the cookbooks:

* [Cookbook: debugging](./Cookbook:-debugging).