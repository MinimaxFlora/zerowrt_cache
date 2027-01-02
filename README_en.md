# zerowrt_cache

[简体中文](README.md) · [繁體中文](README_zh_TW.md) · English · [日本語](README_ja.md) · [한국어](README_ko.md)

**Full-build verification and toolchain cache production for ZeroWrt.** This repository builds six targets with **ALL_KMODS + ALL_NONSHARED + mold + LTO** and produces four toolchain cache images that **OpenWrt-Action** pulls to speed up official firmware builds. Sources come from the `zerowrt-25.12` branch of [zerowrt/zerowrt](https://github.com/zerowrt/zerowrt).

> [!WARNING]
> Full builds are heavy on memory and disk. The local `build` workflow runs on a **self-hosted runner**, so make sure the machine has enough memory, disk space and cooling before triggering it; the online workflows are long-running too (350-minute timeout).

> [!IMPORTANT]
> Cache images use **plain architecture names** (e.g. `ghcr.io/minimaxflora/qualcommax:latest`) with no prefix. OpenWrt-Action depends on these four images for acceleration, so renaming them breaks the chain.

> [!NOTE]
> Pushing does not trigger a build. All four workflows here are manual `workflow_dispatch` runs; pick a target on the Actions page when you need one.

## ✨ Highlights

- **Full coverage**: every target enables `CONFIG_ALL_KMODS` and `CONFIG_ALL_NONSHARED`, compiling all kernel modules and non-shared packages to surface per-package build failures early.
- **mold + LTO**: `CONFIG_USE_MOLD` and `CONFIG_USE_LTO` are always on, matching how the official firmware is linked.
- **Cache reuse**: the toolchain is built once and pushed to GHCR; later full builds and official firmware builds restore the cache and skip the slowest stage.
- **Single-package debugging**: the `debug` workflow compiles one package verbosely and uploads the full log to pin down failures.

## 🎯 Purpose

This repository does not produce official firmware. It does two things:

1. **Full-build verification**: compile all six targets end to end, on a local self-hosted runner or GitHub-hosted runners, to confirm the sources and every package build cleanly.
2. **Cache production**: package toolchain build results as GHCR images for OpenWrt-Action to pull, speeding up official firmware builds.

## 🔨 Workflows

All four workflows are triggered manually (`workflow_dispatch`):

| Workflow | Runner | Input | Description |
| --- | --- | --- | --- |
| `build` | self-hosted (Linux X64) | one of six targets | Local full build: restores the cache, runs `make -j$(nproc)`, retries with `-j1 V=s` on failure, uploads artifacts |
| `build-online` | GitHub `ubuntu-26.04` | one of six targets | Online full build: frees disk space, installs the build environment and LLVM, restores the cache, builds everything, uploads artifacts |
| `debug` | GitHub `ubuntu-26.04` | target, package name/path, mode, clean first | Single-package verbose build: `compile` or `host-compile` mode, `-j1 V=s` output, full log kept for 14 days |
| `toolchain` | GitHub `ubuntu-26.04` | one of four architectures | Builds `tools/compile` and `toolchain/compile`, then packages and pushes the cache to GHCR |

## 📦 Cache Images

Four images with plain architecture names, shared by the six targets per architecture:

| Image | Targets served |
| --- | --- |
| `ghcr.io/minimaxflora/x86_64:latest` | `x86_64` |
| `ghcr.io/minimaxflora/mediatek_filogic:latest` | `mediatek_filogic` |
| `ghcr.io/minimaxflora/qualcommax:latest` | `qualcommax_ipq60xx`, `qualcommax_ipq807x` |
| `ghcr.io/minimaxflora/qualcommbe:latest` | `qualcommbe_ipq53xx`, `qualcommbe_ipq95xx` |

A cache holds the `build_dir`, `staging_dir` and `dl` directories of the source tree, packed with zstd and split into 5000M `op_cache_raw_*` chunks, each chunk becoming one layer of a `FROM scratch` image. On restore, the local and remote digests are compared first and the pull is skipped when they match; if the pull fails, the local image is used, and if there is none, the build starts clean.

## ⚙️ Configuration

Each of the six targets picks one representative device to generate `.config` (`scripts/config.sh`), with LuCI, `ALL_KMODS`, `ALL_NONSHARED`, LTO and mold always appended:

| Target | Representative device | Extras |
| --- | --- | --- |
| `x86_64` | generic | — |
| `mediatek_filogic` | Ruijie RG-X60 New | — |
| `qualcommax_ipq60xx` | Linksys MR7500 | NSS WiFi (`ATH11K_NSS_WIFI` + `nss-firmware-ipq60xx`) |
| `qualcommax_ipq807x` | Aliyun AP8220 | NSS WiFi (`ATH11K_NSS_WIFI` + `nss-firmware-ipq807x`) |
| `qualcommbe_ipq53xx` | Xiaomi BE6500 | — |
| `qualcommbe_ipq95xx` | Arista C-460 | — |

Among the four architecture inputs of the `toolchain` workflow, `qualcommax` maps to the ipq60xx configuration and `qualcommbe` to the ipq53xx configuration.

## 🔧 How It Works

1. `scripts/prepare.sh` clones the `zerowrt-25.12` branch of `zerowrt/zerowrt` bloblessly, updates and installs all feeds, unshallows the history, then restores file mtimes from commit times with `scripts/restore-mtime.py` so a restored cache is not mistaken for stale.
2. `scripts/cache-restore.sh` pulls the GHCR cache image for the architecture, reassembles the chunks into the zstd archive and extracts it into the source tree.
3. `scripts/config.sh` generates `.config` for the target and runs `make defconfig`.
4. Full builds run `make -j$(nproc)` and automatically retry single-threaded and verbose on failure so the error is easy to read.
5. After the toolchain finishes, the `toolchain` workflow repacks and pushes the cache image with `scripts/cache-save.sh`; the `debug` workflow resolves a package name to an exact make target with `scripts/debug-resolve.sh`, cleans it, then compiles it verbosely on its own.

## 📄 License

Released under the [MIT License](LICENSE).
