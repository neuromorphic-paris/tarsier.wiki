In header ["../third_party/tarsier/source/stitch.hpp"](../blob/master/source/stitch.hpp)

`tarsier::stitch` turns a stream of threshold crossings into a stream of time deltas.

```cpp
namespace tarsier {
    template <typename ThresholdCrossing, typename Event, typename ThresholdCrossingToEvent, typename HandleEvent>
    class stitch {
        public:
        stitch(
            uint16_t width,
            uint16_t height,
            ThresholdCrossingToEvent threshold_crossing_to_event,
            HandleEvent handle_event);

        /// operator() handles a threshold crossing.
        virtual void operator()(ThresholdCrossing threshold_crossing);
    };
}
```

- `ThresholdCrossing` is the input type. It must have at least the properties `t`, `x`, `y` and `is_second`.
- `Event` is the output type.
- The expression `threshold_crossing_to_event(threshold_crossing, delta_t)`, where `threshold_crossing` is a `ThresholdCrossing` object and `delta_t` is a `uint64_t`, must be valid and return an `Event` object.
- The expression `handle_event(event)`, where `event` is an `Event` object, must be valid.
- `width` and `height` are the maximum x and y coordinates plus one (if `x` is in the integer range `[0, 319]`, `width` must be `320`).

`ThresholdCrossing` and `Event` must be specified when using `make_stitch`:

```cpp
struct threshold_crossing {
    uint64_t t;
    uint16_t x;
    uint16_t y;
    bool is_second;
};

struct event {
    uint16_t x;
    uint16_t y;
    uint64_t delta_t;
};

auto stitch = make_stitch<threshold_crossing, event>(
    320,
    240,
    [](threshold_crossing threshold_crossing, uint64_t delta_t) -> event {
        return {threshold_crossing.x, threshold_crossing.y, delta_t};
    },
    [](event event) {
        // do something with event
    }
);
```