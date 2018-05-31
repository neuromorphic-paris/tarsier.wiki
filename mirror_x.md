In header ["../third_party/tarsier/source/mirror_x.hpp"](../blob/master/source/mirror_x.hpp)

`tarsier::mirror_x` mirror_x inverts the x coordinate.

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class mirror_x {
        public:
        mirror_x(uint16_t width, HandleEvent handle_event)

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the property `x`.
- The expression `handle_event(event)`, where `event` is an `Event` object, must be valid.
- `width` is the maximum `x` coordinate plus one (if `x` is in the integer range `[0, 319]`, width must be `320`).

`Event` must be specified when using `make_mirror_x`:

```cpp
struct event {
    uint16_t x;
};

auto mask_mirror_x = tarsier::make_mirror_x<event>(
    320,
    [](event event) {
        // do something with event
    });
```