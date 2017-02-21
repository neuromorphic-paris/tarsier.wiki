In header [&lt;tarsier/trackBlobs.hpp&gt;](../blob/master/source/trackBlobs.hpp).

Implemented from [Asynchronous Event-Based Multikernel Algorithm for High-Speed Visual Features Tracking, Lagorce et Al.](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6899691).

`tarsier::TrackBlobs` tracks the incoming events with gaussian blobs. It generates `tarsier::Blob` objects, defined as:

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
- `initialBlobs` contains the initial trackers, that will be used as generators for active trackers.
- `initialTimestamp` is the initial timestamp used to compute activity decays.
- `activityDecay` is the  activity decay time constant.
- `minimumProbability` is the smallest score an event must have to update a tracker. 
- `promotionActivity` is the activity over which a tracker is on the visible layer.
- `deletionActivity` is the activity below which a tracker is deleted.
- `meanInertia` is the update factor for the tracker mean.
- `covarianceInertia` is the update factor for the tracker covariance matrix.
- `repulsionStrength` is the multiplicative constant in the repulsion strength between two trackers.
- `repulsionLength` is the exponential constant in the repulsion strength between two trackers.
- `attractionStrength` is the multiplicative constant in the attraction strength between a tracker generator and its original position.
- `attractionResetDistance` is the distance from its original position over which a tracker generator is reset.
- `pairwiseCalculationsToSkip` is the number of events received between two computations of pairwise forces (repulsion and attraction). Since these forces are expressed as moves without consideration for time, increasing the `pairwiseCalculationsToSkip` will reduce the forces impacts. To get a similar behavior regardless the `pairwiseCalculationsToSkip`, one must adapt `repulsionStrength` and `attractionStrength`.

`Event` must be specified when using `make_trackBlobs`:

```cpp
struct Event {
    std::size_t x;
    std::size_t y;
    uint64_t timestamp;
};

auto trackBlobs = tarsier::make_trackBlobs<Event>(
    {
        tarsier::Blob{38 * 1, 40 * 1, 250, 0, 250},
        tarsier::Blob{38 * 3, 40 * 1, 250, 0, 250},
        tarsier::Blob{38 * 5, 40 * 1, 250, 0, 250},
        tarsier::Blob{38 * 7, 40 * 1, 250, 0, 250},
        tarsier::Blob{38 * 1, 40 * 3, 250, 0, 250},
        tarsier::Blob{38 * 3, 40 * 3, 250, 0, 250},
        tarsier::Blob{38 * 5, 40 * 3, 250, 0, 250},
        tarsier::Blob{38 * 7, 40 * 3, 250, 0, 250},
        tarsier::Blob{38 * 1, 40 * 5, 250, 0, 250},
        tarsier::Blob{38 * 3, 40 * 5, 250, 0, 250},
        tarsier::Blob{38 * 5, 40 * 5, 250, 0, 250},
        tarsier::Blob{38 * 7, 40 * 5, 250, 0, 250},
    },
        0, // initialTimestamp
      1e5, // activityDecay
        0, // minimumProbability
        1, // promotionActivity
      0.1, // deletionActivity
     0.99, // meanInertia
     0.99, // covarianceInertia
        1, // repulsionStrength
       20, // repulsionLength
     0.05, // attractionStrength
      100, // attractionResetDistance
    10000, // pairwiseCalculationsToSkip
    [](std::size_t id, const tarsier::Blob& blob) {
        // do something with blob (created on the visible layer or promoted to the visible layer)
    },
    [](std::size_t id, const tarsier::Blob& blob) {
        // do something with blob (updated, already on the visible layer)
    },
    [](std::size_t id, const tarsier::Blob& blob) {
        // do something with blob (demoted to the hidden layer)
    },
    [](std::size_t id, const tarsier::Blob& blob) {
        // do something with blob (created on the hidden layer or promoted to the hidden layer)
    },
    [](std::size_t id, const tarsier::Blob& blob) {
        // do something with blob (updated, already on the hidden layer)
    },
    [](std::size_t id, const tarsier::Blob& blob) {
        // do something with blob (demoted to the visible layer)
    },
    [](std::size_t id, const tarsier::Blob& blob) {
        // do something with blob (deleted)
    }
);
```