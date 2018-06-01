1. [git workflow](#git-workflow)
2. [introduction to meta-programing](#introduction-to-meta-programing)
  1. [problem](#problem)
  2. [c++ templates](#c-templates)

---

## git workflow

If you are willing to add an event handler to Tarsier so that other people can use your work, here is the recommended workflow:
  1. Create a branch from master named after the feature you plan on adding.
  2. Write your handler (see [create a template event handler])
  3. Associate it with a test (see [Associate a handler with a test](#associate-a-handler-with-a-test)).
  4. Create a pull request.
  5. Wait for someone else to review your code before merging it (having different individuals look at a piece of code drastically reduces the amount of errors).

Tarsier provides uncompiled headers. Therefore, even if a new handler has compatibility problems with a given platform, it won't prevent the other headers from working on that platform.

## introduction to meta-programing

### problem

Let's consider the following programming problem: how to create an ordered, resizable container in c++ (basically, the `std::vector` class)?
A very basic version of this container would look like:

```cpp
class container {
    public:
        container();

        /// push adds an object to the container.
        void push(object object);
};
```

`object` is the type of the container's objects.

It would be best not to have to write this class for every existing type of object, since several parts of the class will be identical no matter what the object type is. Unfortunately, c++ does not allow statements such as:

```cpp
void push(any_object object);
```

There are two solutions to this problem. The first one consists in creating a very generic type (let's call it `generic_object`) that has no property. `container` will be written to work with pointers to these objects. To use `container` with an other type of object, the other type simply needs to inherit `generic_object`. As an example:

```cpp
class generic_object {};

class container {
    public:
        container();

        /// push adds an object to the container.
        void push(generic_object* generic_object);
};

class specific_object : public generic_object {
    // specific_object implementation
};
```
Here, `specific_object` can be used in `container`.

This approach is quite versatile, and used by many languages and frameworks: Python, Javascript, Cocoa (Apple's framework)... It has, however, a major drawback: the compiler does not know what actual kind of object is held by `container`. The actual object type is determined during the program execution (dynamically), which makes the program slower.

The alternative is to create a model for the `container` class, and write a python script to copy this model for each kind of object we want to use in `container`. We can imagine something such as:

```cpp
class @placeholder_container {
    public:
        @placeholder_container();

        /// push adds an object to the container.
        void push(@placeholder object);
};
```

The python script will replace every instance of `@placeholder` with an object type. Assuming `container` must be used with the object types `dvs_event` and `antis_event`, the python script will generate the source code:

```cpp
class dvs_event_container {
    public:
        dvs_event_container();

        /// push adds an object to the container.
        void push(dvs_event object);
};

class atis_event_container {
    public:
        atis_event_container();

        /// push adds an object to the container.
        void push(atis_event object);
};

```

With such a source code (cumbersome to write by hand, especially if `container` is used with dozens of types), the compiler is able to optimize each container type, since it knows what kind of object it holds.

This approach consists of writing a program (the python script) that generates another program (the C++ source code). Hence its name: meta-programming.

### c++ templates

A python script is actually not required in C++: the compiler knows another language to build function and class templates. This other language, referred to as templates, forms part of the C++ standard.

With templates, the previous example is written as:

```cpp
template <typename placeholder>
class container {
    public:
        container();

        /// push adds an object to the container.
        void push(placeholder object);
};

container<dvs_event> dvs_event_container; // creates an instance of container with dvs_event as placeholder
container<atis_event> atis_event_container; // creates an instance of container with atis_event as placeholder
```

The compiler will take care of generating the source code for the `container<dvs_event>` and `container<atis_event>` classes.

Similarly, it is possible to create template functions. As an example:

```cpp
template <typename event>
event mirror_x(event event) {
    event.x = 319 - event.x;
    return event;
}

// To invoke this function, we need an actual type:
struct dvs_event {
    uint16_t x;
}

// The function can be called with:
auto mirrored_event = mirror_x<dvs_event>(dvs_event{100});
// mirrored_event.x is 219

// Unlike class templates, function templates can deduced their template types from their arguments
// The following is equivalent to the previous statement:
auto other_mirrored_event = mirror_x(dvs_event{100});
// other_mirrored_event.x is 219
```

Some importants considerations for template meta-programing:
- A template class is not an actual class, it is just a model that has yet to be filled. If your template contains errors, it will compile nonetheless as long as it is not invoked. Tests are the way to go.
- Two classes derived from a common template have nothing in common (`std::vector<int>` and `std::vector<char>` are as different as `std::vector<int>` and `std::string`).
- The body of template classes and functions must be written in the header.

## associate a handler with a test

Since templates do not actually define anything, they will not raise compilation errors unless used. Therefore, it is really important to associate each Tarsier handler with a test, to avoid syntax errors. Moreover, the test validates the handler behavior.

The Tarsier library tests are held in the *test* folder. The test's file is named after its associated handler suffixed with *Test*. It has the *.cpp* extension.

The Tarsier library uses the [Catch](https://github.com/philsquared/Catch) framework for testing.

To write a test, you must include the associated handler header, as well as the special `catch.hpp` header. You will generally need to declare actual classes or structures to represent the events. Then, you must create a `TEST_CASE` function in which you create the handler and use it. You can check whether a value generated by the handler is correct with the `REQUIRE` function. See [stitchTest.cpp](../blob/master/test/stitchTest.cpp) for an example.

To run your test, follow the [welcome page instructions](https://github.com/neuromorphic-paris/tarsier#test).