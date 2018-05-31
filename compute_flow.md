In header ["../third_party/tarsier/source/compute_flow.hpp"](../blob/master/source/compute_flow.hpp)

`tarsier::compute_flow` evaluates the optical flow.

```cpp
namespace tarsier {
    template <typename Event, typename Flow, typename EventToFlow, typename HandleFlow>
    class compute_flow {
        public:
        compute_flow(
            uint16_t width,
            uint16_t height,
            uint16_t spatial_window,
            uint64_t temporal_window,
            std::size_t minimum_number_of_events,
            EventToFlow event_to_flow,
            HandleFlow handle_flow);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the properties `x`, `y` and `t`.
- `Activity` is the output type.
- The expression `event_to_activity(event, x, y)`, where `event` is an `Event` object and `x` and `y` are floats, must be valid and return an `Activity` object.
- The expression `handle_activity(activity)`, where `activity` is a `Activity` object, must be valid.
- `width` and `height` are the maximum `x` and `y` coordinates plus one (if `x` is in the integer range `[0, 319]`, width must be `320`).
- `decay` is the activity's exponential decay.

`Event` and `Activity` must be specified when using `make_compute_activity`:

```cpp
struct event {
    uint16_t x;
    uint16_t y;
};

struct activity {
    uint16_t x;
    uint16_t y;
    float value;
};

auto compute_activity = tarsier::make_compute_activity<event, activity>(
    320,
    240,
    1e6
    [](event event, float value) -> activity {
        return {event.x, event.y, value};
    },
    [](activity activity) {
        // do something with activity
    });
```
