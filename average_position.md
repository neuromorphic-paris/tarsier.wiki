In header ["../third_party/tarsier/source/average_position.hpp"](../blob/master/source/average_position.hpp)

`tarsier::AveragePosition` calculates the average position of the given events. An exponential event-wise decay is used as weight. It generates `tarsier::Position` objects, defined as:

```cpp
namespace tarsier {

    /// Position represents a position in pixel coordinates.
    struct Position {

        /// x represents the coordinate of the flow on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        double x;

        /// y represents the coordinate of the flow on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases bottom to top.
        double y;
    };
}
```

The class `tarsier::AveragePostion` is defined as:

```cpp
namespace tarsier {

    /// AveragePosition calculates the average position of the given events.
    /// An exponential event-wise decay is used as weight.
    template <typename Event, typename HandlePosition>
    class AveragePosition {
        public:
            AveragePosition(double inertia, std::size_t eventsToReceive, HandlePosition handlePosition);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. It must have at least the properties `x` and `y`.
- `HandlePosition` is the position handler. The expression `handlePosition(position)`, where `position` is a `tarsier::Position`, must be valid.
- `inertia` must be in the range [0, 1]. The mean position's components are updated with the rule `newComponent = inertia * oldComponent + (1 - inertia) * eventComponent`.
- `eventsToReceive` is the number of events that must be received before the first position is dispatched. It allows for a better initialization.

`Event` must be specified when using `make_averagePosition`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
};

auto averagePosition = tarsier::make_averagePosition<Event>(0.5, 10, [](tarsier::Position position) {
    // do something with position
});
```