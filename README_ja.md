# zerowrt_cache

[简体中文](README.md) · [繁體中文](README_zh_TW.md) · [English](README_en.md) · 日本語 · [한국어](README_ko.md)

**ZeroWrt のフルビルド検証とツールチェーンキャッシュ生成リポジトリ。** 6 つの target を **ALL_KMODS + ALL_NONSHARED + mold + LTO** でフルビルド検証し、**OpenWrt-Action** の公式ファームウェアビルドを高速化する 4 つのツールチェーンキャッシュイメージを生成します。ソースは [zerowrt/zerowrt](https://github.com/zerowrt/zerowrt) の `zerowrt-25.12` ブランチです。

> [!WARNING]
> フルビルドはメモリとディスクを大量に消費します。ローカルの `build` ワークフローは **self-hosted runner** で実行されるため、トリガー前にメモリ・ディスク容量・冷却が十分か確認してください。オンラインワークフローも長時間ジョブです（タイムアウト上限 350 分）。

> [!IMPORTANT]
> キャッシュイメージは**アーキテクチャ名そのまま**（例：`ghcr.io/minimaxflora/qualcommax:latest`）で、接頭辞は付けません。OpenWrt-Action はこの 4 つのイメージに依存して高速化しているため、名前を変えると連携が切れます。

> [!NOTE]
> push ではビルドは始まりません。本リポジトリの 4 つのワークフローはすべて手動の `workflow_dispatch` で、必要なときに Actions ページで target を選んで実行します。

## ✨ 特長

- **フルカバレッジ**：すべての target で `CONFIG_ALL_KMODS` と `CONFIG_ALL_NONSHARED` を有効化し、全カーネルモジュールと非共有パッケージをビルドして、パッケージ単位の失敗を早期に検出します。
- **mold + LTO**：`CONFIG_USE_MOLD` と `CONFIG_USE_LTO` を常に有効化し、公式ファームウェアのリンク方式に合わせます。
- **キャッシュ再利用**：ツールチェーンは一度だけビルドして GHCR へ push し、以降のフルビルドと公式ファームウェアビルドではキャッシュを復元して最も遅い段階を省きます。
- **単一パッケージの切り分け**：`debug` ワークフローで 1 パッケージを詳細ビルドし、完全なログをアップロードして失敗原因を特定できます。

## 🎯 用途

本リポジトリは公式ファームウェアを生成しません。役割は 2 つです。

1. **フルビルド検証**：ローカルの self-hosted runner または GitHub ホスト runner で 6 つの target を最後までビルドし、ソースと全パッケージが問題なく通ることを確認します。
2. **キャッシュ生成**：ツールチェーンのビルド結果を GHCR イメージにまとめ、OpenWrt-Action が取得して公式ファームウェアビルドを高速化できるようにします。

## 🔨 ワークフロー

4 つのワークフローはすべて手動トリガー（`workflow_dispatch`）です。

| ワークフロー | 実行環境 | 入力 | 説明 |
| --- | --- | --- | --- |
| `build` | self-hosted（Linux X64） | 6 つの target のいずれか | ローカルフルビルド：キャッシュを復元して `make -j$(nproc)`、失敗時は `-j1 V=s` で再実行、成果物を artifact としてアップロード |
| `build-online` | GitHub `ubuntu-26.04` | 6 つの target のいずれか | オンラインフルビルド：ディスクを空け、ビルド環境と LLVM を入れ、キャッシュを復元して全体をビルド、成果物をアップロード |
| `debug` | GitHub `ubuntu-26.04` | target、パッケージ名/パス、モード、事前 clean の有無 | 単一パッケージの詳細ビルド：`compile` または `host-compile` モード、`-j1 V=s` 出力、完全なログを 14 日間保持 |
| `toolchain` | GitHub `ubuntu-26.04` | 4 つのアーキテクチャのいずれか | `tools/compile` と `toolchain/compile` をビルドし、キャッシュをまとめて GHCR へ push |

## 📦 キャッシュイメージ

アーキテクチャ名そのままの 4 イメージを、6 つの target がアーキテクチャごとに共有します。

| イメージ | 対象 target |
| --- | --- |
| `ghcr.io/minimaxflora/x86_64:latest` | `x86_64` |
| `ghcr.io/minimaxflora/mediatek_filogic:latest` | `mediatek_filogic` |
| `ghcr.io/minimaxflora/qualcommax:latest` | `qualcommax_ipq60xx`、`qualcommax_ipq807x` |
| `ghcr.io/minimaxflora/qualcommbe:latest` | `qualcommbe_ipq53xx`、`qualcommbe_ipq95xx` |

キャッシュの中身はソースツリーの `build_dir`、`staging_dir`、`dl` の 3 ディレクトリで、zstd で圧縮して 5000M ごとに `op_cache_raw_*` へ分割し、各断片を `FROM scratch` イメージの 1 レイヤーにします。復元時はまずローカルとリモートの digest を比較し、一致すれば pull を省略します。pull に失敗した場合はローカルのイメージを使い、それもなければクリーンビルドになります。

## ⚙️ 設定

6 つの target はそれぞれ代表デバイスを 1 台選んで `.config` を生成し（`scripts/config.sh`）、LuCI、`ALL_KMODS`、`ALL_NONSHARED`、LTO、mold を常に追加します。

| target | 代表デバイス | 追加項目 |
| --- | --- | --- |
| `x86_64` | generic | — |
| `mediatek_filogic` | Ruijie RG-X60 New | — |
| `qualcommax_ipq60xx` | Linksys MR7500 | NSS WiFi（`ATH11K_NSS_WIFI` + `nss-firmware-ipq60xx`） |
| `qualcommax_ipq807x` | Aliyun AP8220 | NSS WiFi（`ATH11K_NSS_WIFI` + `nss-firmware-ipq807x`） |
| `qualcommbe_ipq53xx` | Xiaomi BE6500 | — |
| `qualcommbe_ipq95xx` | Arista C-460 | — |

`toolchain` ワークフローの 4 つのアーキテクチャ入力のうち、`qualcommax` は ipq60xx 設定、`qualcommbe` は ipq53xx 設定に対応します。

## 🔧 仕組み

1. `scripts/prepare.sh` が `zerowrt/zerowrt` の `zerowrt-25.12` ブランチを blobless でクローンし、全 feeds を更新・インストールして浅い履歴を補完し、`scripts/restore-mtime.py` でコミット時刻からファイルの mtime を復元します。これにより復元したキャッシュが古いと誤判定されて再ビルドされるのを防ぎます。
2. `scripts/cache-restore.sh` がアーキテクチャに対応する GHCR キャッシュイメージを取得し、断片を zstd アーカイブに戻してソースツリーへ展開します。
3. `scripts/config.sh` が target 用の `.config` を生成し、`make defconfig` を実行します。
4. フルビルドは `make -j$(nproc)` で実行し、失敗した場合は自動的にシングルスレッドの詳細モードで再実行してエラーを読みやすくします。
5. ツールチェーン完了後、`toolchain` ワークフローは `scripts/cache-save.sh` でキャッシュイメージを再パックして push します。`debug` ワークフローは `scripts/debug-resolve.sh` でパッケージ名を正確な make target に解決し、clean してから単体で詳細ビルドします。

## 📄 ライセンス

[MIT ライセンス](LICENSE) で公開されています。
