In header ["../third_party/tarsier/source/compute_activity.hpp"](../blob/master/source/compute_activity.hpp)

`tarsier::compute_activity` evaluates the activity at each pixel, using an exponential decay.

```cpp
template <typename Event, typename Activity, typename EventToActivity, typename HandleActivity>
    class compute_activity {
        public:
        compute_activity(
            uint16_t width,
            uint16_t height,
            uint64_t decay,
            EventToActivity event_to_activity,
            HandleActivity handle_activity);

        /// operator() handles an event.
        virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. At least it must have the property`timestamp`.
- `ActivityEvent` is the output type.
- `lifespan` is the oldest an event can be to be used in a activity calculation. `lifespan` is expressed in microseconds.
- `ActivityEventFromEvent` creates an activity event from an event. It superseeds the input event type with 'activity', which corresponds to the overall activity. The expression `activityEventFromEvent(Event event, double activity)` must be valid and return an `ActivityEvent`.
- `HandleActivityEvent` is the event handler. The expression `handleActivityEvent(activityEvent)`, where `activityEvent` is a `ActivityEvent`, must be valid.

`Event` and `Activity` must be specified when using `make_computeActivity`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
    uint64_t timestamp;
};

struct ActivityEvent {
    std::size_t x;
    std::size_t y;
    uint64_t timestamp;
    double activity;
};

auto computeActivity = make_computeActivity<Event, ActivityEvent, 30000>(
    [](Event event, double activity) {
        return ActivityEvent{event.x, event.y, event.timestamp, activity};
    },
    [](ActivityEvent activityEvent) {
        // do something with activityEvent
    }
);
```