In header [&lt;tarsier/maskDisk.hpp&gt;](../blob/master/source/maskDisk.hpp).

`tarsier::MaskDisk` propagates only the events within the specified disk.

The class is defined as:

```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class MaskDisk {
        public:
            MaskDisk(std::pair<std::size_t, std::size_t> center, double radius, HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the properties `x` and `y`.
- `HandlEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.
- `center` is the disk center in the same referential as `x` and `y`.
- `radius` is the disk radius.

`Event` must be specified when using `make_maskDisk`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
}

auto maskDisk = tarsier::make_maskDisk<Event>(std::make_pair(152, 120), 100, [](Event event) {
    // do something with event
});
```