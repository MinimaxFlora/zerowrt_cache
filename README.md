# zerowrt_cache

简体中文 · [繁體中文](README_zh_TW.md) · [English](README_en.md) · [日本語](README_ja.md) · [한국어](README_ko.md)

**ZeroWrt 全量测试与工具链缓存生产仓。** 本仓库对六个 target 做 **ALL_KMODS + ALL_NONSHARED + mold + LTO** 全量编译验证，并生产四份工具链缓存镜像，供 **OpenWrt-Action** 正式固件编译拉取加速。源码来自 [zerowrt/zerowrt](https://github.com/zerowrt/zerowrt) 的 `zerowrt-25.12` 分支。

> [!WARNING]
> 全量编译非常吃内存与磁盘。本地 `build` 工作流运行在 **self-hosted runner** 上，触发前请确认机器的内存、磁盘与散热足够；在线工作流同样是长任务（超时上限 350 分钟）。

> [!IMPORTANT]
> 缓存镜像使用**纯架构名**（如 `ghcr.io/minimaxflora/qualcommax:latest`），不要加任何前缀。OpenWrt-Action 靠这四份镜像加速，改名会直接断链。

> [!NOTE]
> 推送不触发编译。本仓库四个工作流全部是手动 `workflow_dispatch`，需要时在 Actions 页面手动选择 target 触发。

## ✨ 亮点

- **全量口径**：每个 target 都开启 `CONFIG_ALL_KMODS` 与 `CONFIG_ALL_NONSHARED`，把全部内核模块与非共享包都编一遍，尽早暴露单个包的编译问题。
- **mold + LTO**：统一开启 `CONFIG_USE_MOLD` 与 `CONFIG_USE_LTO`，与正式固件的链接方式保持一致。
- **缓存复用**：工具链只编一次并推到 GHCR，后续全量测试与正式固件编译直接恢复缓存，跳过最耗时的工具链阶段。
- **单包定位**：`debug` 工作流可对单个包做详细编译并上传完整日志，方便定位失败根因。

## 🎯 用途

本仓库不产出正式固件，只承担两件事：

1. **全量验证**：在本地 self-hosted runner 或 GitHub 在线 runner 上，对六个 target 做全量编译，确认源码与全部包都能编过。
2. **缓存生产**：把工具链编译结果打包成 GHCR 镜像，供 OpenWrt-Action 拉取，加速正式固件编译。

## 🔨 工作流

四个工作流全部手动触发（`workflow_dispatch`）：

| 工作流 | 运行环境 | 输入 | 说明 |
| --- | --- | --- | --- |
| `build` | self-hosted（Linux X64） | 六个 target 之一 | 本地全量编译：恢复缓存后 `make -j$(nproc)`，失败自动以 `-j1 V=s` 重跑定位，产物上传为 artifact |
| `build-online` | GitHub `ubuntu-26.04` | 六个 target 之一 | 在线全量编译：先清理磁盘、装构建环境与 LLVM，再恢复缓存全量编译，产物上传为 artifact |
| `debug` | GitHub `ubuntu-26.04` | target、包名/路径、模式、是否先 clean | 单包详细编译：`compile` 或 `host-compile` 模式，`-j1 V=s` 输出，完整日志保留 14 天 |
| `toolchain` | GitHub `ubuntu-26.04` | 四个架构之一 | 编 `tools/compile` 与 `toolchain/compile`，把缓存打包推送到 GHCR |

## 📦 缓存镜像

四份镜像使用纯架构名，六个 target 按架构共用：

| 镜像 | 服务的 target |
| --- | --- |
| `ghcr.io/minimaxflora/x86_64:latest` | `x86_64` |
| `ghcr.io/minimaxflora/mediatek_filogic:latest` | `mediatek_filogic` |
| `ghcr.io/minimaxflora/qualcommax:latest` | `qualcommax_ipq60xx`、`qualcommax_ipq807x` |
| `ghcr.io/minimaxflora/qualcommbe:latest` | `qualcommbe_ipq53xx`、`qualcommbe_ipq95xx` |

缓存内容是源码树里的 `build_dir`、`staging_dir` 与 `dl` 三个目录，用 zstd 压缩打包后按 5000M 分片为 `op_cache_raw_*`，每个分片作为一层放进 `FROM scratch` 镜像。恢复时先比对本地与远程 digest，一致则跳过拉取；拉取失败时回退到本地已有镜像，本地也没有则干净编译。

## ⚙️ 配置

六个 target 各选一台代表设备生成 `.config`（`scripts/config.sh`），并统一追加 LuCI、`ALL_KMODS`、`ALL_NONSHARED`、LTO 与 mold：

| target | 代表设备 | 额外项 |
| --- | --- | --- |
| `x86_64` | generic | — |
| `mediatek_filogic` | Ruijie RG-X60 New | — |
| `qualcommax_ipq60xx` | Linksys MR7500 | NSS WiFi（`ATH11K_NSS_WIFI` + `nss-firmware-ipq60xx`） |
| `qualcommax_ipq807x` | Aliyun AP8220 | NSS WiFi（`ATH11K_NSS_WIFI` + `nss-firmware-ipq807x`） |
| `qualcommbe_ipq53xx` | Xiaomi BE6500 | — |
| `qualcommbe_ipq95xx` | Arista C-460 | — |

`toolchain` 工作流的四个架构输入中，`qualcommax` 对应 ipq60xx 配置、`qualcommbe` 对应 ipq53xx 配置。

## 🔧 工作原理

1. `scripts/prepare.sh` 以 blobless 方式克隆 `zerowrt/zerowrt` 的 `zerowrt-25.12` 分支，更新并安装全部 feeds，补全浅克隆历史，再用 `scripts/restore-mtime.py` 按提交时间恢复文件 mtime，避免缓存恢复后误判重编。
2. `scripts/cache-restore.sh` 按架构拉取 GHCR 缓存镜像，把分片拼回 zstd 压缩包并解压进源码树。
3. `scripts/config.sh` 按 target 生成 `.config` 并执行 `make defconfig`。
4. 全量编译以 `make -j$(nproc)` 运行，失败时自动以单线程详细模式重跑，方便看清报错。
5. `toolchain` 工作流在工具链编完后用 `scripts/cache-save.sh` 重新打包并推送缓存镜像；`debug` 工作流则用 `scripts/debug-resolve.sh` 把包名解析成确切的 make target，先 clean 再单包详细编译。

## 📄 许可证

本仓库以 [MIT 许可证](LICENSE) 发布。
