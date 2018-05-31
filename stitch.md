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
- The expression `threshold_crossing_to_event(threshold_crossing, t_delta)`, where `threshold_crossing` is a `ThresholdCrossing` object and `t_delta` a `uint64_t`, must be valid and return an `Event` object.
- The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.

`ThresholdCrossing` and `Event` must be specified when using `make_stitch`:

```cpp
struct ThresholdCrossing {
    std::size_t x;
    std::size_t y;
    uint64_t timestamp;
    bool isSecond;
}

struct Event {
    std::size_t x;
    std::size_t y;
    uint64_t timeDelta;
}

auto stitch = make_stitch<ThresholdCrossing, Event, 304, 240>(
    [](ThresholdCrossing secondThresholdCrossing, uint64_t timeDelta) {
        return Event{secondThresholdCrossing.x, secondThresholdCrossing.y, timeDelta};
    },
    [](Event event) {
        // do something with event
    }
);
```