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

- `Event` is the input type. It must have at least the properties `x`, `y` and `timestamp`.
- `FlowEvent` is the output type.
- `width` is the pixel array width. As an example, if `x` is in the range `[0, 303]`, `width`must be `304`.
- `height` is the pixel array height. As an example, if `y` is in the range `[0, 239]`, `width`must be `240`.
- `window` is the half-length of the edges of the square window used to fit a plane in the algorithm. If `window` is `2`, then the actual window will be a 5-by-5 pixels square.
- `numberOfMostRecentEvents` is the number of events within the window used to actually fit the plane. If more events are present in the window, only the most recent are used. If less events are present, the flow is not calculated. Only events that happened less than `lifespan` seconds ago are taken into account.
- `lifespan` is the oldest an event can be to be used in a flow calculation. `lifespan` is expressed in microseconds.
- `FlowEventFromEvent` creates a flow event from an event and the speeds alongside the x and y axis in pixels per microsecond. The expression `flowEventFromEvent(Event event, double vx, double vy)` must be valid and return a `FlowEvent`.
- `HandleFlowEvent` is the event handler. The expression `handleFlowEvent(flowEvent)`, where `flowEvent` is a `FlowEvent`, must be valid.

`Event` and `FlowEvent` must be specified when using `make_computeFlow`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
    uint64_t timestamp;
};

struct FlowEvent {
    std::size_t x;
    std::size_t y;
    uint64_t timestamp;
    double vx;
    double vy;
};

auto computeFlow = make_computeFlow<Event, FlowEvent, 304, 240, 2, 15, 1000000>(
    [](Event event, double vx, double vy) {
        return FlowEvent{event.x, event.y, event.timestamp, vx, vy};
    },
    [](FlowEvent flowEvent) {
        // do something with flowEvent
    }
);
```