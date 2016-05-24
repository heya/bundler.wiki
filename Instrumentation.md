Bundler can be instrumented using following parameters:

* Security-related properties. **Be careful, while implementing them, because they are critical for securing a bundler's endpoint!**
  * `isUrlAcceptable(url)` &mdash; a function, which takes a URL string, and return a falsy value for rejected URLs,
    and a truthy value otherwise. It is a required property. Default: none.
  * `resolveUrl(url)` &mdash; a function, which takes a URL string, and returns a potentially transformed URL.
    It can be used to rewrite and redirect URLs. Default: the identity function, which returns its argument unchanged.
  * `maxRequests` &mdash; a positive integer number, which specifies the maximal size of an acceptable bundle.
    To prevent a denial-of-service attack, and reduce a potential for amplification of I/O requests, set it to a reasonable
    number. Default: 20.
  * `setHeaders(results, res)` &mdash; takes an array of result objects returned by
    [request](https://www.npmjs.com/package/request), or error objects, and a bundle result object.
    Its return value is ignored. The procedure may set headers on the result object, or modify it in any other way.
    Note: the content type header will be overridden with `'application/json'`. Default: nothing.
* Data-processing function properties.
  * `processResult(data, req)` &mdash; takes a created data object (described in the [protocol](Protocol)),
    and an original bundle request object,
    returns a data object, which is used as a result for an individual data request. Default: the identity function.
  * `processFailure(data, req)` &mdash; the difference with `processRequest()` is it's called in the case of failure,
    and a data object is formed to reflect it. Default: the identity function.
  * `processBundle(data, req)` &mdash; just like `processResult()`, but it takes a bundle result as a data object.\
    The bundle format is described in the [protocol](Protocol). Default: the identity function.
* Event-related function properties. They are all optional procedures, which return nothing.
  * `onBundleStart(req)` &mdash; takes an original bundle request object. It is called, when a bundle is accepted
    for processing before any other code. Default: nothing.
  * `onBundleFinish(req)` &mdash; takes an original bundle request object. It is called, when a bundle is about
    to be sent back. Default: nothing.
  * `onItemStart(req, options, index, payload)` &mdash; takes an original bundle object, a current `options` object
    (described in the [protocol](Protocol)), an index in a bundle, and an array of bundled options objects.
    It is called before processing an individual bundled I/O request. Default: nothing.
  * `onItemFinish(req, value, index, payload)` &mdash; takes an original bundle object, a received response, or an error,
    an index in a bundle, and an array of bundled options objects.
    It is called after a response was received for that I/O request (either an error or a valid data). Default: nothing.


