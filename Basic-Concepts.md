-- IN PROGRESS --

# Workflows and Activities

Workflow is a state machine. You can imagine it as a flow chart running inside in your application, and when it reach a decision point, you can invoke a method to provide an answer that chooses the right path of execution from there. So workflow is a graph of control flow, and activities are its nodes. They can as simple like an if..then..else branch, or as complex like getting data from a database and do something complicated depending of the results.

A workflow is an application running inside in your application, have its state and variables, and correlated across Node.js cluster and process instances. So if your Node.js application consists of many instances inside a cluster and many clusters across a server farm, a workflow instance will work like a single instance application within those. A workflow application could outlive Node.js applications, they have out-of-the-box persistence support to make them ideal platform to do long running business processes, durable services or scheduled backgound tasks.

There are excellent workflow framework implementations for each major platform, and one of the best is [Microsoft Workflow Foundation for the .NET Framework](https://msdn.microsoft.com/en-us/library/ee342461.aspx). If you happen to read [its introduction article](https://msdn.microsoft.com/en-us/library/dd851337.aspx) then you will have a picture of what Workflow 4 Node is about, because it was inspired by MS WF.

In WF4Node a workflow is an instance of a running activity.

# Markup

MS WF has its own markup language which is XML based. Workflow 4 Node has a markup language of course, but that's based on JSON. It took its inspiration from the excellent [MongoDB Query language](http://docs.mongodb.org/master/tutorial/query-documents/). So if you're familiar in writing MongoDB queries, then you will understand concept of WF4Node's query language for sure. MongoDB special keys start with `$` character, for example `$and`, Worflow's keys start with `@` character, for example `@if`:

```json
{
  "@if": {
    "condition": "= this.a",
    "then": {
      "@console": [
        "Hello!"
      ]
    }
  }
}
```

We will go in detail in the following chapters.

# Activity concepts

In Workflow 4 Node an activity is a **functor**. It has a body for doing some stuff by using a list of arguments. It can have captured variables (or properties) of own, and can access non private variables of outer scopes.

## Func

Let's see a very basic but essental activity! Every workflow is capable of invoke arbitrary synchronous or asynchronous JavaScript code.

```js
// Declare:
let engine = new ActivityExecutionEngine({
  "@func": {
    "args": ["World"]
    "code": function (to) {
      console.log(`Hello ${to}!`);
    }
  }
});

// Run:
engine.invoke()
  .then(function () {
    console.log("Done.");
  });

// It prints:
// Hello World!
// Done.
```
We decalre an `ActivityExecutionEngine` instance with our workflow markup that describes only a single `Func` activity. `Func` have a property of `code` that defines the method to execute. Every activity has a property of `args` means an array of arguments gotta be passed for execution its body. Since `Func`'s body is just executes `code`, it takes argument list of `args`, so it prints *"Hello World!"* when the engine gets invoked. Invoke starts the workflow and returns a promise of the result (more on that later).

We declared our workflow with a markup, but it could be done by regular JS constructors of course. So the equivalent of the above is:

```js
// Declare
let func = new Func();
func.code = function (to) {
  console.log(`Hello ${to}!`);
};
func.args = ["World"];

let engine = new ActivityExecutionEngine(func);

// Run:
engine.invoke()
  .then(function () {
    console.log("Done.");
  });

// It prints:
// Hello World!
// Done.
```

### External arguments

Workflows can take its arguments externally by passing them as arguments of invoke. So the above could be:

```js
// Declare
let func = new Func();
func.code = function (to) {
  console.log(`Hello ${to}!`);
};

let engine = new ActivityExecutionEngine(func);

// Run:
engine.invoke("World")
  .then(function () {
    console.log("Done.");
  });

// It prints:
// Hello World!
// Done.
```

## Declarators

Activities inherits from base class of `Declarator` have the capability of declaring arbitrary variables inside of a workflow. Built-in declarators are:

- `Block`: executes activities of its arguments sequentially (like MSWF's `Sequence`).
- `Parallel`: executes activities of its arguments in parallel (like MSWF's `Parallel`).
- `Pick`: executes activities of its arguments in parallel, and if one gets completed cancels the others (like MSWF's `Pick` with implicit branches)

```js
// Declare:
let engine = new ActivityExecutionEngine({
  "@block": {
    a: "Wor",
    b: "rld",
    args: {
      "@func": {
        "code": function () {
          let to = this.a + this.b;
          console.log(`Hello ${to}!`);
        }
      }
    }
  }
});

// Run:
engine.invoke()
  .then(function () {
    console.log("Done.");
  });

// It prints:
// Hello World!
// Done.
```
So, what's that? Variables can be declared on block, there is `a` and `b`. Block body is just executes its arguments sequentially. An activity's argsuments are in the property of `args`, so there is the func. I case there is only one argument, array can be omnitted, so `[ { "@func" : .. } ]` is written as `{ "@func" : .. }`. This time the `Func` is not getting arguments, but since an activity is a functor, it can access variables of outer scope, so it can access `a` and `b` on `this`.

That block could be declared by using JS contructors of course:

```js
// Declare:
let block = new Block();
block.a = "Wor";
block.b = "rld";
block.args = new Func();
block.args.code = function () {
  let to = this.a + this.b;
  console.log(`Hello ${to}!`);
};

let engine = new ActivityExecutionEngine(block);

// Run:
engine.invoke()
  .then(function () {
    console.log("Done.");
  });

// It prints:
// Hello World!
// Done.
```

## Results and Composition

Activities are like functors, so they have a result. In `Func` simply return a value from the function, to have a result.

```js
// Declare:
let engine = new ActivityExecutionEngine({
  "@func": {
    "code": function () {
      return "Hello World!";
    }
  }
});

// Run:
engine.invoke()
  .then(function (result) {
    console.log(result);
  });

// It prints:
// Hello World!
```
If there is an activity in place of a variable or an argument it gets executed and its result is gonna be used as the value of that variable or argument. It makes activity composition very easy and powerful.

```js
// Declare:
let engine = new ActivityExecutionEngine({
  "@block": {
    a: {
      "@func": {
        code: function() {
          return "Wo";
        }
      }
    },
    args: {
      "@func": {
        args: [
          {
            "@func": {
              code: function() {
                return "rld";
              }
            }
          }
        ],
        "code": function (b) {
          let to = this.a + b;
          console.log(`Hello ${to}!`);
        }
      }
    }
  }
});

// Run:
engine.invoke()
  .then(function () {
    console.log("Done.");
  });

// It prints:
// Hello World!
// Done.
```
Every activity specifies its result. For example `Block` returns its last argument value as its result, like:

```js
let Promise = require("bluebird");
let async = Bluebird.coroutine;

// Declare:
let engine = new ActivityExecutionEngine({
  "@block": {
    a: 1,
    args: [
      {
        "@func": {
          code: function() {
            this.a++;
          }
        }
      },
      {
        "@func": {
          code: function() {
            return this.a;
          }
        }
      }
    ]
  }
});

// Run:
engine.invoke()
  .then(function (result) {
    console.log(result);
  });

// It prints:
// 2
```

## Asynchronity

You can see that engine.invoke() is an asynchronous method despite all activities that we've used so far seems synchronous. Activities can be asynchronous, for example `Func` is when its function result is a Promise (or something that's "thenable").

```js
// Declare:
let engine = new ActivityExecutionEngine({
  "@func": {
    "code": function () {
      return new Promise(function (resolve) {
        setTimeout(
          function () {
            resolve("Hello World!")
          },
          1000);
      });
    }
  }
});

// Run:
engine.invoke()
  .then(function (result) {
    console.log(result);
  });

// It waits for a second then prints:
// Hello World!
```
### ES6
If you require [bluebird](https://github.com/petkaantonov/bluebird) as Promise, then you'll have a Promise.delay(ms) method that returns a promise that resolves after ms milliseconds. This along with ES6 makes the above example far more readable:

```js
let Promise = require("bluebird");
let async = Bluebird.coroutine;

// Declare:
let engine = new ActivityExecutionEngine({
  "@func": {
    "code": async(function* () {
      yield Promise.delay(1000);
      return "Hello World!";
    })
  }
});

// Run:
engine.invoke()
  .then(function (result) {
    console.log(result);
  });

// It waits for a second then prints:
// Hello World!
```

## Expressions

`Expression` is an activity that runs arbitrary JavaScript expressions in its body and returns that's result.

```js
let engine = new ActivityExecutionEngine({
  "@func": {
    args: {
      "@expression": {
        "expr": "'W' + 'o' + 'r' + 'd'"
      }
    },
    code: function (to) {
      return "Hello " + to + "!";
    }
  }
});

// Run:
engine.invoke()
  .then(function (result) {
    console.log(result);
  });

// It prints:
// Hello World!
```

That of course doesn't seem too useable, but there are a special shortcut in WF4Node's markup for declaring expressions, it's the `=` character. So it makes easy to reference variables in the markup:

```js
// Declare:
let engine = new ActivityExecutionEngine({
  "@block": {
    a: "Wo",
    b: "rld",
    args: {
      "@func": {
        args: [
          "= this.a + this.b" // shortcut for making an Expression
        ],
        "code": function (to) {
          console.log(`Hello ${to}!`);
        }
      }
    }
  }
});

// Run:
engine.invoke()
  .then(function () {
    console.log("Done.");
  });

// It prints:
// Hello World!
// Done.
```
## Errors

Shit happens. Exceptions could arise when workflow is executing. To deal with them, there are `Try` and `Throw` activities available.

## More on markup

### args shortcut

### Func shortcut

### @to

-- IN PROGRESS --