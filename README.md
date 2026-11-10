# CMap: Arena-Backed, Type-Safe Hash Map Library

A lightweight, high-performance, generic hash map implementation for C using separate chaining for collision resolution. `CMap` leverages compile-time type deduction (`typeof`) and an external **Arena Allocator** (with optional heap fallback) to store values of any type directly by value, eliminating `void *` casting, fragmentation, and manual node-by-node cleanup.

---

## Dependencies

This library requires an Arena Allocator and the Segmented Vector (`container`) library to manage internal storage and key collections:

- **Arena Allocator**: [https://github.com/mainak55512/arena.git](https://github.com/mainak55512/arena.git)
- **Container Utilities**: [https://github.com/mainak55512/container.git](https://github.com/mainak55512/container.git)

---

## Features

- **Compile-Time Type Safety (`Cmap(T)`):** Declare typed maps (`Cmap(int)`, `Cmap(char *)`, `Cmap(MyStruct)`) where `map_add()` and `map_get()` automatically deduce value types without `void *` casting or heap-allocating primitives.
- **Direct Read/Write via `map_get()`:** `map_get(map, key)` returns a modifiable lvalue, supporting both reading (`int x = map_get(map, "k");`) and in-place mutation (`map_get(map, "k") += 10;`).
- **External Arena Integration (with Heap Fallback):** Pass an `Arena *` to allocate map metadata, segmented buckets, and entries on a shared arena, or pass `NULL` to fall back to aligned heap allocation.
- **Single-Allocation Entries:** Combines the `Entry` metadata, aligned value payload, and key string into a single contiguous allocation using a C99 flexible array member (`char data[]`).
- **Cached Hashes & Bitwise Indexing:** Stores the 64-bit hash inside each entry and uses power-of-2 bucket masks (`hash & (capacity - 1)`) for 1-cycle indexing, fast collision rejection prior to `strcmp()`, and zero-rehash resizing.
- **Zero-Waste Dynamic Resizing:** Automatically doubles bucket capacity when exceeding the load factor threshold (`0.75`) by extending the underlying segmented `Vector` in place without abandoning old bucket arrays in the arena.
- **$O(1)$ Key Introspection & Removal:** Maintains an active `Vector(char *)` of keys for instant $O(1)$ `map_keys()` retrieval and uses swap-and-pop indexing for $O(1)$ key removal in `map_remove()`.

---

## Building with CMake

This project is configured to be built as a static library using `C99` (or later).

### Prerequisites

- **CMake**: Version 4.1.2 or higher
- **Compiler**: GCC or Clang

### Build Steps

You can add the library to your **[flint](https://github.com/mainak55512/flint)** project directly:

```bash
flint add [https://github.com/mainak55512/Cmap@v0.2.0](https://github.com/mainak55512/Cmap@v0.2.0)

```

Or if you are using CMake, follow the steps below:

1. Clone the repository and navigate to the project folder.
2. Create a build directory:
```bash
mkdir build && cd build

```


3. Generate the build files and compile:
```bash
cmake ..
make

```



This will produce a static library named `libcmap.a` from the source file `lib/cmap.c`.

---

## API Reference

### Initialization & Lifecycle

| Function / Macro | Description | C Signature (as seen by user) |
| --- | --- | --- |
| `Cmap(TYPE)` | Declares a typed hash map pointer for compile-time type checking and value deduction. | `Cmap(TYPE) map` |
| `map_init` | Allocates and initializes a new `Cmap` backed by `Arena *` (or `NULL` for manual heap management). | `Cmap(TYPE) map_init(Arena *arena)` |
| `map_free` | Releases all map resources when initialized with `NULL` (safe pointer-nulling no-op if backed by an `Arena`). | `void map_free(Cmap(TYPE) *map)` |

### Access, Mutation & Introspection

| Function / Macro | Description | C Signature (as seen by user) |
| --- | --- | --- |
| `map_add` | Inserts or updates a key-value pair by copying `val` directly into the entry. | `void map_add(Cmap(TYPE) map, const char *key, TYPE val)` |
| `map_get` | Looks up `key` and returns a **modifiable lvalue** of type `TYPE`. | `TYPE map_get(Cmap(TYPE) map, const char *key)` |
| `map_has` | Returns `true` if `key` exists in the map, or `false` otherwise. | `bool map_has(Cmap(TYPE) map, const char *key)` |
| `map_remove` | Removes `key` from the map and updates the internal key list in $O(1)$ time. Returns `true` if removed. | `bool map_remove(Cmap(TYPE) map, const char *key)` |
| `map_keys` | Returns the internal `Vector(char *)` containing all active keys in $O(1)$ time. | `Vector(char *) map_keys(Cmap(TYPE) map)` |
| `map_len` | Returns the total number of active key-value pairs in $O(1)$ time. | `size_t map_len(Cmap(TYPE) map)` |

---

## Usage Example

```c
#include <cmap.h>
#include <stdio.h>

int main(void) {
    Arena *arena = arena_init(4096);

    // 1. Initialize typed maps (pass NULL instead of arena for manual heap allocation)
    Cmap(int) scores = map_init(arena);
    Cmap(char *) roles = map_init(arena);

    // 2. Insert key-value pairs directly by value (no void* casting or & addresses needed)
    map_add(scores, "Alice", 95);
    map_add(scores, "Bob", 88);
    map_add(scores, "Charlie", 92);

    map_add(roles, "Alice", "Admin");
    map_add(roles, "Bob", "Maintainer");

    // 3. Lookup and mutate values in-place using map_get()
    printf("Alice's Role: %s (Score: %d)\n",
           map_get(roles, "Alice"),
           map_get(scores, "Alice"));

    map_get(scores, "Bob") = 100; // Direct lvalue assignment!

    // 4. Safe existence check & pointer lookup
    if (map_has(scores, "Charlie")) {
        int *charlie_score = map_get_ptr(scores, "Charlie");
        printf("Charlie's Score: %d\n", *charlie_score);
    }

    // 5. O(1) key introspection and iteration
    Vector(char *) keys = map_keys(scores);
    printf("Total Keys in scores: %zu\n", map_len(scores));

    for (int i = 0; i < length(keys); i++) {
        char *k = at(keys, i);
        printf("  %s -> %d\n", k, map_get(scores, k));
    }

    // 6. Remove an entry
    map_remove(scores, "Charlie");

    // 7. Reclaim all memory (maps, buckets, entries, and key vectors) at once
    // Note: map_free(&scores) is only required if initialized with map_init(NULL)
    arena_free(&arena);
    return 0;
}
```

---

## Memory Management Strategy

Standard hash map implementations in C typically perform separate `malloc` calls for every `Entry` node, key string copy, bucket array allocation, and resize operation. This leads to scattered heap allocations, pointer chasing, and tedious traversal loops during cleanup.

By accepting an external `Arena *` and backing its bucket array with a segmented `Vector`, `CMap` optimizes memory layout across three levels:

1. **Contiguous Single-Allocation Nodes:** Each entry packs `[ Entry Header | Value Payload | Key String ]` into a single aligned arena allocation, cutting allocator calls in half and keeping keys and values in the same CPU cache line.
2. **Zero-Copy Bucket Growth:** When resizing, `CMap` expands its segmented bucket vector in place and relinks existing nodes using their cached hashes—wasting zero bytes in the arena and avoiding string re-hashing.
3. **Effortless Lifecycle Management:** A single call to `arena_free(&arena)` reclaims multiple maps, vectors, and strings simultaneously in $O(1)$ time without walking bucket chains.

