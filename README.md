# PERF_DualPerfectComputation

Computes the well-rounded dual complex, its cellular boundaries
and cycle liftings for use with the HAP package for GAP.
https://github.com/fred1728/polyhedral_common at the revisions in REVISIONS.
The source selection targets Linux with GCC. Requires a C++20 compiler,
CMake 3.18+, Make, Git, Eigen3, GMP with C++ support and Boost Serialization
development files. Use the exact nauty fork below for Traces support.

Run from the extracted directory. Keep the nauty checkout outside the source
tree if repackaging.

```sh
git clone https://github.com/MathieuDutSik/nauty.git nauty
git -C nauty checkout --detach cb9dc822f9d1aa3a02b1dcb7a18dd9609d838b1e
(cd nauty && ./configure && make -j2 libnauty.la)
cmake -S . -B build -DNAUTY_INCLUDE="$PWD/nauty" -DNAUTY_LIB="$PWD/nauty/.libs/libnauty.a"
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build --prefix "$HOME/.local"
export PATH="$HOME/.local/bin:$PATH"
```

Start GAP from this shell. For future sessions include ~/.local/bin in PATH.

## Changes from the pinned sources

On 2026-12-18 this package enabled the fourth PerfectComplexOptions field
(compute_complex) in PERF_DualPerfectComputation.cpp so the boundary
calculation can run. It uses a standalone CMake build for this target.
