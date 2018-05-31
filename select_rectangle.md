In header ["../third_party/tarsier/source/select_rectangle.hpp"](../blob/master/source/select_rectangle.hpp)

`tarsier::select_rectangle` propagates only the events within the given rectangular window.

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class select_rectangle {
        public:
        select_rectangle(uint16_t left, uint16_t bottom, uint16_t width, uint16_t height, HandleEvent handle_event);

        /// operator() handles an event.
        virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the properties `x` and `y`.
- The expression `handle_event(event)`, where `event` is an `Event` object, must be valid.
- `left` is the rectangle's left side coordinate along the horizontal axis.
- `bottom` is the rectangle's bottom side coordinate along the vertical axis.
- `width` is the rectangle width.
- `height` is the rectangle height.
- `HandleEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.

`Event` must be specified when using `make_select_rectangle`:

```cpp
struct event {
    uint16_t x;
    uint16_t y;
};

auto select_rectangle = tarsier::make_select_rectangle<event>(
    110,
    70,
    100,
    100,
    [](event event) {
        // do something with event
    });
```