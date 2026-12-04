# census_2020_dataset

MATLAB code and data to rebuild the 2020 Census tract, urban area, and FCC
Partial Economic Area (PEA) datasets used by
[Generic_Bugsplat](https://github.com/nicklasorte/Generic_Bugsplat) and
[Census_Functions](https://github.com/nicklasorte/Census_Functions), from
public Census Bureau and FCC sources.

The outputs drop into existing code: same file names, same variable names,
and the same columns in the same order. New columns are added only at the
end.

## Quick start

```matlab
init_build_census_datasets_rev1     % build, validate, and save everything
results = runtests("tests")         % run the tests
```

Requires MATLAB R2025b with the Mapping Toolbox. The first run downloads
about 150 MB (tracts, urban areas, check files) into `cache/`. To redo the
block pass from the TIGER/Line block files (about 6 GB), set
`cfg.tf_rebuild_blocks = true` in the entry script; otherwise the build reads
the committed block results in `data/tiger<year>/derived/`.

## Outputs

Each TIGER/Line release has its own folder, `data/tiger<year>/`, with the
same file names and columns. Two are committed:

- `data/tiger2026/`: TIGER/Line 2026, the most recent release (the default).
- `data/tiger2023/`: TIGER/Line 2023, the release the legacy Census_Functions
  files used. Use it to keep tract locations identical to past results.

Populations, urban area codes, and PEAs are the same in both (every release
carries the 2020 Census counts); only the tract internal points differ for
about 19,700 tracts. To build a release, set `tiger_year` in
`init_build_census_datasets_rev1`. Each folder has its own `derived/` block
results and a `MANIFEST.csv` of its sources, and each release's reports are in
`reports/tiger<year>/`.

| File | Variable | Size |
|---|---|---|
| `Cascade_new_full_census_2023_UA.mat` | `new_full_census_2020` | 85,529 x 7 `double` |
| `cell_urbanarea_census_data_2020_2023.mat` | `cell_ua_census_data_2020` | 2,633 x 14 `cell` |
| `cell_pea_census_data_2020_2023.mat` | `cell_pea_census_data_2020` | 416 x 10 `cell` |
| `census_2020_tracts.csv` | | Tract array as text |

The file names keep `2023` so existing `load` calls work. The folder name
(`tiger2023`, `tiger2026`) gives the TIGER/Line release; every release carries
the 2020 Census counts.

### Tract array (`Cascade_new_full_census_2023_UA.mat`)

| Column | Contents |
|---|---|
| 1 | Tract GEOID (11 digits) |
| 2 | Latitude of the TIGER/Line internal point |
| 3 | Longitude of the TIGER/Line internal point |
| 4 | 2020 Census population |
| 5 | Urban area code (UACE) or `NaN`: the smallest UACE of any block in the tract (legacy rule) |
| 6 | *New.* PEA number |
| 7 | *New.* Urban population: population of the tract's blocks that are in any urban area |


### Urban area cell

One row per urban area that has at least one tract in column 5 above, sorted
by column 4, descending.

| Column | Contents |
|---|---|
| 1 | Urban area name |
| 2 | UACE |
| 3 | Empty (boundaries are in `cache/cell_urbanarea_census_data_2020_2023_contours.mat`) |
| 4 | Population: sum of column 7 |
| 5 | Centroid of the urban area boundary, `[lat lon]` |
| 6 | Tract GEOIDs (tracts whose UACE is this urban area) |
| 7 | Tract populations |
| 8 | Empty |
| 9 | Tract internal points, `[lat lon]` |
| 10 | *New.* Block group GEOIDs (12 digits) of this urban area's pieces |
| 11 | *New.* Piece population: blocks of this urban area within the block group |
| 12 | *New.* Piece point, `[lat lon]`: population-weighted mean of the blocks' internal points |
| 13 | *New.* Parent tract GEOID of each piece (matches the tract array, column 1) |
| 14 | *New.* Urban area population from blocks: sum of column 11 |

Columns 10-14 count only the blocks that are in the urban area, so a tract
split between an urban area and rural land, or between two urban areas, is
counted in the right place. To use them with a zone's tract list, select the
pieces whose column 13 is in the zone.

### PEA cell

One row per PEA, 1-416, in number order.

| Column | Contents |
|---|---|
| 1 | PEA name |
| 2 | PEA number |
| 3 | PEA boundary from the FCC shapefile, `[lat lon]`, each part followed by a NaN row |
| 4 | Population: sum of column 7 |
| 5 | Centroid of the PEA boundary, `[lat lon]` |
| 6 | Tract GEOIDs |
| 7 | Tract populations |
| 8 | Empty |
| 9 | Tract latitude only (N x 1, as in the legacy file) |
| 10 | *New.* Tract internal points, `[lat lon]` |

## Method

1. **Tracts.** GEOID and internal point from the TIGER/Line tract files for
   all 56 state-equivalents (50 states, DC, Puerto Rico, and the four Island
   Areas).
2. **Blocks.** Each TIGER/Line block file gives `POP20` (2020 Census
   population) and `UACE20` (urban area) for every 2020 block. Blocks are
   summed to tracts by GEOID prefix. Connecticut blocks keep the 2020 county
   codes while tracts use the 2022 planning regions, so they're matched by
   tract code; two repeated water tract codes are resolved by testing the
   block's internal point against the tract polygons.
3. **Urban areas.** A tract's UACE is the smallest UACE among its blocks
   (the legacy rule). Urban pieces are the urban blocks summed by block group
   and urban area.
4. **PEAs.** Tracts are assigned through their county, using the county list
   in 47 CFR Part 27, Appendix A to Subpart A, plus a crosswalk for counties
   created or renamed since 2010 (`data/raw/county_fips_changes.csv`). The
   boundaries and names come from the FCC PEA shapefile.

## Checks

The build stops before saving if any check fails. The results are in
[`reports/tiger2026/validation_report.md`](reports/tiger2026/validation_report.md)
(2026) and [`reports/tiger2023/validation_report.md`](reports/tiger2023/validation_report.md)
(2023). The checks
include:

- Population totals equal the published 2020 counts exactly: 331,449,281
  (50 states and DC), 3,285,874 (Puerto Rico), and each Island Area.
- Tract population equals the Census Bureau's independent 2020 Centers of
  Population tract file for every tract outside Connecticut.
- Internal points equal the 2026 Gazetteer.
- Every tract is in exactly one PEA, and urban area and PEA rows match the
  tract array.

The tests also rerun the block pass for DC and Connecticut and compare it
with `data/tiger2026/derived/`, and they replay the Generic_Bugsplat zone workflow on a
test zone. An independent Python reimplementation in
`tools/reference_python/` produces the same outputs.

## Changes from the legacy Census_Functions files

The legacy files were built from the TIGER/Line 2023 release.

### Tract array: `data/tiger2023/` compared with the legacy file

Checked on 2026-12-04 against the current Census_Functions files on GitHub.

Compared with the legacy `Cascade_new_full_census_2023_UA.mat`:

| Column | Result |
|---|---|
| 1. GEOID, and row order | Identical (85,529 tracts) |
| 2-3. Center latitude and longitude | Identical |
| 4. Population | Identical |
| 5. Urban area code | Identical except two tracts (see below) |
| 6-7. PEA number, urban population | New columns |

Two Connecticut water tracts, `09120990000` and `09170990000`, share a
tract code. The legacy code gave the New Haven urban area (UACE 62407) to
the wrong one. Both tracts have zero population, so no population total
changes.

### Tract array: `data/tiger2026/` compared with the legacy file

- Same tracts and populations as `data/tiger2023/`.
- Center points differ for 19,748 tracts because the 2026 release redraws
  tract outlines more accurately: median shift 34 m, 95th percentile 908 m,
  848 tracts more than 1 km, largest 37.6 km (Alaska).
- Per-tract values:
  [`reports/tiger2026/legacy_comparison_tracts.csv`](reports/tiger2026/legacy_comparison_tracts.csv),
  with a summary in [`reports/tiger2026/legacy_comparison.md`](reports/tiger2026/legacy_comparison.md).
  Regenerate both with `init_compare_legacy_rev1`.

### Urban area and PEA cells (both releases)

- Urban area cell: same urban areas in the same order as the legacy file. Only
  the New Haven row differs, by the two water tracts above. Columns 10-14 are
  new.
- PEA cell: names, numbers, boundaries, and centroids match the legacy file.
  The legacy file placed tracts by testing their center against the PEA
  polygon, which left 520 coastal and island tracts (492,278 people) out.
  Tracts are now assigned by county, so PEA populations sum to the national
  total; every tract the legacy file did place is in the same PEA. Column 10
  is new.

The full 2023 comparison is in
[`reports/tiger2023/legacy_reproduction.md`](reports/tiger2023/legacy_reproduction.md);
regenerate it with `init_reproduce_legacy_2023_rev1`.

## Sources

| Source | Use |
|---|---|
| [TIGER/Line 2026](https://www2.census.gov/geo/tiger/TIGER2026/): STATE, TRACT, TABBLOCK20, UAC20 | Tracts, blocks, urban areas |
| FCC PEA shapefile (`data/raw/FCC_PEAs_Website/`) | PEA boundaries and names |
| [47 CFR Part 27, Appendix A to Subpart A](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-B/part-27/subpart-A) | PEA county list |
| FCC DA 14-759, Appendix A (`data/raw/DA-14-759A2.pdf`) | PEA names (check) |
| [2020 Centers of Population by tract](https://www2.census.gov/geo/docs/reference/cenpop2020/tract/CenPop2020_Mean_TR.txt) | Population check |
| [2026 Gazetteer tract file](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2026_Gazetteer/2026_Gaz_tracts_national.zip) | Internal point check |

`data/tiger<year>/MANIFEST.csv` records the size and SHA-256 hash of every
source file used for that release's outputs. `data/raw/` holds the source
files shared by all releases (FCC PEA shapefile and lists).
