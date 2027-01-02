# zerowrt_cache

[简体中文](README.md) · [繁體中文](README_zh_TW.md) · [English](README_en.md) · [日本語](README_ja.md) · 한국어

**ZeroWrt 전체 빌드 검증 및 툴체인 캐시 생산 저장소.** 여섯 개 target을 **ALL_KMODS + ALL_NONSHARED + mold + LTO**로 전체 빌드 검증하고, **OpenWrt-Action** 공식 펌웨어 빌드를 가속하는 네 개의 툴체인 캐시 이미지를 생산합니다. 소스는 [zerowrt/zerowrt](https://github.com/zerowrt/zerowrt)의 `zerowrt-25.12` 브랜치입니다.

> [!WARNING]
> 전체 빌드는 메모리와 디스크를 많이 사용합니다. 로컬 `build` 워크플로는 **self-hosted runner**에서 실행되므로, 트리거 전에 메모리·디스크 공간·냉각이 충분한지 확인하세요. 온라인 워크플로도 장시간 작업입니다(타임아웃 상한 350분).

> [!IMPORTANT]
> 캐시 이미지는 **아키텍처 이름 그대로**(예: `ghcr.io/minimaxflora/qualcommax:latest`) 사용하며 접두사를 붙이지 않습니다. OpenWrt-Action이 이 네 이미지로 가속하므로 이름을 바꾸면 연결이 끊깁니다.

> [!NOTE]
> 푸시해도 빌드가 시작되지 않습니다. 이 저장소의 네 워크플로는 모두 수동 `workflow_dispatch`이며, 필요할 때 Actions 페이지에서 target을 골라 실행합니다.

## ✨ 특징

- **전체 범위**: 모든 target에서 `CONFIG_ALL_KMODS`와 `CONFIG_ALL_NONSHARED`를 켜서 전체 커널 모듈과 비공유 패키지를 빌드해 패키지별 실패를 일찍 드러냅니다.
- **mold + LTO**: `CONFIG_USE_MOLD`와 `CONFIG_USE_LTO`를 항상 켜서 공식 펌웨어의 링크 방식과 맞춥니다.
- **캐시 재사용**: 툴체인은 한 번만 빌드해 GHCR에 푸시하고, 이후 전체 빌드와 공식 펌웨어 빌드는 캐시를 복원해 가장 느린 단계를 건너뜁니다.
- **단일 패키지 디버깅**: `debug` 워크플로로 패키지 하나를 상세 빌드하고 전체 로그를 올려 실패 원인을 특정할 수 있습니다.

## 🎯 용도

이 저장소는 공식 펌웨어를 만들지 않습니다. 역할은 두 가지입니다.

1. **전체 빌드 검증**: 로컬 self-hosted runner 또는 GitHub 호스트 runner에서 여섯 target을 끝까지 빌드해 소스와 모든 패키지가 정상적으로 통과하는지 확인합니다.
2. **캐시 생산**: 툴체인 빌드 결과를 GHCR 이미지로 묶어 OpenWrt-Action이 가져가 공식 펌웨어 빌드를 가속하게 합니다.

## 🔨 워크플로

네 워크플로 모두 수동 트리거(`workflow_dispatch`)입니다.

| 워크플로 | 실행 환경 | 입력 | 설명 |
| --- | --- | --- | --- |
| `build` | self-hosted (Linux X64) | 여섯 target 중 하나 | 로컬 전체 빌드: 캐시를 복원하고 `make -j$(nproc)`, 실패 시 `-j1 V=s`로 재실행, 산출물을 artifact로 업로드 |
| `build-online` | GitHub `ubuntu-26.04` | 여섯 target 중 하나 | 온라인 전체 빌드: 디스크를 비우고 빌드 환경과 LLVM을 설치한 뒤 캐시를 복원해 전체를 빌드하고 산출물을 업로드 |
| `debug` | GitHub `ubuntu-26.04` | target, 패키지 이름/경로, 모드, 사전 clean 여부 | 단일 패키지 상세 빌드: `compile` 또는 `host-compile` 모드, `-j1 V=s` 출력, 전체 로그 14일 보관 |
| `toolchain` | GitHub `ubuntu-26.04` | 네 아키텍처 중 하나 | `tools/compile`과 `toolchain/compile`을 빌드하고 캐시를 묶어 GHCR에 푸시 |

## 📦 캐시 이미지

아키텍처 이름 그대로인 네 이미지를 여섯 target이 아키텍처별로 공유합니다.

| 이미지 | 담당 target |
| --- | --- |
| `ghcr.io/minimaxflora/x86_64:latest` | `x86_64` |
| `ghcr.io/minimaxflora/mediatek_filogic:latest` | `mediatek_filogic` |
| `ghcr.io/minimaxflora/qualcommax:latest` | `qualcommax_ipq60xx`, `qualcommax_ipq807x` |
| `ghcr.io/minimaxflora/qualcommbe:latest` | `qualcommbe_ipq53xx`, `qualcommbe_ipq95xx` |

캐시 내용은 소스 트리의 `build_dir`, `staging_dir`, `dl` 세 디렉터리이며, zstd로 압축해 5000M 단위로 `op_cache_raw_*`로 나누고 각 조각을 `FROM scratch` 이미지의 레이어 하나로 넣습니다. 복원할 때는 먼저 로컬과 원격 digest를 비교해 같으면 pull을 건너뛰고, pull에 실패하면 로컬 이미지를 쓰며, 그것도 없으면 깨끗한 빌드로 진행합니다.

## ⚙️ 설정

여섯 target은 각각 대표 기기 하나를 골라 `.config`를 생성하고(`scripts/config.sh`), LuCI, `ALL_KMODS`, `ALL_NONSHARED`, LTO, mold를 항상 추가합니다.

| target | 대표 기기 | 추가 항목 |
| --- | --- | --- |
| `x86_64` | generic | — |
| `mediatek_filogic` | Ruijie RG-X60 New | — |
| `qualcommax_ipq60xx` | Linksys MR7500 | NSS WiFi (`ATH11K_NSS_WIFI` + `nss-firmware-ipq60xx`) |
| `qualcommax_ipq807x` | Aliyun AP8220 | NSS WiFi (`ATH11K_NSS_WIFI` + `nss-firmware-ipq807x`) |
| `qualcommbe_ipq53xx` | Xiaomi BE6500 | — |
| `qualcommbe_ipq95xx` | Arista C-460 | — |

`toolchain` 워크플로의 네 아키텍처 입력 중 `qualcommax`는 ipq60xx 설정, `qualcommbe`는 ipq53xx 설정에 대응합니다.

## 🔧 동작 방식

1. `scripts/prepare.sh`가 `zerowrt/zerowrt`의 `zerowrt-25.12` 브랜치를 blobless로 클론하고 모든 feeds를 업데이트·설치한 뒤 얕은 기록을 보완하고, `scripts/restore-mtime.py`로 커밋 시각에서 파일 mtime을 복원해 복원된 캐시가 오래된 것으로 오판되어 다시 빌드되는 것을 막습니다.
2. `scripts/cache-restore.sh`가 아키텍처에 맞는 GHCR 캐시 이미지를 가져와 조각을 zstd 아카이브로 다시 합쳐 소스 트리에 풉니다.
3. `scripts/config.sh`가 target용 `.config`를 생성하고 `make defconfig`를 실행합니다.
4. 전체 빌드는 `make -j$(nproc)`로 실행하고, 실패하면 자동으로 단일 스레드 상세 모드로 다시 실행해 오류를 읽기 쉽게 합니다.
5. 툴체인이 끝나면 `toolchain` 워크플로가 `scripts/cache-save.sh`로 캐시 이미지를 다시 묶어 푸시합니다. `debug` 워크플로는 `scripts/debug-resolve.sh`로 패키지 이름을 정확한 make target으로 해석하고 clean한 뒤 단독으로 상세 빌드합니다.

## 📄 라이선스

[MIT 라이선스](LICENSE)로 배포됩니다.
