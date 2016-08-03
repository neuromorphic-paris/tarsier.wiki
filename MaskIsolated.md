In header [&lt;tarsier/maskIsolated.hpp&gt;](../blob/master/source/maskIsolated.hpp).

`tarsier::MaskIsolated` propagates only events that are not isolated spatially or in time.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class MaskIsolated {
        public:
            MaskIsolated(std::size_t width, std::size_t height, uint64_t decay, HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the properties `x`, `y` and `timestamp`.
- `HandlEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.
- `width` is the rectangle's left side coordinate along the horizontal axis.
- `bottom` is the rectangle's bottom side coordinate along the vertical axis.
- `width` is the rectangle width.
- `height` is the rectangle height.

`Event` must be specified when using `make_selectRectangle`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
}

auto selectRectangle = tarsier::make_selectRectangle<Event>(50, 50, 204, 140, [](Event event) {
    // do something with event
});
```