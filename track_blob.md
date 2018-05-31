In header ["../third_party/tarsier/source/track_blob.hpp"](../blob/master/source/track_blob.hpp)

Implemented from [Asynchronous Event-Based Multikernel Algorithm for High-Speed Visual Features Tracking, Lagorce et Al.](https://doi.org/10.1109/TNNLS.2014.2352401).

`tarsier::track_blob` averages the incoming events with a gaussian blob.

```cpp
namespace tarsier {
    /// track_blob averages the incoming events with a gaussian blob.
    template <typename Event, typename Blob, typename EventToBlob, typename HandleBlob>
    class track_blob {
        public:
        track_blob(
            float x,
            float y,
            float sigma_x_squared,
            float sigma_xy,
            float sigma_y_squared,
            float position_inertia,
            float variance_inertia,
            EventToBlob event_to_blob,
            HandleBlob handle_blob);

        /// operator() handles an event.
        virtual void operator()(Event event);
    }
}
```

- `Event` is the input type. It must have at least the properties `t`, `x` and `y`.
- `Blob` is the output type.
- The expression `event_to_blob(event, x, y, sigma_x_squared, sigma_xy, sigma_y_squared)`, where `event` is an `Event` object and `x`, `y`, `sigma_x_squared`, `sigma_xy` and `sigma_y_squared` are floats, must be valid and return a `Blob` object.
- The expression `handle_blob(blob)`, where `blob` is a `Blob` object, must be valid.
- `x` and `y` are the initial coordinates of the blob center.
- `sigma_x_squared` is the initial variance for the x coordinate.
- `sigma_xy` is the initial covariance.
- `sigma_y_squared` is the initial variance for the y coordinate.
- `position_inertia` must be in the range [0, 1]. The smaller it is, the more the blob position changes with each event.
- `variance_inertia` must be in the range [0, 1]. The smaller it is, the more the blob variance changes with each event.

`Event` and `Blob` must be specified when using `make_track_blob`:

```cpp
struct event {
    uint64_t t;
    uint16_t x;
    uint16_t y;
};

struct blob {
    float x;
    float y;
    float sigma_x_squared;
    float sigma_xy;
    float sigma_y_squared;
};

auto track_blob = tarsier::make_track_blobs<event, blob>(
    160,
    120,
    100,
    0,
    100,
    0.9,
    0.9,
    [](event event, x, y, sigma_x_squared, sigma_xy, sigma_y_squared) -> blob {
        return {x, y, sigma_x_squared, sigma_xy, sigma_y_squared};
    },
    [](blob blob) {
        // do something with blob
    }
);
```