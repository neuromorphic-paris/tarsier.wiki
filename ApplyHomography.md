In header [&lt;tarsier/applyHomography.hpp&gt;](../blob/master/source/applyHomography.hpp).

`tarsier::ApplyHomography` applies an homography to the events' coordinates. The events' coordinates are implicitly converted to homogeneous coordinates before applying the homography, and normalised afterwards. It uses a `tarsier::Homography` object, defined as:

```cpp
namespace tarsier {

    /// Homography represents an homography matrix.
    /// zz is assumed to be normalized to one (hence it does not appear in the homography parameters).
    struct Homography {
        double xx;
        double xy;
        double xz;
        double yx;
        double yy;
        double yz;
        double zx;
        double zy;
    };
}
```

The class tarsier::ApplyHomography is defined as:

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
- `homography` is the homography used to transform each event. The computation realized by the filter is equivalent to (in pseudo code):

```
let v1 be a 3-by-1 column vector
v1[0] <- event.x
v1[1] <- event.y
v1[2] <- 1
v1 <- H * v1, where H is the tomography's matrix
v1[0] <- round(v1[0] / v1[2])
v1[1] <- round(v1[1] / v1[2])
if v1[0] is positive and smaller than width and v1[1] is positive and smaller than height then
    event.x <- v1[0]
    event.y <- v1[1]
    handleEvent(event)
end
```

`Event` must be specified when using `make_applyHomography`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
};

auto applyHomography = tarsier::make_applyHomography<Event>(
    304, 
    240, 
    tarsier::Homography{1.0195, -0.0158, 10.1996, 0.0047, 1.0057, 9.9573, 0.0, 0.0},
    [](Event event) {
        // do something with event
    }
);
```