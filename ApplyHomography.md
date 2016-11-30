In header [&lt;tarsier/applyHomography.hpp&gt;](../blob/master/source/applyHomography.hpp).

`tarsier::ApplyHomography` applies an homography to the events' coordinates. The events' coordinates are implicitly converted to homogeneous coordinates before applying the homography, and normalised afterwards.


```cpp
namespace tarsier {
    template <typename Event, typename HandleEvent>
    class ApplyHomography {
        public:
            ApplyHomography(std::size_t width, std::size_t height, Homography homography, HandleEvent handleEvent);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the property `x`.
- `HandlEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.
- `width` is the highest `x` possible plus one. As an example, if `x` is in the range `[0, 303]`, then `width` must be `304`.
- `height` is the highest `y` possible plus one. As an example, if `y` is in the range `[0, 239]`, then `height` must be `240`.
- ``

`Event` must be specified when using `make_mirrorX`:

```cpp
struct Event {
    std::size_t x;
};

auto mirrorX = tarsier::make_mirrorX<Event>(304, [](Event event) {
    // do something with event
});
```