---- IN PROGRESS ----

# TOC
<!-- START doctoc -->
<!-- END doctoc -->

# Worflow Instances

There is a special activity for workflow definition, called `Workflow` obviously. It has a property for defining its name and another for defining its version. Name is a string, version could be anything that convertible to a string (more on versions later) and it is optional. `Workflow` will executes its arguments sequentially, and returns its last argument value as the result.

You can register worflow definitions in a `WorkflowHost`, and you can execute arbitrary number of instances of it. Each instance has its own unique identifier that ould be anything that convertible to a string.

Workflows could be started with methods, and methods are used to progress their state further. Workflows could raise events, and could promote their internal properties to be accessible by persistence queries.

Before going into detail, let's take a look at an example. We will create a workflow that could be started by its "start" method, and could be stopped by  its "stop" method, and while running it puts its instance id along with a counter to a console on every second:

[examples/counter/counter01.js](https://github.com/workflow-4-node/workflow-4-node/blob/master/examples/hosting/counter/counter01.js)

Ugh, many concepts introduced in this very simple example. Let's see them one by one!