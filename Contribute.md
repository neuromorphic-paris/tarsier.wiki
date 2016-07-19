## Table of contents

1. [Git workflow](#git-workflow)
2. [Introduction to meta-programing](#introduction-to-meta-programing)
  1. [Problem](#problem)
  2. [c++ templates](#c-templates)
3. [Create a Tarsier handler](#create-a-tarsier-handler)
  1. [Write the handler class](#write-the-handler-class)
  2. [Write the make_ function](#write-the-make-function)
4. [Associate a handler with a test](#associate-a-handler-with-a-test)

---

## Git workflow

If you are willing to add an event handler to Tarsier so that other people can use your work, here is the recommanded workflow:
  1. Create a branch from master named after the feature you plan on adding.
  2. Write your handler (see [Create a Tarsier handler](#create-a-tarsier-handler)) and associate it with a test (see [Associate a handler with a test](#associate-a-handler-with-a-test)).
  3. Create a pull request.
  4. Wait for someone else to review your code and merge it (having distinct individuals to look at a piece of code drastically reduces the amount of errors).

Tarsier provides uncompiled headers. Therefore, even if a new handler has compatibility problems with a given platform, it won't prevent the other headers from working on that platform.

## Introduction to meta-programing

### Problem

Let's consider the following programing problem: how to create an ordered, resizable container in c++ (basicaly, the `std::vector` class)?
A very basic version of this container would look like:

```cpp
class Container {
    public:
        Container();

        /// push adds an object to the container.
        void push(Object object);
};
```

`Object` is the type of the container's objects.

It would be best not to have to write this class for every existing type of object, since several parts of the class will be identical no matter what the object type is. Unfortunately, c++ does not allow statements such as:

```cpp
void push(AnyObject object);
```

There are two solutions to this problem. The first one consists in creating a very generic type (let's call it `GenericObject`) that has no property. `Container` will be written to work with pointers to these objects. To use `Container` with an other type of object, the other type simply needs to inherit `GenericObject`. As an example:

```cpp
class GenericObject {}

class Container {
    public:
        Container();

        /// push adds an object to the container.
        void push(GenericObject* genericObject);
};

class CustomType : public GenericObject {
    // CustomType implementation
};
```
Here, `CustomType` can be used in `Container`.

This approach is quite versatile, and used by many languages and frameworks: Python, Javascript, Cocoa (Apple's framework)... It has, however, a major drawback: the compiler does not know what actual kind of object is held by `Container`. The actual object type is determined during the program execution (dynamically), which makes the program slower.

The alternative is to create a model for the `Container` class, and write a python script to copy this model for each kind of object we want to use in `Container`. We can imagine something such as:

```cpp
class @Placeholder@Container {
    public:
        Container();

        /// push adds an object to the container.
        void push(@Placeholder@ object);
};
```

The python script will turn every instance of `@Placeholder@` into a requested object type. Assuming `Container` must be used with the object types `ChangeDetection` and `ExposureMeasurement`, the python script will generate the source code:

```cpp
class ChangeDetectionContainer {
    public:
        Container();

        /// push adds an object to the container.
        void push(ChangeDetection object);
};

class ExposureMeasurementContainer {
    public:
        Container();

        /// push adds an object to the container.
        void push(ExposureMeasurement object);
};
```

With such a source code (cumbersome to write by hand, especially if `Container` is used with dozens of types), the compiler is able to optimize each container type, since it knows what kind of object it holds.

This approach consists in writting a program (the python script) that generates an other program (the c++ source code). Hence its name: meta-programing.

### c++ templates

A python script is actually not required in c++: the language contains an other language (because c++ was far to simple so far), meant to build function and class templates.

With templates, the previous example is written as:

```cpp
template <typename Placeholder>
class Container {
    public:
        Container() {
            // construct Container for the Placeholder type
        }

        /// push adds an object to the container.
        void push(Placeholder object) {
            // add object to the container
        }
};

Container<ChangeDetection> changeDetectionContainer; // create an instance of Container with ChangeDetection as placeholder
Container<ExposureMeasurement> exposureMeasurementContainer; // create an instance of Container with ExposureMeasurement as placeholder
```

Any keyword can be used as placeholder (here, `Placeholder` is used). It is recommended to use a self-explanatory keyword (in this example, `ContainedObject` is not too bad).
The compiler will take care of generating the source code for the `Container<ChangeDetection>` and `Container<ExposureMeasurement>` classes.

Similarly, it is possible to create template functions. As an example:

```cpp
template <typename Event>
Event mirrorX(Event event) {
    event.x = 303 - event.x;
    return event;
}

// To invoke this function, we need an actual type:
struct CameraEvent {
    std::size_t x;
}

// The function can be called with:
auto mirroredEvent = mirrorX<CameraEvent>(CameraEvent{201});
// mirroredEvent.x is 102

// Unlike class templates, function templates can deduced their placeholders from their arguments
// The following is equivalent to the previous statement:
auto otherMirroredEvent = mirrorX(CameraEvent{201});
// otherMirroredEvent.x is 102
```

Some importants considerations for template meta-programing:
  - A template class is not an actual class, barely a model that has yet to be filled. If your template contains errors, it will compile nonetheless as long as it is not invoked. Tests are the way to go.
  - Two classes derived from a common template have nothing in common (`std::vector<int>` and `std::vector<char>` are as different as `std::vector<int>` and `std::string`).
  - The body of template classes and functions must be written in the header.

## Create a Tarsier handler

Tarsier handlers are held in the *source* folder. They use the *.hpp* extension.

Every class and function definition must be wrapped in the `tarsier` namespace.

### Write the handler class

The Tarsier library's event handlers are template classes with the following parameters (in that order for consistency):
  1. The input type(s)
  2. The output type(s) (only the ones different from the input types)
  3. Inner function(s) type(s) (generally, delegates for output objects construction)
  4. Output type(s) handler(s)

As an example, the `Stitch` event handlers turns a stream of threshold crossings (input type) into a stream of events (output type). It requires a function to create an event from a threshold crossing and a time delta (inner function), and a function to be called when an event is produced (output type handler). It has the following definition:

```cpp
namespace tarsier {
    template <typename ThresholdCrossing, typename Event, typename EventFromThresholdCrossing, typename HandleEvent>
    class Stitch {
       // member functions and variables definition
    };
}
```

The class requires a constructor, which must take all the delegates and event handlers as parameters. The use of `std::forward` makes it possible to use any kind of callable element (function, lambda function, callable class...) as parameter. For the `Stitch` event handler, the constructor has the following definition:

```cpp
namespace tarsier {
    template <typename ThresholdCrossing, typename Event, typename EventFromThresholdCrossing, typename HandleEvent>
    class Stitch {
        public:
            Stitch(std::pair<std::size_t, std::size_t> size, EventFromThresholdCrossing eventFromThresholdCrossing, HandleEvent handleEvent) :
                _width(size.first),
                _eventFromThresholdCrossing(std::forward<EventFromThresholdCrossing>(eventFromThresholdCrossing)),
                _handleEvent(std::forward<HandleEvent>(handleEvent)),
                _areTriggeredAndTimestamps(size.first * size.second)
            {
            }

        protected:
            std::size_t _width;
            EventFromThresholdCrossing _eventFromThresholdCrossing;
            HandleEvent _handleEvent;
            std::vector<std::pair<bool, int64_t>> _areTriggeredAndTimestamps;
    };
}
```

`std::forward` is only required for template parameters types. The class members are declared as `protected` instead of `private`, so that an inherited class may access them.

Every Tarsier class must overload the operator `()` for each input type. Moreover, it is a good practice to explicitly declare the copy and move constructors of the class. Hence the complete class declaration for `Stitch`:

```cpp
#pragma once

#include <cstdint>
#include <utility>
#include <vector>

/// tarsier is a collection of event handlers.
namespace tarsier {

    /// Stitch turns a stream of threshold crossings into a stream of time differences.
    /// EventFromThresholdCrossing must have the following signature:
    ///     eventFromThresholdCrossing(const ThresholdCrossing& secondThresholdCrossing, uint64_t timeDelta) -> Event   
    template <typename ThresholdCrossing, typename Event, typename EventFromThresholdCrossing, typename HandleEvent>
    class Stitch {
        public:
            Stitch(std::pair<std::size_t, std::size_t> size, EventFromThresholdCrossing eventFromThresholdCrossing, HandleEvent handleEvent) :
                _width(size.first),
                _eventFromThresholdCrossing(std::forward<EventFromThresholdCrossing>(eventFromThresholdCrossing)),
                _handleEvent(std::forward<HandleEvent>(handleEvent)),
                _areTriggeredAndTimestamps(size.first * size.second)
            {
            }
            Stitch(const Stitch&) = delete;
            Stitch(Stitch&&) = default;
            Stitch& operator=(const Stitch&) = delete;
            Stitch& operator=(Stitch&&) = default;
            virtual ~Stitch() {}

            /// operator() handles a threshold crossing.
            virtual void operator()(ThresholdCrossing thresholdCrossing) {
                auto& isTriggeredAndTimestamp = _areTriggeredAndTimestamps[thresholdCrossing.x + thresholdCrossing.y * _width];
                if (!isTriggeredAndTimestamp.first) {
                    if (!thresholdCrossing.isSecond) {
                        isTriggeredAndTimestamp.first = true;
                        isTriggeredAndTimestamp.second = thresholdCrossing.timestamp;
                    }
                } else {
                    if (thresholdCrossing.isSecond) {
                        isTriggeredAndTimestamp.first = false;
                        _handleEvent(_eventFromThresholdCrossing(
                            thresholdCrossing,
                            static_cast<uint64_t>(thresholdCrossing.timestamp - isTriggeredAndTimestamp.second)
                        ));
                    } else {
                        isTriggeredAndTimestamp.second = thresholdCrossing.timestamp;
                    }
                }
            }

        protected:
            std::size_t _width;
            EventFromThresholdCrossing _eventFromThresholdCrossing;
            HandleEvent _handleEvent;
            std::vector<std::pair<bool, int64_t>> _areTriggeredAndTimestamps;
    };
}
```

Notice that there is no `.cpp` file associated with this header: all the class' elements are defined in one file. Some IDEs generate documentation when `///` are used for comment sections, so it is a good idea to use them.

### Write the make_ function

A class template requires all its parameters to be explicitly provided. This is a problem when using lambda functions: since their type is complex, it is hard to use them with Tarsier classes. Therefore, a function template is associated with each class, since function templates can deduced their template parameters from their function arguments. 

As an example, for a class defined as:

```cpp
template <typename HandleEvent>
class Example {
    public:
        Example(HandleEvent handleEvent) :
            _handleEvent(std::forward<HandleEvent>(handleEvent))
        {
        }

    protected:
        HandleEvent _handleEvent;
};
```

the associated function is:

```cpp
template <typename HandleEvent>
Example<HandleEvent> make_example(HandleEvent handleEvent) {
    return Example<HandleEvent>(std::forward<HandleEvent>(handleEvent));
}
```

Unlike the class, the function does not require the `HandleEvent` type to be specified. The following statement is valid:

```cpp
auto example = make_example([](Event event) {
    // do something with the event
});
// example's type is Example<LambdaFunctionHorribleType/>
```

For consistency, the function's name is always the same as the class's name prefixed with `make_`. It is defined in the same file as the associated class. [stitch.hpp](../blob/master/source/stitch.hpp) holds an example of a more complex `make_` function.

## Associate a handler with a test

Since templates do not actually define anything, they will not raise compilation errors unless used. Therefore, it is really important to associate each Tarsier handler with a test, to avoid syntax errors. Moreover, the test validates the handler behavior.

The Tarsier library tests are held in the *test* folder. The test's file is named after its associated handler suffixed with *Test*. It has the *.cpp* extension.

The Tarsier library uses the [Catch](https://github.com/philsquared/Catch) framework for testing.

To write a test, you must include the associated handler header, as well as the special `catch.hpp` header. You will generally need to declare actual classes or structures to represent the events. Then, you must create a `TEST_CASE` function in which you create the handler and use it. You can check wether a value generated by the handler is correct with the `REQUIRE` function. See [stitchTest.cpp](../blob/master/test/stitchTest.cpp) for an example.

To run your test, follow the [welcome page instructions](https://github.com/aMarcireau/tarsier#test).