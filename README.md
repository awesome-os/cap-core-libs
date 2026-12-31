# `awesome-os/cap-core-libs`

Automated, independently versioned builds of the core C/C++ leaf libraries shared by **Chromium (`use_system_*`)**, **`node-b8g`**, **Skia/Dawn**, and **UGDF**.

## Tier 1 + Tier 2 (Active → Release `core-libs-latest`)
| Tier | Library | Version | `pkg-config` modules | Chromium GN flag |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `expat` | `2.6.4` | `expat` | `use_system_expat = true` |
| 1 | `brotli` | `1.1.0` | `libbrotlidec`, `libbrotlienc`, `libbrotlicommon` | `use_system_libbrotli = true` |
| 1 | `libwebp` | `1.5.0` | `libwebp`, `libwebpdemux`, `libwebpmux` | `use_system_libwebp = true` |
| 1 | `libjpeg-turbo` | `3.1.0` | `libturbojpeg`, `libjpeg` | `use_system_libjpeg = true` |
| 2 | `libpng` | `1.6.45` | `libpng`, `libpng16` | `use_system_libpng = true` |
| 2 | `freetype` | `2.13.3` | `freetype2` | `use_system_freetype = true` |
| 2 | `harfbuzz` | `10.2.0` | `harfbuzz`, `harfbuzz-subset` | `use_system_harfbuzz = true` |

## Planned Next
- **Tier 3:** `zlib-ng` (with `--zlib-compat` ABI verification)

## Consumer Usage (`PKG_CONFIG_PATH`)
```sh
gh release download core-libs-latest -R awesome-os/cap-core-libs -D /tmp/core-in
(cd /tmp/core-in && sha512sum -c SHA512SUMS.txt)
mkdir -p /opt/aos-core && zstd -dc /tmp/core-in/cap-core-libs-linux-x64.tar.zst | tar -C /opt/aos-core -xf -
export PKG_CONFIG_PATH="/opt/aos-core/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
```
Zero changes to Chromium `BUILD.gn` required — instant rollback by unsetting `PKG_CONFIG_PATH`.
