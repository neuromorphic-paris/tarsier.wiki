In header ["../third_party/tarsier/source/shift_x.hpp"](../blob/master/source/shift_x.hpp)

`tarsier::shift_x` translates the x coordinate.

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class shift_x {
        public:
        shift_x(uint16_t width, int32_t shift, HandleEvent handle_event);

        /// operator() handles an event.
        virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the property `x`.
- The expression `handle_event(event)`, where `event` is an `Event` object, must be valid.
- `width` is the maximum x coordinate plus one (if `x` is in the integer range `[0, 319]`, `width` must be `320`).
- `shift` is the x coordinate translation. It can be positive (shift to the right) or negative (shift to the left).

`Event` must be specified when using `make_shift_x`:

```cpp
struct event {
    uint16_t x;
};

auto shift_x = tarsier::make_shift_x<event>(
    320,
    -10,
    [](event event) {
        // do something with event
    });
```