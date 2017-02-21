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
