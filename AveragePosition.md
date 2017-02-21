`tarsier::AveragePosition` implements a moving mean algorithm to compute the mean position of the given events. It generates `tarsier::Position` objects, defined as:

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

The class `tarsier::TrackBlobs` is defined as: