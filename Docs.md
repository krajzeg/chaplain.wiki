**Work in progress, please bear with me**. This documentation will show you, step-by-step, how to use Chaplain to make end-to-end testing your HTTP service as quick and effortless as possible. If you want a full list of configuration options available, you want the [[API docs]].

## Table of contents

1. [Telling Chaplain what to test](#1-telling-chaplain-what-to-test)
2. Running and blessing tests
3. Grouping tests together
4. Housekeeping with before() and after()
5. Ignoring false positives
    1. Ignoring in JSON
    2. Ignoring in HTML
    3. Ignoring in plain-text
6. Testing things that aren't HTTP servers
7. Additional stuff
    1. Mapping content types
    2. Timeouts
    3. Command line options

## 1. Telling Chaplain what to test

Before Chaplain can go to work, it needs a testfile. By default, this testfile should be called `chaplain.tests.js` and located in the root directory of your project. Here is an simple testfile:

```js
suite('Simple example', function() {
  config({
    server: require('./my-express-app')
  });
  test('main page', {url: '/'});
  test('product page', {url: '/products'});
});
```

As you can see, tests are grouped inside **suites**. You can have as many suites in a testfile as you wish. As a general rule of thumb, you want to have one suite per server/application to test.

### config() - giving your server to Chaplain

The bare minimum you have to tell Chaplain is where it should look for your server. This is what the `config({server: ...` line is all about. 

Chaplain is pretty crafty, so if you give it an express application or an http.Server instance, it will start and stop it automatically. This is the most convenient way to do it.

If you want to run your tests against a pre-existing server, you can just give its root URL to Chaplain instead by saying `server: 'http://localhost:12345'` or `server: 'http://my-server.example.org/example'`. If you need to do some work before these servers are usable, check out [Housekeeping with before and after](#housekeeping-with-before-and-after).

## test() - specifying your tests

We have the server ready, so we'd like to test some endpoints now. This is very simple - much simpler than if you were doing your tests by hand.

```
test('main page', {url: '/'});
```

For each page/endpoint you want to test, you just have to give Chaplain a name to refer to the test by, and a request to make. For a simple GET, just the `url` as above will be enough. If you need a more complex request, you can use the `request` property instead:

```
test('login endpoint', {
  request: {
    method: 'POST',
    headers: {authorization: 'ASDdjkhkjfsdkfjskjdf=='},
    url: '/api/login'
  }
}
```

The request property accepts any and all options that the [request module](http://npmjs.org/package/request) supports, so look in their docs for specifics.

You might notice that we told Chaplain **what** to test, but we didn't say what we **expect** of those endpoints. And we don't have to - that's the beauty of it!

## 2. Running your tests

