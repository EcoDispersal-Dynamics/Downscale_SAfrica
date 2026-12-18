# Annual 1 km land use and land cover projections for Africa

We used [LandScaleR](https://doi.org/10.1016/j.envsoft.2023.105826) to allocate annual LandSyMM/PLUM v2 land-use changes onto the [ESA WorldCover 2021](https://doi.org/10.5281/zenodo.7254221) baseline. The [downscaling script](ESA_PLUM_Downscaled/fuzzy_1.75/run_downscale_fuzzy_genius_clean.R) produces categorical maps for 2022–2100 using fuzzy allocation (multiplier 1.75, kernel radius 1, seed 42 at each annual step).

## Run one scenario and tile

Use R 4.2.2 or newer with `terra`, `future` and LandScaleR 1.2.0. The script uses eight workers. Supply these prepared inputs relative to the repository root:

- `ESA_WorldCover/processed/processed_1km/ESA_WorldCover_2021_aligned_1km_waterfilled.tif`: the aligned geographic reference raster.
- `PLUM_Africa_Data/processed_data/<scenario>/`: 79 annual change rasters named `<scenario>_*_africa.tif`, covering `2021_2022` through `2099_2100`.

From the repository root, run:

```sh
Rscript ESA_PLUM_Downscaled/fuzzy_1.75/run_downscale_fuzzy_genius_clean.R SSP2_RCP45 1
```

Choose `SSP1_RCP26`, `SSP2_RCP45`, `SSP3_RCP70`, `SSP4_RCP60` or `SSP5_RCP85` and a tile number from 1 to 8. The script writes geographic tiles under `ESA_PLUM_Downscaled/fuzzy_1.75/output/<scenario>/region<tile>/`. The separate raster dataset contains the reprojected 1 km Africa Albers tiles, annual mosaics and 2021 baseline. These data are not stored in Git.