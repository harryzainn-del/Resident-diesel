<div align="center">

<img src="logo.png" width="160" alt="Resident-diesel Logo">

# 🧟 Resident-diesel (Asterwake Android Fork)

**Custom Android Port & Vulkan Graphics Enhancements for RE Engine (Switch 2)**

[![Build Custom Asterwake APK](https://github.com)](https://github.com)
![Platform](https://shields.io)
![Graphics](https://shields.io)

</div>

---

## ✨ Key Technical Enhancements

This fork extends the experimental **Asterwake (`nxnative`)** emulator with targeted kernel-memory, shader-compiler, and archive-parsing fixes for **Resident Evil Requiem (RE Engine)**:

* 🧠 **Android `memfd` Virtual Pool Aliasing (`hle_nvn.c`):** Implemented Linux kernel `memfd_create` backing and `MAP_SHARED | MAP_FIXED` remapping for sparse virtual memory pools and physical pool aliasing on Android.
* ⚡ **Vulkan GPU Placement for Aliased Buffers (`hle_nvn.c`):** Enabled immediate `mtl_pool_need` placement for `GPU_NO_ACCESS` physical pools, UBOs, and aliased virtual address ranges so Vulkan can bind storage and meshlet buffers.
* 🔺 **RE Engine Mesh Shaders & `PerPrimitiveEXT` (`shader_split.py`, `vk_android_build.py`):** Extended NVN2 mesh header parsing to support RE Engine per-primitive flags and preserved `PerPrimitiveEXT` decorations for shared pixel shaders.
* 📦 **RE Engine PAK `0x60` Archive Support:** Updated the PAK reader to parse newer archive feature flags (`0x60`).
* 🤖 **Automated CI/CD APK Builds:** Configured GitHub Actions workflows to automatically compile native C/C# libraries and package ready-to-install Android APKs.

---

## 🛠️ Recommended Device Settings (Adreno / Turnip)

1. **Driver:** Custom **Mesa Turnip** Vulkan driver (`libvulkan_freedreno.so`).
2. **Background Pipelines:** Set to **OFF** (prevents driver thread aborts during prewarming).
3. **Shaders While Playing:** Set to **ON** for real-time compilation of remaining draw shaders.

---

## 📜 Credits & License

* Based on the upstream **[Asterwake (`nxnative`)](https://github.com)** project.
* Licensed under the original project licenses (`LICENSE` & `LICENSE-MIT`).
