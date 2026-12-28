# OCCT Meridian

The modeling kernel for [FreeCAD Meridian](https://github.com/eldar158/FreeCAD_Meridian). The main branch contains the library sources from [Open CASCADE Technology 8.0.1](https://github.com/Open-Cascade-SAS/OCCT/tree/b8f597c677811d1f9f4d8a97f5ae2825c0353a42) with the Meridian changes applied. Use the [FreeCAD build guide](https://github.com/eldar158/FreeCAD_Meridian/tree/main/contrib/meridian) to build the matching pair.

## Changes

- TKFillet and TKBool include the Meridian changes for tangency checks, rounded ends, tangent corners, disconnected walls, shifted cylinder parameters and staggered chamfer ends.
- TKFillet stops safely when a boundary curve needed for trimming is missing.
- TKShHealing includes the [upstream fix for mirrored conical faces](https://github.com/Open-Cascade-SAS/OCCT/pull/1705).

Compare with the `base-8.0.1` tag to inspect the changes. The [source archive](https://github.com/eldar158/OCCT_Meridian/tree/archive/source) holds separate work on Boolean operations, fillets, chamfers and other modeling algorithms. Those patches target different revisions and can overlap.

## Standalone library build on Linux

Use a clean Git checkout with CMake, a C++ compiler, Ninja, FreeType, RapidJSON, OpenGL and X11 development headers. RapidJSON enables TKDEGLTF, which FreeCAD links against. This library distribution omits DRAW, test suites, sample data and build outputs.

```sh
prefix="$HOME/.local/occt-meridian/$(git rev-parse HEAD)"
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$prefix" -DUSE_RAPIDJSON=ON
cmake --build build --parallel 4
cmake --install build
```

The installed OpenCASCADE package records the Git revision used at configure time. Reconfigure after changing revisions. Use a separate install directory for each version.

## License and provenance

OCCT is distributed under [LGPL 2.1](LICENSE_LGPL_21.txt) with the [Open CASCADE exception](OCCT_LGPL_EXCEPTION.txt). Original copyright notices remain in the sources. The Meridian changes and packaging used AI assistance.
