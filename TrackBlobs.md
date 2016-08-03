In header [&lt;tarsier/trackBlobs.hpp&gt;](../blob/master/source/trackBlobs.hpp).

`tarsier::TrackBlobs` tracks the incoming events with gaussian blobs. It uses `tarsier::Blob` objects, defined as:

```cpp
namespace tarsier {

    /// Blob represents a tracked gaussian blob.
    struct Blob {

        /// x is the gaussian blob center's x coordinate.
        double x;

        /// y is the gaussian blob center's y coordinate.
        double y;

        /// squaredSigmaX is the variance along the x axis.
        double squaredSigmaX;
        
        /// sigmaXY is the covariance of the x and y axis.
        double sigmaXY;
        
        /// squaredSigmaY is the variance along the y axis.
        double squaredSigmaY;
    };
}
```

The class `tarsier::TrackBlobs` is defined as:

```cpp
namespace tarsier {
    template <
        typename Event,
        typename HandlePromotedBlob,
        typename HandleUpdatedBlob,
        typename HandleDemotedBlob,
        typename HandleDeletedBlob,
        typename HandlePromotedHiddenBlob,
        typename HandleUpdatedHiddenBlob,
        typename HandleDemotedHiddenBlob,
        typename HandleDeletedHiddenBlob
    >
    class TrackBlobs {
        public:
            TrackBlobs(
                std::vector<Blob> initialBlobs,
                int64_t initialTimestamp,
                double activityDecay,
                double minimumProbability,
                double promotionActivity,
                double deletionActivity,
                double meanInertia,
                double covarianceInertia,
                double repulsionStrength,
                double repulsionLength,
                double attractionStrength,
                double attractionResetDistance,
                std::size_t pairwiseCalculationsToSkip,
                HandlePromotedBlob handlePromotedBlob,
                HandleUpdatedBlob handleUpdatedBlob,
                HandleDemotedBlob handleDemotedBlob,
                HandleDeletedBlob handleDeletedBlob,
                HandlePromotedHiddenBlob handlePromotedHiddenBlob,
                HandleUpdatedHiddenBlob handleUpdatedHiddenBlob,
                HandleDemotedHiddenBlob handleDemotedHiddenBlob,
                HandleDeletedHiddenBlob handleDeletedHiddenBlob
            );

            /// operator() handles an event.
            virtual void operator()(Event event);
    }
}
```

- `Event` is the input type. It must have at least the properties `x`, `y` and `timestamp`.
- `HandlEvent` is the event handler. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid.

- `initialBlobs` 


                int64_t initialTimestamp,
                double activityDecay,
                double minimumProbability,
                double promotionActivity,
                double deletionActivity,
                double meanInertia,
                double covarianceInertia,
                double repulsionStrength,
                double repulsionLength,
                double attractionStrength,
                double attractionResetDistance,


- `decay` is the maximum timestamp difference between two neighboring events for the second to be propagated.

`Event` must be specified when using `make_maskIsolated`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
    int64_t timestamp;
};

auto maskIsolated = tarsier::make_maskIsolated<Event>(304, 240, 10000, [](Event event) {
    // do something with event
});
```