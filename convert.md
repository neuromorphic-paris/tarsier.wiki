In header ["../third_party/tarsier/source/convert.hpp"](../blob/master/source/convert.hpp)

`tarsier::convert` maps a type to another.

```cpp
namespace tarsier {
    template <typename Event, typename EventToConvertedEvent, typename HandleConvertedEvent>
    class convert {
        public:
        convert(EventToConvertedEvent event_to_converted_event, HandleConvertedEvent handle_converted_event);

        /// operator() handles an event.
        virtual void operator()(Event event);
    }
}