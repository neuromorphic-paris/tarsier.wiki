In header ["../third_party/tarsier/source/select_disk.hpp"](../blob/master/source/select_disk.hpp)

`tarsier::SelectDisk` propagates only the events within the specified disk.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class select_disk {
        public:
        select_disk(float x, float y, float radius, HandleEvent handle_event);

        /// operator() handles an event.
        virtual void operator()(event event);
    };
}
```

- `Event` is the input type. It must have at least the properties `x` and `y`.
- The expression `handle_event(event)`, where `event` is an `Event` object, must be valid.
- `x` and `y` are the disk coordinates.
- `radius` is the disk radius in pixels.

`Event` must be specified when using `make_select_disk`:

```cpp
struct event {
    uint16_t x;
    uint16_t y;
};

auto select_disk = tarsier::make_select_disk<event>(
    160,
    120,
    [](event event) {
        // do something with event
    });
```