[Software projects](../../) / C++17 / SGG

# Card game architecture

Organize a turn into selection, targeting, effect resolution and end phases.

## Code guide

Start with [the entry point](src/main.cpp) and [game loop](src/game.cpp). Compare [phase logic](src/phases/) with [view implementations](src/views/) to see how each interaction is rendered. The [resource registry](src/resource_registry.cpp) manages shared assets.

## Build context

The [CMake configuration](CMakeLists.txt) specifies CMake 3.18 or later, C++17 and the course-provided Simple Graphics Library. It links the bundled Windows library `3rdparty/lib/sggd.lib`. Use a compatible Windows toolchain and keep the [assets](assets/) available at runtime.
