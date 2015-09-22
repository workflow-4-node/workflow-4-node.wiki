--- IN PROGRESS ---

# Workflows and Activities

Workflow is a state machine. You can imagine it as a flow chart running inside in your application, and when it reach a decision point, you can invoke a method to provide an answer that chooses the right path of execution from there. So workflow is a graph of control flow, and activities are its nodes. They can as simple like an if..then..else branch, or as complex like getting data from a database and do something complicated depending of the results.

A workflow is an application running inside in your application, have its state and variables, and correlated across Node.js cluster and process instances. So if your Node.js application consists of many instances inside a cluster and many clusters across a server farm, a workflow instance will work like a single instance application within those. A workflow application could outlive Node.js applications, they have out-of-the-box persistence support to make them ideal platform to do long running business processes, durable services or scheduled backgound tasks.

There are excellent workflow framework implementations for each major platform, and one of the best is [Microsoft Workflow Foundation for the .NET Framework](https://msdn.microsoft.com/en-us/library/ee342461.aspx). If you happen to read [its introduction article](https://msdn.microsoft.com/en-us/library/dd851337.aspx) then you will have a picture of what Workflow 4 Node is about, because it was inspired by MS WF.

In WF4Node a workflow is an instance of an running, often complex activity.

# Markup

MS WF has its own markup language which is XML based. Workflow 4 Node has a markup language of course, but that's based on JSON. It took its inspiration from the excellent [MongoDB Query language](http://docs.mongodb.org/master/tutorial/query-documents/). So if you're familiar in writing MongoDB queries, then you will understand concept of WF4Node's query language for sure. MongoDB special keys start with `$` character, for example `$and`, Worflow's keys start with `@` character, for example `@if`:

```json
{
	"@if": {
    	"condition": "= this.a",
        "then": {
        	"@console": ["Hello!"]
        }
    }
}
```

We will go in detail in the following chapters.

# Activity concepts

In Workflow 4 Node an activity is a **functor**. It has a body for doing some stuff by using a list of arguments. It can have captured variables of own, and can access non private variable of outer scopes.

## Func

Let's see a very basic but essental activity! Every workflow is capable to invoke arbitrary synchronous or asynchronous JavaScript code.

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
	.then(function() {
    	console.log("Done.");
    })

// It prints:
// Hello World!
// Done.
```
We decalre an `ActivityExecutionEngine` instance with our workflow markup that describes only a single `Func` activity. `Func` have a propertt of `code` that defines the method to execute. Every activity has a property of `args` means and array pf arguments gotta be passed for execution its body. Since `Func`'s body is just executes `code`, it takes argument list of `args`, so it prints *"Hello World!"* when the engine gets invoked. Invoke starts the workflow and returns a promise of the result (more on that later).

We declared our workflow with a merkup, but it could be done by regular JS constructors of course. So the equivalent of the above is:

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
	.then(function() {
    	console.log("Done.");
    })
```

## Declarators

## Results

--- IN PROGRESS ---