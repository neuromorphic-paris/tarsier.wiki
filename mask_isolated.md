In header ["../third_party/tarsier/source/mask_isolated.hpp"](../blob/master/source/mask_isolated.hpp)

`tarsier::MaskIsolated` propagates only events that are not isolated spatially or in time.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, std::size_t width, std::size_t height, uint64_t decay, typename HandleEvent>
    class MaskIsolated {
        public:
            MaskIsolated(HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the properties `x`, `y` and `timestamp`.
- `width` is the pixel array width. As an example, if `x` is in the range `[0, 303]`, `width`must be `304`.
- `height` is the pixel array height. As an example, if `y` is in the range `[0, 239]`, `width`must be `240`.
- `decay` is the maximum timestamp difference between two neighboring events for the second to be propagated.
- `HandleEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.

`Event` must be specified when using `make_maskIsolated`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
    uint64_t timestamp;
};

auto maskIsolated = tarsier::make_maskIsolated<Event, 304, 240, 10000>([](Event event) {
    // do something with event
});
```