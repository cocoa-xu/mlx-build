# mlx-build
**Unofficial** precompiled binaries of the Apple MLX library, [ml-explore/mlx](https://github.com/ml-explore/mlx). 

> [!CAUTION]
> This repo hosts **unofficial** precompiled binaries of [ml-explore/mlx](https://github.com/ml-explore/mlx).
> 
> This repo is **not endorsed by or has any association** with the original source code. The precompiled binaries are produced on the GitHub platform and is mainly used by the Elixir library [emlx](https://github.com/samrat/emlx).
> 
> **Please evaluate and use at your own risk.**

## Artifacts

Precompiled binaries are published on every release; the variants and file names differ by platform.

### macOS

Each release from `v0.31.0` onward ships **8 macOS variants** — the cross product of three axes:

| axis | values | effect |
|------|--------|--------|
| build type | release / `debug` | `debug` = `Debug` CMake build + `-D MLX_METAL_DEBUG=ON` |
| Metal kernels | AOT / `jit` | `jit` = `-D MLX_METAL_JIT=ON` (kernels compiled at runtime) |
| deployment target | `14.0` / `26.2` | minimum macOS the binary runs on (see below) |

All are `arm64-apple-darwin`, built on `macos-26` (Xcode 26).

```
mlx-arm64-apple-darwin-<deployment-target>[-debug][-jit].tar.gz
```

e.g. `mlx-arm64-apple-darwin-14.0.tar.gz`, `mlx-arm64-apple-darwin-26.2-debug-jit.tar.gz`.

> **Naming changed at `v0.31.0`.** The deployment-target segment is new. Releases from `v0.31.0` onward use the 8-variant scheme above; earlier releases (`v0.30.x` and below) use the old `mlx-arm64-apple-darwin[-debug][-jit].tar.gz` names (4 variants, no deployment target).

The filename includes the **deployment target**, which sets the minimum macOS version. MLX also uses it to select the Metal language version. For MLX `v0.32.5`, our macOS variants have the following NAX support:

| deployment target | `MLX_METAL_VERSION` | runs on | NAX support |
|-------------------|---------------------|---------|----------------------------|
| `14.0` | `310` (Metal 3.1) | macOS 14+ | Disabled in both AOT and `jit` builds |
| `26.2` | `400` (Metal 4.0) | macOS 26.2+ | Enabled in both AOT and `jit` builds; requires a compatible GPU |

NAX kernels are MLX's GEMM/attention paths built on Apple's `MetalPerformancePrimitives` (Metal 4 tensor ops). Both [AOT kernel compilation](https://github.com/ml-explore/mlx/blob/v0.32.5/mlx/backend/metal/kernels/CMakeLists.txt#L167) and [JIT source generation](https://github.com/ml-explore/mlx/blob/v0.32.5/mlx/backend/metal/CMakeLists.txt#L89) require `MLX_METAL_VERSION >= 400 AND MACOS_SDK_VERSION >= 26.2 AND CMAKE_OSX_DEPLOYMENT_TARGET >= 26.2`. Builds that do not meet these conditions define `MLX_METAL_NO_NAX`, so **`14.0-jit` cannot use NAX even on a newer OS and GPU**.

Use the `14.0` builds for broad compatibility. For NAX, choose a `26.2` build, with or without `jit`: AOT builds precompile the NAX kernels, while `jit` builds compile them at runtime. MLX also checks the [runtime OS and GPU architecture](https://github.com/ml-explore/mlx/blob/v0.32.5/mlx/backend/metal/device.cpp#L1052) before selecting NAX kernels; a `26.2` build requires macOS 26.2+ and uses NAX only on compatible GPUs.

### Linux

Two C libraries are built, each in release and `debug`:

```
mlx-<arch>-linux-<gnu|musl>[-debug].tar.gz
```

| libc | arches |
|------|--------|
| **glibc** (`-linux-gnu`) | `x86_64`, `aarch64`, `riscv64`, `armv7l` (`armv7l-linux-gnueabihf`), `ppc64le`, `s390x` |
| **musl** (`-linux-musl`) | `x86_64`, `aarch64`, `riscv64`, `armv7l` (`armv7l-linux-musleabihf`) |

e.g. `mlx-x86_64-linux-gnu.tar.gz`, `mlx-aarch64-linux-musl-debug.tar.gz`, `mlx-s390x-linux-gnu.tar.gz`.

All are CPU builds with the full feature set — BLAS/LAPACK via OpenBLAS, GGUF + safetensors, distributed (ring + MPI). glibc `x86_64`/`aarch64` target a ~2.14 floor (Ubuntu 20.04 + gcc-13); the rest build on Ubuntu 24.04 / Alpine. Each binary dynamically links OpenBLAS + libgfortran + libstdc++, so the target must provide them (`apt install libopenblas0 libgfortran5` or `apk add openblas libgfortran libstdc++`).

### Linux (CUDA)

For NVIDIA GPUs there is a separate CUDA variant (glibc, `x86_64` + `aarch64`):

```
mlx-<arch>-linux-gnu-cuda13-cudnn9[-debug].tar.gz
```

Built against **CUDA 13.0 + cuDNN 9** (`MLX_BUILD_CUDA=ON` — adds cuBLAS/cuFFT/cuDNN/NCCL) for compute capabilities 8.0 / 9.0 / 10.0 / 12.0 (+ PTX for forward compatibility). It needs an NVIDIA GPU with the CUDA 13 runtime + cuDNN 9 + driver at runtime, so it is a separate, non-portable variant — not a drop-in replacement for the CPU builds.

## Usage

Install a release in a workflow with the bundled action — it auto-detects the target triplet:

```yaml
- uses: cocoa-xu/mlx-build@main
  with:
    mlx-version: "~> 0.32"        # exact ("0.32.0") or requirement (">= 0.31.0")
    # debug: true                # debug variant
    # deployment-target: "26.2"  # macOS: NAX-enabled build (default 14.0)
    # jit: true                  # macOS: JIT Metal variant
    # cuda: "13"                 # Linux: NVIDIA CUDA 13 + cuDNN 9 variant
```

It exports `MLX_DIR` / `CMAKE_PREFIX_PATH` (for `find_package(MLX)`) and `LD_LIBRARY_PATH` / `DYLD_LIBRARY_PATH`, and sets `install-dir`, `lib-dir`, `include-dir`, and the resolved `mlx-version` / `triplet` as step outputs.
