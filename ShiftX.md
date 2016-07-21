In header [&lt;tarsier/shiftX.hpp&gt;](../blob/master/source/shiftX.hpp).

`tarsier::ShiftX` translates the event's `x` property in a horizontal axis.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class ShiftX {
        public:
            ShiftX(std::size_t width, int64_t shift, HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the property `x`.
- `HandlEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.
- `width` is the highest `x` possible plus one. As an example, if `x` is in the range `[0, 303]`, then `width` must be 304.
- `shift` is the amount added to each event's `x` property (it can be negative). If the resulting value is outside the range `[0, width - 1]`, the event is not propagated.

`Event` must be specified when using `make_shiftX`:

```cpp
struct Event {
    std::size_t x;
}

auto mirrorX = tarsier::make_shiftX<Event>(304, -10, [](Event event) {
    // do something with event
});
```