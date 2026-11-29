# Written offer for source code

The release `postgis-bundle-pg17-3.6.2` in this repository holds an unmodified copy of
`postgis-bundle-pg17-3.6.2x64.zip`, the PostGIS 3.6.2 Windows bundle for PostgreSQL 17
published by the PostGIS project at
<https://download.osgeo.org/postgis/windows/pg17/archive/postgis-bundle-pg17-3.6.2x64.zip>.

Townlight did not build or change these files. Townlight uses them only to run its own
automated tests on Windows.

Parts of the bundle are licensed under the GNU General Public License version 2 (GPL-2.0),
the GNU Lesser General Public License version 2.1 (LGPL-2.1), and other licenses. Some
license texts ship inside the zip file. The release also holds `LICENSE-GPL-2.0.txt`
(from the bundle's `bin/COPYING`) and `LICENSE-LGPL-2.1.txt` (the `COPYING` file from
the GEOS 3.14.1 source).

## Source code in this release

The release also holds the upstream source code for the main components:

| File | Component | Upstream |
|---|---|---|
| `postgis-3.6.2.tar.gz` | PostGIS 3.6.2 (GPL-2.0-or-later) | <https://download.osgeo.org/postgis/source/postgis-3.6.2.tar.gz> |
| `geos-3.14.1.tar.bz2` | GEOS 3.14.1 (LGPL-2.1) | <https://download.osgeo.org/geos/geos-3.14.1.tar.bz2> |
| `pgrouting-4.0.1.tar.gz` | pgRouting 4.0.1 (GPL-2.0-or-later) | <https://github.com/pgRouting/pgrouting/releases/tag/v4.0.1> |

## Offer

For at least three years from 2026-11-29, Townlight will give anyone a copy of the
complete corresponding source code for any GPL or LGPL component of this bundle that
Townlight is able to obtain, for no more than the cost of sending it.

To ask, open an issue in this repository: <https://github.com/townlight/third-party/issues>.

## Known limit

The PostGIS project publishes the Windows bundle build scripts ("installer source") for
some versions at <https://download.osgeo.org/postgis/windows/source/>. On 2026-11-29 that
folder did not hold the build scripts for the 3.6.2 bundle. If you need them, Townlight
will ask the PostGIS project for them on your behalf.
