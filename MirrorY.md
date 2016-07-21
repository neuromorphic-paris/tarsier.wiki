In header [&lt;tarsier/mirrorX.hpp&gt;](../blob/master/source/mirrorX.hpp).

`tarsier::MirrorY` reflects the event's `y` property in a horizontal axis.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class MirrorY {
        public:
            MirrorY(std::size_t height, HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the property `y`.
- `HandlEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.
- `height` is the highest `y` possible plus one. As an example, if `y` is in the range `[0, 239]`, then `height` must be 240.

`Event` must be specified when using `make_mirrorY`:

```cpp
struct Event {
    std::size_t y;
}

auto mirrorY = tarsier::make_mirrorY<Event>(240, [](Event event) {
    // do something with event
});
```