# zerowrt_cache

[简体中文](README.md) · 繁體中文 · [English](README_en.md) · [日本語](README_ja.md) · [한국어](README_ko.md)

**ZeroWrt 全量測試與工具鏈快取生產倉。** 本倉庫對六個 target 做 **ALL_KMODS + ALL_NONSHARED + mold + LTO** 全量編譯驗證，並生產四份工具鏈快取映像，供 **OpenWrt-Action** 正式韌體編譯拉取加速。原始碼來自 [zerowrt/zerowrt](https://github.com/zerowrt/zerowrt) 的 `zerowrt-25.12` 分支。

> [!WARNING]
> 全量編譯非常吃記憶體與磁碟。本地 `build` 工作流程運行在 **self-hosted runner** 上，觸發前請確認機器的記憶體、磁碟與散熱足夠；線上工作流程同樣是長任務（逾時上限 350 分鐘）。

> [!IMPORTANT]
> 快取映像使用**純架構名**（如 `ghcr.io/minimaxflora/qualcommax:latest`），不要加任何前綴。OpenWrt-Action 靠這四份映像加速，改名會直接斷鏈。

> [!NOTE]
> 推送不觸發編譯。本倉庫四個工作流程全部是手動 `workflow_dispatch`，需要時在 Actions 頁面手動選擇 target 觸發。

## ✨ 亮點

- **全量口徑**：每個 target 都開啟 `CONFIG_ALL_KMODS` 與 `CONFIG_ALL_NONSHARED`，把全部核心模組與非共享套件都編一遍，盡早暴露單一套件的編譯問題。
- **mold + LTO**：統一開啟 `CONFIG_USE_MOLD` 與 `CONFIG_USE_LTO`，與正式韌體的連結方式保持一致。
- **快取複用**：工具鏈只編一次並推到 GHCR，後續全量測試與正式韌體編譯直接還原快取，跳過最耗時的工具鏈階段。
- **單套件定位**：`debug` 工作流程可對單一套件做詳細編譯並上傳完整日誌，方便定位失敗根因。

## 🎯 用途

本倉庫不產出正式韌體，只承擔兩件事：

1. **全量驗證**：在本地 self-hosted runner 或 GitHub 線上 runner 上，對六個 target 做全量編譯，確認原始碼與全部套件都能編過。
2. **快取生產**：把工具鏈編譯結果打包成 GHCR 映像，供 OpenWrt-Action 拉取，加速正式韌體編譯。

## 🔨 工作流程

四個工作流程全部手動觸發（`workflow_dispatch`）：

| 工作流程 | 運行環境 | 輸入 | 說明 |
| --- | --- | --- | --- |
| `build` | self-hosted（Linux X64） | 六個 target 之一 | 本地全量編譯：還原快取後 `make -j$(nproc)`，失敗自動以 `-j1 V=s` 重跑定位，產物上傳為 artifact |
| `build-online` | GitHub `ubuntu-26.04` | 六個 target 之一 | 線上全量編譯：先清理磁碟、安裝建置環境與 LLVM，再還原快取全量編譯，產物上傳為 artifact |
| `debug` | GitHub `ubuntu-26.04` | target、套件名/路徑、模式、是否先 clean | 單套件詳細編譯：`compile` 或 `host-compile` 模式，`-j1 V=s` 輸出，完整日誌保留 14 天 |
| `toolchain` | GitHub `ubuntu-26.04` | 四個架構之一 | 編 `tools/compile` 與 `toolchain/compile`，把快取打包推送到 GHCR |

## 📦 快取映像

四份映像使用純架構名，六個 target 按架構共用：

| 映像 | 服務的 target |
| --- | --- |
| `ghcr.io/minimaxflora/x86_64:latest` | `x86_64` |
| `ghcr.io/minimaxflora/mediatek_filogic:latest` | `mediatek_filogic` |
| `ghcr.io/minimaxflora/qualcommax:latest` | `qualcommax_ipq60xx`、`qualcommax_ipq807x` |
| `ghcr.io/minimaxflora/qualcommbe:latest` | `qualcommbe_ipq53xx`、`qualcommbe_ipq95xx` |

快取內容是原始碼樹裡的 `build_dir`、`staging_dir` 與 `dl` 三個目錄，用 zstd 壓縮打包後按 5000M 分片為 `op_cache_raw_*`，每個分片作為一層放進 `FROM scratch` 映像。還原時先比對本地與遠端 digest，一致則跳過拉取；拉取失敗時回退到本地已有映像，本地也沒有則乾淨編譯。

## ⚙️ 設定

六個 target 各選一台代表裝置產生 `.config`（`scripts/config.sh`），並統一追加 LuCI、`ALL_KMODS`、`ALL_NONSHARED`、LTO 與 mold：

| target | 代表裝置 | 額外項 |
| --- | --- | --- |
| `x86_64` | generic | — |
| `mediatek_filogic` | Ruijie RG-X60 New | — |
| `qualcommax_ipq60xx` | Linksys MR7500 | NSS WiFi（`ATH11K_NSS_WIFI` + `nss-firmware-ipq60xx`） |
| `qualcommax_ipq807x` | Aliyun AP8220 | NSS WiFi（`ATH11K_NSS_WIFI` + `nss-firmware-ipq807x`） |
| `qualcommbe_ipq53xx` | Xiaomi BE6500 | — |
| `qualcommbe_ipq95xx` | Arista C-460 | — |

`toolchain` 工作流程的四個架構輸入中，`qualcommax` 對應 ipq60xx 設定、`qualcommbe` 對應 ipq53xx 設定。

## 🔧 運作原理

1. `scripts/prepare.sh` 以 blobless 方式複製 `zerowrt/zerowrt` 的 `zerowrt-25.12` 分支，更新並安裝全部 feeds，補全淺複製歷史，再用 `scripts/restore-mtime.py` 按提交時間還原檔案 mtime，避免快取還原後誤判重編。
2. `scripts/cache-restore.sh` 按架構拉取 GHCR 快取映像，把分片拼回 zstd 壓縮包並解壓進原始碼樹。
3. `scripts/config.sh` 按 target 產生 `.config` 並執行 `make defconfig`。
4. 全量編譯以 `make -j$(nproc)` 運行，失敗時自動以單執行緒詳細模式重跑，方便看清報錯。
5. `toolchain` 工作流程在工具鏈編完後用 `scripts/cache-save.sh` 重新打包並推送快取映像；`debug` 工作流程則用 `scripts/debug-resolve.sh` 把套件名解析成確切的 make target，先 clean 再單套件詳細編譯。

## 📄 授權條款

本倉庫以 [MIT 授權條款](LICENSE) 發布。
