1. [the handler class](#the-handler-class)
2. [the make function](#the-make-function)
3. [generate a template](#generate-a-template)

---

## the handler class

Tarsier event handlers are template classes with the following parameters:

1. The input type(s)
2. The output type(s) (only the ones different from the input types)
3. Inner function(s) type(s) (generally, delegates for output objects construction)
4. Output type(s) handler(s)

As an example, the [[stitch]] event handler turns a stream of threshold crossings (input type) into a stream of events (output type). It requires a function to create an event from a threshold crossing and a time delta (inner function), and a function to be called when an event is produced (output type handler).

The class requires a constructor, which must take all the delegates and event handlers as parameters. The use of `std::forward` makes it possible to use any kind of callable element (function, lambda function, callable class...) as parameter.

`std::forward` is only required for template parameters types.

Every Tarsier class must overload the operator `()` for each input type. Moreover, it is a good practice to explicitly declare the copy and move constructors of the class.

There are no `.cpp` files associated with the Tarsier headers: all the classes' elements are defined in one file.

## the make function

In order to use lambda functions as callbacks, the template class parameters must be deduced from the constructor arguments. Such a deduction is not allowed by the C++ standard (until [C++17](https://en.wikipedia.org/wiki/C%2B%2B17)). To support earlier C++ versions, each Tarsier handler class is associated with a make function, which handles template parameters deduction. The make function must have the same parameters as the constructor, and must forward the template-dependent arguments using `std::forward`.

## generate a template

Writing the make function implies a lot of code duplication. To ease the process, Tarsier provides a template generator. 
