NRP does not link processes together directly, as in previous process -> this process -> next process.

Instead, the output of one process is a resource, which may become an input to another process. The processes might not know about each other beforehand. They might live in different networks. One process might create outputs that are inputs to many other processes, and likewise one process might get inputs from many other processes.

These indirect links sometimes confuse people who are used to conventional project management systems with direct dependencies. But the indirect links (loose coupling) are lots more flexible, and in many situations (like the ones where the next process is unknown or serendipitous - a happening) allow things to happen that are much more difficult with tight coupling.

Here's somebody writing about the same tradeoffs in workflow systems:
http://bionics.it/posts/workflows-dataflow-not-task-deps

[Process flow diagrams](https://en.wikipedia.org/wiki/Process_flow_diagram) usually specify the resources flowing between processes rather than just an arrow to the next or previous process. This is true even when the process flows are tightly coupled by physical pipes. It's not just process 1, process 2, process 3.

![power plant flows](http://darsi.org/wp-content/uploads/images-of-power-plant-process-flow-diagram-diagrams-2.jpg)

See also [Recipes](https://github.com/FreedomCoop/valuenetwork/wiki/Recipes).