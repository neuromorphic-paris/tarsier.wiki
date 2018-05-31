1. [the handler class](#the-handler-class)
2. [the make function](#the-make-function)
3. [generate a template](#generate-a-template)

---

## the handle class

The Tarsier library's event handlers are template classes with the following parameters (in that order for consistency):

1. The input type(s)
2. The output type(s) (only the ones different from the input types)
3. Inner function(s) type(s) (generally, delegates for output objects construction)
4. Output type(s) handler(s)

As an example, the `stitch` event handler turns a stream of threshold crossings (input type) into a stream of events (output type). It requires a function to create an event from a threshold crossing and a time delta (inner function), and a function to be called when an event is produced (output type handler). It has the following definition:

## the make function

## generate a template