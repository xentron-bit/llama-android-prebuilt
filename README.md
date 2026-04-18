# llama-android-prebuilt

Reusable prebuilt [llama.cpp](https://github.com/ggml-org/llama.cpp) shared libraries for Android **arm64-v8a**, packaged with a dual GPU backend so vision-language models run on any modern ARM chip — Qualcomm Adreno, ARM Mali, Samsung Xclipse — without swapping binaries per vendor.

Compiled on a build machine, ready to drop into any Android / NDK project. Designed for mobile VLM inference (mtmd) where a single APK has to work across the full ARM phone fleet.

## Backend matrix

| Vendor | GPU | Selected backend | Rationale |
|---|---|---|---|
| Qualcomm | Adreno 6xx → 8xx | **OpenCL** | Adreno's Vulkan driver aborts with `vk::DeviceLostError` when batch > 32 ([llama.cpp #8743](https://github.com/ggml-org/llama.cpp/issues/8743), [#12139](https://github.com/ggml-org/llama.cpp/issues/12139)). OpenCL path is Qualcomm-maintained and ships Adreno-optimised kernels. |
| Samsung | Xclipse (RDNA) | **Vulkan** | Native on Exynos 2400/2500 — Vulkan runs well. |
| ARM | Mali-G | **Vulkan** | Works on recent Mali with a current driver. |
| ARM | Immortalis | **Vulkan** | Works. |
| Fallback | any CPU | **libggml-cpu.so** | Pure ARMv8.2-a, no KleidiAI. Guaranteed to run. |

llama.cpp's backend registry picks the backend at runtime based on what the device reports, so a single `.so` set covers every shipped ARM phone.

## What's in the box

```
jniLibs/arm64-v8a/
├── libllama.so             # core inference
├── libllama-common.so      # sampler / chat templates / utils
├── libmtmd.so              # vision + audio multimodal (CLIP, SigLIP, Qwen-VL, SmolVLM, Gemma-VL, ...)
├── libggml.so              # dispatch shim
├── libggml-base.so         # tensor runtime
├── libggml-cpu.so          # CPU backend (NEON + dot-prod + fp16)
├── libggml-opencl.so       # Adreno-optimised OpenCL backend
└── libggml-vulkan.so       # Mali / Xclipse Vulkan backend (≈68 MB, bulk of package size)

include/
├── llama.h, ggml*.h        # public C API
├── common/                 # sampler, chat template, download helpers
└── mtmd/                   # vision/audio helper headers
```

## Build recipe

Built from llama.cpp commit [`23b8cc4`](https://github.com/ggml-org/llama.cpp/commit/23b8cc49911d502d8e9710e98ad5dee5b637cf79) with **Android NDK r27c** (27.2.12479018), target API 29.

```bash
cmake -B build-android \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-29 \
  -DGGML_VULKAN=ON \
  -DGGML_OPENCL=ON \
  -DGGML_OPENCL_EMBED_KERNELS=ON \
  -DGGML_OPENCL_USE_ADRENO_KERNELS=ON \
  -DGGML_KLEIDIAI=OFF \
  -DGGML_OPENMP=OFF \
  -DLLAMA_BUILD_TOOLS=ON \
  -DLLAMA_BUILD_EXAMPLES=OFF \
  -DLLAMA_BUILD_TESTS=OFF \
  -DLLAMA_BUILD_SERVER=OFF \
  -DLLAMA_CURL=OFF \
  -DBUILD_SHARED_LIBS=ON \
  -DCMAKE_BUILD_TYPE=Release \
  -DOpenCL_INCLUDE_DIR=/path/to/OpenCL-Headers/install/include \
  -DOpenCL_LIBRARY=/path/to/OpenCL-ICD-Loader/install/lib/libOpenCL.so \
  -DVulkan_GLSLC_EXECUTABLE=/opt/homebrew/bin/glslc \
  -DVulkan_INCLUDE_DIR=/opt/homebrew/include

cmake --build build-android -j$(sysctl -n hw.ncpu)
cmake --build build-android --target mtmd
```

### OpenCL prerequisites (one-off cross-compile)

```bash
git clone https://github.com/KhronosGroup/OpenCL-Headers
git clone https://github.com/KhronosGroup/OpenCL-ICD-Loader
# Build each with the same toolchain/ABI/platform, install to a shared prefix.
```

### Vulkan prerequisites (host tools)

```bash
brew install shaderc vulkan-headers vulkan-loader
```

## Dropping into an Android project

1. Copy `jniLibs/arm64-v8a/*.so` into `app/src/main/jniLibs/arm64-v8a/`.
2. Copy `include/` wherever your JNI bridge compiles against it.
3. Load the library set in your Kotlin / Java in this order — Android links by need-as-seen, so the base backends have to be on disk first:

   ```kotlin
   System.loadLibrary("ggml-base")
   System.loadLibrary("ggml-cpu")
   System.loadLibrary("ggml-opencl")   // harmless on non-Adreno, skipped at runtime
   System.loadLibrary("ggml-vulkan")   // harmless on non-Vulkan, skipped at runtime
   System.loadLibrary("ggml")
   System.loadLibrary("llama")
   System.loadLibrary("llama-common")
   System.loadLibrary("mtmd")
   System.loadLibrary("your_jni_bridge")
   ```

4. In your `CMakeLists.txt`, import each `.so` as a prebuilt `SHARED` target and link them to your JNI shim. An example is in `examples/jni-CMakeLists.txt`.

5. `minSdk` 29+ is recommended (Vulkan 1.1 symbols and `AHardwareBuffer_describe`).

## What you still own

This package ships the **engine**. You bring:

- Your own JNI shim (a typical VLM describe function is ~150 lines of C++).
- Model files (`.gguf` + `mmproj`) — download at first launch rather than bundling, since they're multi-GB.
- Your pipeline (camera capture, prompt building, TTS, etc.).

A full reference integration is in [XEN Vision Android](https://github.com/xentron/xenvision-android) — the real-time scene-description app this build was first cut for.

## Size budget

| Lib | Size | Notes |
|---|---|---|
| `libggml-vulkan.so` | 68 MB | Ships glsl shader bytecode for every op × every quant type. Dominant cost. |
| `libllama-common.so` | 70 MB | Jinja templates + utilities; shrinks fast if you prune features you don't need. |
| `libllama.so` | 32 MB | Core inference. |
| `libmtmd.so` | 11 MB | Vision tower support for ~20 model families. |
| `libggml-base.so` | 6 MB | Tensor runtime. |
| `libggml-cpu.so` | 4.5 MB | CPU kernels. |
| `libggml-opencl.so` | 3.5 MB | Adreno path. |
| `libggml.so` | 600 KB | Registry shim. |

APK ends up in the ~95–100 MB range after the standard NDK strip. For Play Store you'll want `abiFilters = ["arm64-v8a"]` plus per-ABI APK splits if you ever add armv7 / x86_64.

## Compatibility tested on

- Samsung Galaxy S25 Ultra (Snapdragon 8 Elite / Adreno 830, 12 GB) — OpenCL path
- Samsung Galaxy Tab A9+ (Snapdragon 695 / Adreno 619, 4 GB) — OpenCL path
- (Mali / Xclipse coverage pending a physical device — build is enabled but unverified)

## Licence

llama.cpp is MIT. Binaries here inherit that licence. The upstream source tree commit this build was cut from is listed above; this repo rebuilds deterministically from it.

## Updating

When you bump llama.cpp:

1. `git -C /path/to/llama.cpp pull`
2. Rerun the CMake invocation above against a clean `build-android`.
3. Copy the fresh `.so` files and headers over.
4. Update the commit hash and the size table in this README.
