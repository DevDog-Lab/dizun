# DIZUN

[Japanese](README.ja.md)

**A native macOS app for creating and extracting archives and optimizing images. In development and unreleased.**

DIZUN is designed for reliable handling of Japanese filenames and file exchange between macOS and Windows. All processing happens locally, with no telemetry, ads, analytics, update checks, or external API calls.

| Archive | Settings |
| :---: | :---: |
| <img src="Assets/readme-archive-en-transparent.png" width="440" alt="DIZUN archive window in English"> | <img src="Assets/readme-settings-en-transparent.png" width="344" alt="DIZUN image optimization settings in English"> |

The name comes from turning the lowercase word `unzip` upside down to read `dizun`, reflecting the app's two complementary operations.

## Archive support

| Format | Create | Extract | Preview |
| --- | --- | --- | --- |
| ZIP | Yes | Yes | Yes |
| TAR, TAR.GZ, TAR.BZ2, TAR.XZ | Yes | Yes | Yes |
| 7z | Yes | Yes | Yes |
| RAR and RAR5 | — | Yes | Yes |
| LZH and LHA | — | Yes, including CP932 filenames | Yes |
| Standalone GZ, BZ2, and XZ | — | Yes | Yes |

- The native ZIP engine supports Store, Deflate, ZIP64, streaming writes, and CRC and size checks.
- ZIP creation supports UTF-8 with NFC normalization and CP932 for Japanese Windows environments. Extraction supports automatic detection, manual encoding selection, and Info-ZIP Unicode Path extra fields.
- Encrypted ZIP creation supports WinZip AES-256 and legacy ZipCrypto. DIZUN nests the original archive inside the encrypted ZIP to hide filenames and structure and unwraps it automatically on extraction.
- Other formats use pinned builds of libarchive and liblzma. DIZUN detects formats by content and warns when a filename extension disagrees. Encrypted 7z and RAR, split archives, and self-extracting archives are unsupported.
- Extraction checks paths, skips symlinks, applies limits to expansion and entry counts, and preserves quarantine attributes. Name collisions are resolved without overwriting existing files.

## Image optimization and macOS integration

<img src="Assets/readme-images-en-transparent.png" width="560" alt="DIZUN Images tab with long-edge limit, target size, and Trash options">

- PNG optimization strips metadata and recompresses image data while preserving scanlines. JPEG optimization strips metadata and copies scan data when no orientation correction or resizing is required.
- Optional settings cap the long edge or target a JPEG file size. DIZUN verifies the generated file and replaces the original only when the result is smaller. Originals can be kept in the Trash.
- Drag files onto the droplet or Dock icon, use Finder Services, or preview an archive and select its filename encoding before extraction.
- The app offers Japanese and English. The CLI provides `dizun pack`, `unpack`, `list`, and `selftest`.

## Build from source

DIZUN requires macOS 14 or later on Apple silicon. Run `./scripts/build-app.sh` with the Xcode 27.2 toolchain to build and install `/Applications/DIZUN.app`. If the archive XCFramework is missing, the script builds it from the audited xz v5.8.4 and pinned libarchive checkouts under `research/`.

Run `swift test` for the local test suite. Archive interoperability has been checked on macOS with 7-Zip, Info-ZIP unzip, ditto, Python's zipfile, and macOS tar. The vendored libarchive build passed 1,152 upstream tests. Interoperability on Windows hardware remains unverified. The app has not been signed for distribution or notarized.

## Documentation and license

- [Product specification](docs/SPEC.md) and [architecture decisions](docs/ARCHITECTURE_DECISION.md)
- [Brand concept](docs/DIZUN_BRAND_CONCEPT.md) and [development log](docs/WORK_LOG.md)
- [Security policy](SECURITY.md) and [contributing](CONTRIBUTING.md)
- [Open-source audit](docs/OSS_AUDIT.md) and [third-party notices](THIRD_PARTY_NOTICES.md)

DIZUN's own code is under the [MIT License](LICENSE). The ZIP and image engines use no third-party code. The multi-format archive engine statically links pinned versions of libarchive and liblzma.
