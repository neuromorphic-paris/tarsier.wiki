In header [&lt;tarsier/trackBlobs.hpp&gt;](../blob/master/source/trackBlobs.hpp).

Implemented from [Asynchronous Event-Based Multikernel Algorithm for High-Speed Visual Features Tracking, Lagorce et Al.](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6899691).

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
        typename HandlePromotedHiddenBlob,
        typename HandleUpdatedHiddenBlob,
        typename HandleDemotedHiddenBlob,
        typename HandleDeletedBlob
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
                HandlePromotedHiddenBlob handlePromotedHiddenBlob,
                HandleUpdatedHiddenBlob handleUpdatedHiddenBlob,
                HandleDemotedHiddenBlob handleDemotedHiddenBlob,
                HandleDeletedBlob handleDeletedBlob
            );

            /// operator() handles an event.
            virtual void operator()(Event event);
    }
}
```

- `Event` is the input type. It must have at least the properties `x`, `y` and `timestamp`.
- `HandlePromotedBlob` handles a blob created on the visible layer or moved from the hidden layer to the visible layer. The expression `handlePromotedBlob(std::size_t id, const tarsier::Blob& blob)`, where `id` is a unique number identifying the blob, must be valid.
- `HandleUpdatedBlob` handles a change in a visible blob. The expression `handleUpdatedBlob(std::size_t id, const tarsier::Blob& blob)`, where `id` is a unique number identifying the blob, must be valid.
- `HandleDemotedBlob` handles a blob moved from the visible layer to the hidden layer. The expression `handleDemotedBlob(std::size_t id, const tarsier::Blob& blob)`, where `id` is a unique number identifying the blob, must be valid.
- `HandlePromotedHiddenBlob` handles a blob created on the hidden layer or moved from the visible layer to the hidden layer. The expression `handlePromotedHiddenBlob(std::size_t id, const tarsier::Blob& blob)`, where `id` is a unique number identifying the blob, must be valid.
- `HandleUpdatedHiddenBlob` handles a change in a hidden blob. The expression `handleUpdatedHiddenBlob(std::size_t id, const tarsier::Blob& blob)`, where `id` is a unique number identifying the blob, must be valid.
- `HandleDemotedHiddenBlob` handles a blob moved from the hidden layer to the visible layer. The expression `handleDemotedHiddenBlob(std::size_t id, const tarsier::Blob& blob)`, where `id` is a unique number identifying the blob, must be valid.
- `HandleDeletedBlob` handles a blob removed from any layer. The expression `handleDeletedBlob(std::size_t id, const tarsier::Blob& blob)`, where `id` is a unique number identifying the blob, must be valid.
- `initialBlobs` contains the initial blobs, that will be used as generators for active trackers.
- `initialTimestamp`
- `activityDecay`
- `minimumProbability`
- `promotionActivity`
- `deletionActivity`
- `meanInertia`
- `covarianceInertia`
- `repulsionStrength`
- `repulsionLength`
- `attractionStrength`
- `attractionResetDistance`
- `pairwiseCalculationsToSkip`

`Event` must be specified when using `make_trackBlobs`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
    int64_t timestamp;
};

auto trackBlobs = tarsier::make_trackBlobs<Event>(

    [](std::size_t id, const tarsier::Blob& blob) {
        // do something with event
    }
);
```