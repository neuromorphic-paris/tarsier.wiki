`tarsier::AveragePosition` implements a moving mean algorithm to compute the mean position of the given events. It generates `tarsier::Position` objects, defined as:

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
