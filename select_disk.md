In header ["../third_party/tarsier/source/select_disk.hpp"](../blob/master/source/select_disk.hpp)

`tarsier::SelectDisk` propagates only the events within the specified disk.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class SelectDisk {
        public:
            SelectDisk(const double& centerX, const double& centerY, const double& radius, HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the properties `x` and `y`.
- `HandleEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.
- `centerX` is the disk center's x coordinate.
- `centerY` is the disk center's y coordinate.
- `radius` is the disk radius.

`Event` must be specified when using `make_selectDisk`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
};

auto selectDisk = tarsier::make_selectDisk<Event>(152, 120, 100, [](Event event) {
    // do something with event
});
```