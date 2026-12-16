# msm-kernel: compatibility shim for kernel_platform

On the sm8750 6.12 kernel_platform the QTI tree lives in `//soc-repo`, but the
techpack and oplus DDK modules (`vendor/oplus/sm8750-modules`) still name the
kernel package `//msm-kernel` (the 6.6 kernel_platform layout). This package
forwards everything they use, instead of building the kernel twice.

Mount it at `kernel_platform/msm-kernel`:

```xml
<project path="kernel_platform/msm-kernel"
         name="clo-pagani/android_kernel_msm_kernel_shim"
         remote="github" revision="main" />
```

Contents:

- `BUILD.bazel` — `all_headers` (soc-repo headers + oplus_kernel_headers),
  `all_headers_arm`, and one alias per `<target>_<variant>` pointing at
  `//soc-repo:<target>_<variant>_base_kernel`.
- `soc_modules.bzl` — `soc_modules([...])` / `soc_config()`, mapping bare module
  names onto the soc-repo module registry (`//soc-repo:sun_perf/<path>`).
- `target_variants.bzl` — re-export of the soc-repo target/variant helpers.

Taken from the sm8750 `16.2` branch layout (`kleaf-scripts/msm-kernel-shim`).
