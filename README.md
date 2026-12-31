# `awesome-os/cap-core-libs`

Automated, independently versioned builds of the core C/C++ leaf libraries shared by **Chromium (`use_system_*`)**, **`node-b8g`**, **Skia/Dawn**, and **UGDF**.

## Tier 1 (Active)
| Library | Version | `pkg-config` modules | Chromium GN flag |
| :--- | :--- | :--- | :--- |
| `expat` | `2.6.4` | `expat` | `use_system_expat = true` |
| `brotli` | `1.1.0` | `libbrotlidec`, `libbrotlienc`, `libbrotlicommon` | `use_system_libbrotli = true` |
| `libwebp` | `1.5.0` | `libwebp`, `libwebpdemux`, `libwebpmux` | `use_system_libwebp = true` |
| `libjpeg-turbo` | `3.1.0` | `libturbojpeg`, `libjpeg` | `use_system_libjpeg = true` |

## Planned Next
- **Tier 2:** `libpng`, `freetype`, `harfbuzz`
- **Tier 3:** `zlib-ng` (with `--zlib-compat` ABI verification)

## Consumer Usage (`PKG_CONFIG_PATH`)
```sh
gh release download tier1-latest -R awesome-os/cap-core-libs -D /tmp/core-in
(cd /tmp/core-in && sha512sum -c SHA512SUMS.txt)
mkdir -p /opt/aos-core && zstd -dc /tmp/core-in/cap-core-libs-tier1-linux-x64.tar.zst | tar -C /opt/aos-core -xf -
export PKG_CONFIG_PATH="/opt/aos-core/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
```
Zero changes to Chromium `BUILD.gn` required — instant rollback by unsetting `PKG_CONFIG_PATH`.
