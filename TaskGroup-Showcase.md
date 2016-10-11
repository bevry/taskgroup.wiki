You can find a complete listing of all the projects that use TaskGroup on the [npm registry](https://npmjs.org/browse/depended/taskgroup)

Some notable ones are:

- [Joe Test Runner](https://github.com/bevry/joe) — Mocha falls down when you have to create your tests dynamically, because Tests in Joe are Tasks, and Suites are TaskGroups, Joe will always know which tests are for which suite. Works tremendously well, with a modular architecture. Also works in the browser!

- [Event Emitter Grouped](https://github.com/bevry/event-emitter-grouped) — Execute event listeners as TaskGroups, adding support for asynchronous listeners, parallel execution, and completion callbacks. Great for plugin infrastructures.

- [DocPad](http://docpad.org) — A static site generator that uses TaskGroup and Event Emitter Grouped heavily to accomplish isolated asynchronicity - such that when a plugin fails, it doesn't bring down everything
