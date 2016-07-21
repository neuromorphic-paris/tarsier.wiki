In header [&lt;tarsier/mirrorX.hpp&gt;](../blob/master/source/mirrorX.hpp).

`tarsier::MirrorX` reflects the event's `x` property in a vertical axis.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class MirrorX {
        public:
            MirrorX(std::size_t width, HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the property `x`.
- `HandlEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.
- `width` is the highest `x` possible plus one. As an example, if `x` is in the range `[0, 303]`, then `width` must be 304.

`Event` must be specified when using `make_mirrorX`:

```cpp
struct Event {
    std::size_t x;
}

auto mirrorX = tarsier::make_mirrorX<Event>(304, [](Event event) {
    // do something with event
});
```