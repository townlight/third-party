# Townlight third-party files

Exact copies of third-party files that Townlight's automated tests depend on. They are kept
here so a test run never breaks when an upstream site is down, moves a file, or deletes it.

**Rules for this repository:**

- Files are byte-for-byte copies of the upstream originals. Nothing here is changed or rebuilt.
- Each set is a GitHub release with its own tag. It holds the files, a `SHA256SUMS.txt`,
  the license texts, and the source code or a written offer for source code.
- A release is never edited or deleted once Townlight code points at it. A new upstream
  version gets a new release with a new tag.
- Townlight checks every file against the SHA-256 pinned in its own source before use.
  A copy here that does not match is refused.
- A weekly check (`.github/workflows/check-copies.yml`) downloads every file and compares
  it with `SHA256SUMS.txt`.

## Sets

| Release | What | Upstream | Used by |
|---|---|---|---|
| [`postgis-bundle-pg17-3.6.2`](https://github.com/townlight/third-party/releases/tag/postgis-bundle-pg17-3.6.2) | PostGIS 3.6.2 Windows bundle for PostgreSQL 17, plus source for PostGIS, GEOS and pgRouting | <https://download.osgeo.org/postgis/windows/pg17/archive/> | Windows contract tests in `townlight/meetings`, `townlight/sunshine`, `townlight/zone` |

### postgis-bundle-pg17-3.6.2

| File | Bytes | SHA-256 |
|---|---|---|
| `postgis-bundle-pg17-3.6.2x64.zip` | 123,959,035 | `7ba180ee2a352987b9a2f194673652c59483b55852295ccf401dceccd8765425` |
| `postgis-3.6.2.tar.gz` | 16,287,110 | `d488089a64ee4060bce7dbba0291fcca358e7f7ac5230e2ee5b344e7485729c4` |
| `geos-3.14.1.tar.bz2` | 7,013,834 | `3c20919cda9a505db07b5216baa980bacdaa0702da715b43f176fb07eff7e716` |
| `pgrouting-4.0.1.tar.gz` | 3,854,718 | `21c071983a682e048da28f0f211205a20f27ef3708c0b637b4e6e29994d7d699` |
| `LICENSE-GPL-2.0.txt` | 18,092 | `8177f97513213526df2cf6184d8ff986c675afb514d4e68a404010521b880643` |
| `LICENSE-LGPL-2.1.txt` | 26,530 | `dc626520dcd53a22f727af3ee42c770e56c97a64fe3adb063799d8ab032fe551` |
| `SOURCE-OFFER.md` | 2,024 | `d54f6251a70c4408f3361748adeecdc53f7171d624edde6f6f0fd8c5c015ecc1` |

How the copies were checked (2026-11-29):

- The bundle zip matches the SHA-256 pinned in Townlight's CI and the MD5 that the PostGIS
  project publishes next to it (`faca768cc580c4ab2eef621be05b408e`).
- `pgrouting-4.0.1.tar.gz` matches the SHA-256 GitHub shows for the upstream release asset.
- `postgis-3.6.2.tar.gz` and `geos-3.14.1.tar.bz2` were downloaded over HTTPS from
  download.osgeo.org. We did not find an upstream checksum file for them (`.md5` returned 404).
- `LICENSE-GPL-2.0.txt` is `bin/COPYING` from the bundle.
- `LICENSE-LGPL-2.1.txt` is `COPYING` from the GEOS 3.14.1 source.
- `SOURCE-OFFER.md` is the written offer for source code (also in this repository).

Why it exists: on 2026-11-28 download.osgeo.org returned 500/502 errors and dropped
connections for hours, and Windows contract runs failed before any test ran.

## Licenses

The files in each release keep their upstream licenses. The PostGIS bundle includes GPL-2.0
and LGPL components; see [SOURCE-OFFER.md](SOURCE-OFFER.md) for the source code and the
written offer.

This repository's own code is licensed under the Apache License, Version 2.0
(see [LICENSE](LICENSE)). This repository's own documents are licensed under
CC BY 4.0.

## Agent-Ready Standard

This repository is a fixture supply repository: it has no runtime service, API,
or `install-manifest.json`. The [ForkCommons Agent-Ready Standard v1.0](https://github.com/forkcommons/.github/blob/main/docs/AGENT-READY-STANDARD.md)
applies to the Townlight products that consume these copies; each product publishes
its own `install-manifest.json` and Agent-Ready documentation. Files and release
assets here remain byte-for-byte upstream copies and are never modified for
Agent-Ready work.
