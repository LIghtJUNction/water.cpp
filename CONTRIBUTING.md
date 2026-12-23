# Contributing to water.cpp

The standalone C++17 renderer models a spectral height field and streams RGB PPM frames. Preserve deterministic frame indexing and distinguish wave/lighting changes from claim of physical fluid simulation.

## Build and check

On Linux install a C++17 compiler with OpenMP and FFTW3 single-precision development libraries; FFmpeg is optional for encoded previews.

```sh
g++ -O3 -std=c++17 -fopenmp water.cpp -lfftw3f -o water
./water --check
```

For a short visual smoke check see the README's image2pipe example, using a separate output path and few frames. PPM is the interface; do not add logs to the binary frame stream. Keep generated executable, PPM files and videos outside commits.

## Review evidence

Include scene name, dimensions, frame rate, start/count, shutter samples, compiler and FFTW/OpenMP versions. Compare identical frame parameters; report whether numerical checks, decoded frames and visual review actually ran. Preserve finite output and avoid changing established arguments without discussing compatibility. Respect the standalone MIT license and third-party dependency notices.


## Contribution workflow

Search existing issues and PRs, then submit a focused branch from the default branch. Use the account's shared issue and pull-request templates. Describe the intended change, a practical reproduction, actual checks and what remains unverified. Security-sensitive details should go through a private vulnerability-reporting channel if enabled or directly to a maintainer privately. Keep credentials, personal content and unrelated changes out of the patch.

Contributions must be yours to submit, compatible with the existing [MIT license](LICENSE), and preserve applicable notices. Human and AI-assisted changes use the same evidence and review standard.
