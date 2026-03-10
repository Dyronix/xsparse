# xsparse

A lightweight, header-only C++17 library with two sparse containers:

- `sparse_set<T>`: stores unique integral IDs.
- `sparse_map<Key, T>`: stores values by integral key.

Both containers provide sparse lookup with dense, cache-friendly iteration.

## Containers

### `sparse_set<T>`

Include:

```cpp
#include <xsparse_set.h>
```

Main operations:

- `insert(value)`
- `erase(value)`
- `contains(value)`
- `size()`, `empty()`, `clear()`
- Dense iteration via `begin()/end()`
- Dense index access via `operator[](dense_index)`

### `sparse_map<Key, T>`

Include:

```cpp
#include <xsparse_map.h>
```

Main operations:

- `insert(key, value)`, `emplace(key, ...)`
- `insert_or_assign(key, value)`
- `erase(key)`
- `contains(key)`
- `find(key)` / `at(key)` / `operator[](key)`
- `size()`, `empty()`, `clear()`
- Dense iteration over values via `begin()/end()`
- Dense key/value access via `key_at(i)` and `value_at(i)`

## Important Behavior

- Dense order is not stable after `erase` (swap-with-last removal is used).
- Key/ID types must be integral.
- Prefer unsigned or non-negative IDs/keys.
  - `sparse_map` rejects negative keys in lookup/insert paths.
  - `sparse_set` is intended for non-negative IDs.

## Build and Install (CMake)

Prerequisites:

- CMake 3.20+
- C++17 compiler

Configure and build:

```bash
cmake --preset dev
cmake --build --preset build-dev
```

Install locally (preset default):

```bash
cmake --build --preset install-dev
```

Release equivalents:

```bash
cmake --preset release
cmake --build --preset build-release
cmake --build --preset install-release
```

## Use From Another CMake Project

After installing `xsparse`:

```cmake
find_package(xsparse CONFIG REQUIRED)
target_link_libraries(your_target PRIVATE xsparse::xsparse)
```

## Quick Start Samples

### Sample 1: `sparse_set`

```cpp
#include <cstdint>
#include <iostream>
#include <xsparse_set.h>

int main()
{
    sparse_set<std::uint32_t> entities;

    entities.insert(10);
    entities.insert(42);
    entities.insert(7);

    if (entities.contains(42))
    {
        std::cout << "Entity 42 exists\n";
    }

    entities.erase(10);

    std::cout << "Dense iteration: ";
    for (auto id : entities)
    {
        std::cout << id << ' ';
    }
    std::cout << "\n";

    // Dense-indexed access
    for (std::size_t i = 0; i < entities.size(); ++i)
    {
        std::cout << "entities[" << i << "] = " << entities[i] << "\n";
    }
}
```

### Sample 2: `sparse_map`

```cpp
#include <cstdint>
#include <iostream>
#include <string>
#include <xsparse_map.h>

int main()
{
    sparse_map<std::uint32_t, std::string> names;

    names.emplace(1, "Alice");
    names.insert(7, "Bob");
    names.insert_or_assign(7, "Bobby");

    // operator[] inserts default value if key is missing
    names[42] = "Zoe";

    if (const auto* value = names.find(7))
    {
        std::cout << "Key 7 => " << *value << "\n";
    }

    names.erase(1);

    // Dense iteration over values
    std::cout << "Values: ";
    for (const auto& v : names)
    {
        std::cout << v << ' ';
    }
    std::cout << "\n";

    // Key/value iteration by dense index
    for (std::size_t i = 0; i < names.size(); ++i)
    {
        std::cout << names.key_at(i) << " => " << names.value_at(i) << "\n";
    }
}
```