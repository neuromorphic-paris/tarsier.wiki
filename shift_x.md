In header ["../third_party/tarsier/source/shift_x.hpp"](../blob/master/source/shift_x.hpp)

`tarsier::ShiftX` translates the event's `x` property in a horizontal axis.

```cpp
namespace tarsier {
    template <typename Event, std::size_t width, int64_t shift, typename HandleEvent>
    class ShiftX {
        public:
            ShiftX(HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the property `x`.
- `width` is the highest `x` possible plus one. As an example, if `x` is in the range `[0, 303]`, then `width` must be `304`.
- `shift` is the amount added to each event's `x` property (it can be negative). If the resulting value is outside the range `[0, width - 1]`, the event is not propagated.
- `HandleEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.

`Event` must be specified when using `make_shiftX`:

```cpp
struct Event {
    std::size_t x;
};

auto shiftX = tarsier::make_shiftX<Event, 304, -10>([](Event event) {
    // do something with event
});
```