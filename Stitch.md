In header [&lt;tarsier/stitch.hpp&gt;](../blob/master/source/stitch.hpp).

`tarsier::Stitch` produces events when two threshold crossings are received from the same pixel.

The class is defined as:

```cpp
namespace tarsier {
    template <typename ThresholdCrossing, typename Event, typename EventFromThresholdCrossing, typename HandleEvent>
    class Stitch {
        public:
            Stitch(std::pair<std::size_t, std::size_t> size, EventFromThresholdCrossing eventFromThresholdCrossing, HandleEvent handleEvent);

            /// operator() handles a threshold crossing.
            virtual void operator()(ThresholdCrossing thresholdCrossing);
    };
}
```

- `ThresholdCrossing` is the input type. It must have at least the properties `x`, `y`, `timestamp` and `isSecond`.
- `Event` is the output type.
- `EventFromThresholdCrossing` creates an event from a threshold crossing and the time difference between two threshold crossings. The expression `eventFromThresholdCrossing(const ThresholdCrossing& secondThresholdCrossing, uint64_t timeDelta)`must be valid and return an `Event`.
- `HandlEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.
- `size` is the pixel array size. As an example, if `x` is in the range `[0, 303]` and `y` is in the range `[0, 239]`, `size` must be `std::pair<std::size_t, std::size_t>(304, 240)`.

`ThresholdCrossing` and `Event` must be specified when using `make_stitch`:

```cpp
struct ThresholdCrossing {
    std::size_t x;
    std::size_t y;
    int64_t timestamp;
    bool isSecond;
}

struct Event {
    std::size_t x;
    std::size_t y;
    uint64_t timeDelta;
}

auto stitch = make_stitch<ThresholdCrossing, Event>(
    std::make_pair(304, 240), 
    [](const ThresholdCrossing& secondThresholdCrossing, uint64_t timeDelta) {
        return Event{secondThresholdCrossing.x, secondThresholdCrossing.y, timeDelta};
    },
    [](Event event) {
       // do something with event
    }
);
```