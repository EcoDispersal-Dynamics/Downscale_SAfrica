# Africa-Wide 1 km LULC Scenario Downscaling Workflow

This repository is the code companion to research on projected African land-cover change and landscape structure. We develop annual 1 km land-use and land-cover (LULC) projections by allocating land-use changes from LandSyMM onto ESA WorldCover 2021 using LandScaleR v1.2.0. LandSyMM is the coupled modelling system; PLUM v2 is its land-use component.

The annual African LULC dataset is a separate research output. Allocation settings describe its production method, not its identity.

## Repository Role

The public repository publishes code. A reviewed software release is intended to be connected to Zenodo, independently of the raster-data deposit.

- Production code and selected analysis scripts will be committed after release review; the current Git tree is not yet the complete principal workflow.
- Large raster inputs and outputs belong in the separate data archive, not in Git.
- Manuscript sources and submission outputs remain outside the software release.
- The local project contains additional inputs, results and preparation files excluded by the current ignore rules. Local availability does not imply inclusion in the public repository.

## Scientific Scope

- Geographic domain: continental Africa.
- Fine-resolution baseline: ESA WorldCover 2021.
- Land-use change driver: LandSyMM projections through PLUM v2.
- Allocation framework: LandScaleR v1.2.0.
- Spatial reference for analysis-ready rasters: `ESRI:102022` Africa Albers Equal Area.
- Spatial resolution: 1 km.
- Temporal coverage: the actual 2021 baseline and annual projected states from 2022 to 2100.
- Scenario set: SSP1-RCP2.6, SSP2-RCP4.5, SSP3-RCP7.0, SSP4-RCP6.0, SSP5-RCP8.5.

## Principal Configuration

The principal projections use fuzzy allocation with multiplier f=1.75, kernel radius 1, Synergy Table 1 and random seed 42 on each annual allocation call. Production outputs are retained locally under `ESA_PLUM_Downscaled/fuzzy_1.75/output/`.

Sensitivity assessments compare fuzzy multipliers 1, 1.5, 1.75 and 2 at radius 1 with deterministic allocation at radius 2. These settings are methodological contrasts, not separately named principal datasets or rankings of predictive accuracy. Historical raster results remain local; retired workflow scripts are no longer part of the current code tree.

The analysis reports class areas, gains and losses, Aggregation Index, mean patch area, country-level cropland change and allocation sensitivity. Comparisons with upstream forcing and the related HILDA+ allocation are consistency checks, not independent validation of future outcomes.

## Local Workspace Layout

These directories describe the complete local project, not the current public Git payload:

- `ESA_PLUM_Downscaled/`: production and sensitivity workflows and retained raster results.
- `PLUM_Africa_Data/`: PLUM v2 input preparation and processed driver data.
- `ESA_WorldCover/`: reference-data preparation and baseline inputs.
- `Africa_Shapefile/`: spatial inputs for production.
- `scripts/`: shared input-preparation utilities.
- `analysis/`: principal Albers assembly, landscape metrics, country summaries, figures, tables and data-deposit preparation.

## Data Products

The planned raster-data deposit uses the same principal Albers rasters and baseline as the research analysis, rather than the older deterministic or unnamed fuzzy products. It includes:

- 3,160 projected categorical tiles: five scenarios, eight processing tiles and 79 annual states.
- The actual 2021 baseline and 395 portable annual VRT mosaics to be built from staged tiles.
- The common valid-data mask, fixed macroregions, Natural Earth country boundaries and source information.
- Registered full-precision research tables, class definitions, crosswalk metadata and methods documentation.

Tiles retain their footprints. Analysis uses the supplied common mask and valid-tile overlap priority; overlapping tile areas must not be summed directly. Categorical reprojection uses nearest-neighbour resampling onto a 1000 m Albers grid.

## Requirements

The complete workflow was developed on an HPC system using R and Slurm:

- R 4.2.2 or newer
- LandScaleR v1.2.0
- R packages including `terra`, `sf`, `future`, `data.table`, `ggplot2`, `patchwork`, and `landscapemetrics`
- GDAL command-line tools for raster reprojection, mosaicking, and VRT handling
- Slurm and a C shell for the supplied production submission helper

Continental production, reprojection and archive staging require compute-node resources. Preflight and tiny synthetic checks do not substitute for full-raster validation.

## Local Production Example

The principal workflow is currently available in the local project and awaits inclusion in the reviewed code release. Its submission helper accepts a scenario and optional cluster settings:

```bash
cd ESA_PLUM_Downscaled/fuzzy_1.75
tcsh submit_esa_fuzzy_array.csh SSP1_RCP26
```

This submits eight processing-tile tasks for one scenario. Before execution, adapt the hard-coded project path, input locations, module settings, partition and node selection to the target cluster. Do not rerun production merely to reproduce the existing documentation.

## Local Documentation

The following files are retained locally and are not yet included in the public Git tree:

```text
analysis/README.md
analysis/publications/01_zenodo_dataset/README.md
analysis/publications/01_zenodo_dataset/metadata/release_scope.csv
analysis/publications/01_zenodo_dataset/metadata/table_registry.csv
```

They document the analysis workflow, dataset preparation, separation of release payloads and registered research tables.

## Release Readiness

Principal source selection, table registration and synthetic release tests have passed. The revised principal raster archive has not yet been staged, packaged or assigned a DOI. Portable VRT construction, per-file checksum generation and full extracted-archive verification remain part of that staging run.

Software-release selection and licensing, third-party attribution, citation metadata and Zenodo publication remain pending. Code and dataset records will be cited separately once published. Do not upload the local workspace recursively or treat the current repository as a completed software release.

## Citation

Software and dataset citation details and Zenodo DOIs will be added after the respective releases are approved.

## License

Software and dataset licence terms will be confirmed before their respective releases. Third-party inputs retain their upstream attribution and licensing requirements.

## Contact

For questions or issues, open a GitHub issue or contact the repository maintainer.
