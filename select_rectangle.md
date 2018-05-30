In header ["../third_party/tarsier/source/select_rectangle.hpp"](../blob/master/source/select_rectangle.hpp)

`tarsier::SelectRectangle` propagates only the events within the specified rectangular window.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, std::size_t left, std::size_t bottom, std::size_t width, std::size_t height, typename HandleEvent>
    class SelectRectangle {
        public:
            SelectRectangle(HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the properties `x` and `y`.
- `left` is the rectangle's left side coordinate along the horizontal axis.
- `bottom` is the rectangle's bottom side coordinate along the vertical axis.
- `width` is the rectangle width.
- `height` is the rectangle height.
- `HandleEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.

`Event` must be specified when using `make_selectRectangle`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
};

auto selectRectangle = tarsier::make_selectRectangle<Event, 50, 50, 204, 140>([](Event event) {
    // do something with event
});
```