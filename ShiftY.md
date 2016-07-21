In header [&lt;tarsier/shiftY.hpp&gt;](../blob/master/source/shiftY.hpp).

`tarsier::ShiftY` translates the event's `y` property in a vertical axis.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class ShiftY {
        public:
            ShiftY(std::size_t height, int64_t shift, HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the property `y`.
- `HandlEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.
- `height` is the highest `y` possible plus one. As an example, if `y` is in the range `[0, 239]`, then `height` must be 240.
- `shift` is the amount added to each event's `y` property (it can be negative). If the resulting value is outside the range `[0, height - 1]`, the event is not propagated.

`Event` must be specified when using `make_shiftY`:

```cpp
struct Event {
    std::size_t y;
}

auto mirrorY = tarsier::make_shiftY<Event>(240, -10, [](Event event) {
    // do something with event
});
```