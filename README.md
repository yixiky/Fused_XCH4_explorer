<div align="center">

# Fused XCH₄ Explorer

**Browse, compare and download global daily-fused satellite methane (XCH₄), 2020–2023, in your browser.**

[![Open the explorer](https://img.shields.io/badge/Open%20the%20explorer-082a54?style=for-the-badge&logo=googlemaps&logoColor=white)](https://yixiky.github.io/Fused_XCH4_explorer/)

[![Paper](https://img.shields.io/badge/Paper-AMT%202026-1a80bb)](https://doi.org/10.5194/amt-19-4313-2026)
[![Dataset](https://img.shields.io/badge/Dataset-Zenodo%20v2-298c8c)](https://doi.org/10.5281/zenodo.20304047)
[![Data license](https://img.shields.io/badge/Data-CC%20BY%204.0-ea801c)](https://creativecommons.org/licenses/by/4.0/)
[![Code license](https://img.shields.io/badge/Code-MIT-566577)](LICENSE)

<img src="assets/hero_202312.png" alt="Global map of fused XCH4, monthly mean for December 2023" width="100%">

</div>

## About

The explorer shows monthly means of the **Fused XCH₄** dataset: a global, daily, 0.1° land product that combines GOSAT, GOSAT-2 and TROPOMI methane retrievals into one harmonized record using machine learning-based bias correction and data fusion (Keya et al., 2026).

Everything runs in the browser. There is nothing to install and no account to create.

## Key features

| | |
|---|---|
| 🗺️ **Explore the maps** | Play 48 monthly maps (Jan 2020 – Dec 2023), zoom in anywhere, and swipe to compare two months. |
| 📍 **Pick a place** | Click a cell, draw a box, or search 245 countries and well-known methane regions to see the monthly time series, trend and mean. |
| ⬇️ **Download only what you need** | Clip by country, region, map selection or coordinates, choose the months, and save as NetCDF, GeoTIFF, CSV, or an area-average CSV. |
| 🌐 **Three languages** | English, 中文 and 한국어. |
| 🌓 **Light and dark themes** | Follows your system setting, or choose one. |

## Download formats

| Format | What you get | Opens in |
|---|---|---|
| **NetCDF (.nc)** | Grid with `time`, `lat`, `lon` and `xch4` (ppb), CF-1.8 attributes | Python (xarray), Panoply, GIS |
| **GeoTIFF (.tif)** | One band per month, EPSG:4326, band names `YYYY-MM` | QGIS, ArcGIS, rasterio |
| **CSV** | One row per cell and month: `lat, lon, month, xch4_ppb` | Excel, pandas, R |
| **CSV, area average** | One row per month: latitude-weighted mean and number of cells | Excel, pandas, R |

Coordinates are cell centers on the same 0.1° grid as the Zenodo files. Cells without data are empty in the CSV and `-9999` in NetCDF and GeoTIFF.

Need **daily** values or the individual sensor layers? Download the full dataset from [Zenodo](https://doi.org/10.5281/zenodo.20304047).

## Quick start with a downloaded file

```python
import xarray as xr

ds = xr.open_dataset("fused_xch4_Bangladesh_202101-202212.nc")
ds["xch4"].mean(dim=["lat", "lon"]).plot()   # monthly time series for the area
```

## Run it locally

The site is static HTML. Serve the folder with any web server:

```bash
git clone https://github.com/yixiky/Fused_XCH4_explorer.git
cd Fused_XCH4_explorer
python -m http.server 8000
# open http://localhost:8000
```

## How to cite

If you use these data, please cite both the paper and the dataset.

> Keya, J. N., Kim, Y., Choi, H., and Im, J.: Enhanced methane monitoring: a globally harmonized daily 0.1° XCH₄ through machine learning-based fusion of GOSAT, GOSAT-2, and TROPOMI, Atmos. Meas. Tech., 19, 4313–4334, https://doi.org/10.5194/amt-19-4313-2026, 2026.

> Keya, J. N., Kim, Y., Choi, H., and Im, J.: A global harmonized daily 0.1° XCH₄ from GOSAT, GOSAT-2, and TROPOMI using machine learning-based bias correction and data fusion (v2), Zenodo [data set], https://doi.org/10.5281/zenodo.20304047, 2026.

<details>
<summary>BibTeX</summary>

```bibtex
@article{keya2026enhanced,
  title   = {Enhanced methane monitoring: a globally harmonized daily 0.1\textdegree{} {XCH$_4$} through machine learning-based fusion of {GOSAT}, {GOSAT-2}, and {TROPOMI}},
  author  = {Keya, Jebun Naher and Kim, Yejin and Choi, Hyunyoung and Im, Jungho},
  journal = {Atmospheric Measurement Techniques},
  volume  = {19},
  number  = {12},
  pages   = {4313--4334},
  year    = {2026},
  doi     = {10.5194/amt-19-4313-2026}
}

@misc{keya2026dataset,
  title     = {A global harmonized daily 0.1\textdegree{} {XCH$_4$} from {GOSAT}, {GOSAT-2}, and {TROPOMI} using machine learning-based bias correction and data fusion},
  author    = {Keya, Jebun Naher and Kim, Yejin and Choi, Hyunyoung and Im, Jungho},
  publisher = {Zenodo},
  version   = {v2},
  year      = {2026},
  doi       = {10.5281/zenodo.20304047},
  note      = {Data set}
}
```

</details>

## License

- **Code** (this website): [MIT](LICENSE)
- **Data** (Fused XCH₄): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please cite the paper and the dataset as above.

Coastlines and country borders: [Natural Earth](https://www.naturalearthdata.com/) (public domain).
