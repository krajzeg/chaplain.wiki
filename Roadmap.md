Here are the areas future versions of **chaplain** are going to concentrate on (not exclusively of course):

* **0.4.0 - making chaplain more universal** - adding missing features so that *anything can be tested* with chaplain, as long as you can give it a promise returning your output
* **0.5.0 - testing stateful services** - adding support for testing stateful servers and services, where *requests depend on one another*. One such scenario to focus on is where one request creates a resource, and we'd like to test more requests that operate on that newly created resource. This is currently pretty hard to do.
