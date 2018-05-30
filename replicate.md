In header ["../third_party/tarsier/source/replicate.hpp"](../blob/master/source/replicate.hpp)

`tarsier::Replicate` triggers several handlers for each event.

```cpp
namespace tarsier {
    template <typename Event, typename ...HandleEventCallbacks>
    class Replicate {
        public:
            Replicate(HandleEventCallbacks... handleEventCallbacks);

            /// operator() handles an event.
            virtual void operator()(Event event);
    };
}
```

- `Event` is the input type. There are no requirements on `Event`.
- `HandleEventCallbacks` is any number of event handlers. The expression `handleEvent(event)`, where `event` is an `Event`, must be valid for each callback.

`Event` must be specified when using `make_replicate`:

```cpp
struct Event {};

auto replicate = tarsier::make_replicate<Event>(
    [](Event event) {
        // do something with event
    },
    [](Event event) {
        // do something else with event
    },
    [](Event event) {
        // do something more with event
    }
);
```