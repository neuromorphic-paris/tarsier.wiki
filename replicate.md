In header ["../third_party/tarsier/source/replicate.hpp"](../blob/master/source/replicate.hpp)

`tarsier::replicate` triggers several handlers for each event.

```cpp
namespace tarsier {
    template <typename Event, typename... HandleEventCallbacks>
    class replicate {
        public:
        replicate(HandleEventCallbacks... handle_event_callbacks)
        

        /// operator() handles an event.
        virtual void operator()(Event event);
    };
}
```

- `Event` is the input type.
- `handle_event_callbacks` is any number of event handlers. The expression `handle_event(event)`, where `event` is an `Event` object, must be valid for each callback.

`Event` must be specified when using `make_replicate`:

```cpp
struct event {};

auto replicate = tarsier::make_replicate<event>(
    [](event event) {
        // do something with event
    },
    [](event event) {
        // do something else with event
    },
    [](event event) {
        // do a third thing with event
    }
);
```