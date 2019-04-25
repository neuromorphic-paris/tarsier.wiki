In header ["../third_party/tarsier/source/hash.hpp"](../blob/master/source/hash.hpp)

`tarsier::hash` calculates the MurmurHash (128 bits, x64). Unlike most event handlers, it calls its delegate only once, upon destruction.

```cpp
namespace tarsier {
    template <typename Uint, typename HandleUint64Pair>
    class hash {
        public:
        hash(HandleUint64Pair handle_uint64_pair);

        /// operator() handles an event.
        virtual void operator()(Uint uint);
    };
}
```

- `Uint` is the input type. It must be either `uint8_t`, `uint16_t`, `uint32_t` or `uint64_t`.
- The expression `handle_uint64_pair(hash_value)`, where `hash_value` is an `std::pair<uint64_t, uint64_t>` object, must be valid. The `hash_value` parameter represents the 128-bits calculated hash, split into two 64-bits integer. The first integer of the pair contains the bytes 0 to 7, the second the bytes 8 to 15.

`Uint` must be specified when using `make_hash`:

```cpp
auto hash = tarsier::make_hash<uint64_t>(
    [](std::pair<uint64_t, uint64_t> hash_value) {
        // do something with the hash value
    });
```