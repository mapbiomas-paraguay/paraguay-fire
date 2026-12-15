# MapBiomas Fire Paraguay · Collection 2 (1985–2025)

**English** · [Español](README-ES.md)

Scripts and execution guide used to produce **Collection 2 of burned areas in Paraguay** (Landsat, 30 m, annual series 1985–2025) within the MapBiomas Fire Network.

Classification uses a Deep Neural Network (DNN) trained per region with burned and unburned samples over minimum-NBR Landsat mosaics. The methodology and shared algorithms belong to the MapBiomas Fire Network (IPAM, Brazil); this repository documents how they were applied to Paraguay and in which order.

> **Important:** the scripts in this folder are exact copies of the production versions. They were neither renamed nor modified. The traceability of each file (step, GEE source path and SHA-256 fingerprint) is in [SOURCES.md](SOURCES.md).

---

## 1. Workflow

```mermaid
flowchart LR
    subgraph P1["01 · Pre-classification (GEE)"]
        A1["1.1 Regions and<br/>30 km grid"] --> A2["1.2 investigate-scenes"]
        A2 --> A3["1.3 blockList-paraguai"]
        A3 --> A4["1.4 minNBR mosaic<br/>→ Cloud Storage"]
        A4 --> A5["1.5 Col1 → Col2 samples<br/>+ new samples"]
    end
    subgraph P2["02 · Classification (Colab)"]
        B1["2.1 DNN notebook<br/>train · predict · export"] --> B2["2.2 Review in the Toolkit"]
    end
    subgraph P3["03 · Post-classification (GEE)"]
        C1["3.1 Final version per<br/>region and year, no masks"] --> C2["3.2 LULC masks<br/>and pixel date"]
    end
    subgraph P4["04 · Sub-products"]
        D1["4.1 Annual and monthly"] --> D2["4.2 Frequency and accumulated"] --> D3["4.3 Year of last fire"]
        D3 --> D4["4.4 Binary rasters"] --> D5["4.5 Vectorization (Colab)"] --> D6["4.6 ID and area"] --> D7["4.7 Size ranges"] --> D8["4.8 Visualization"]
    end
    subgraph P5["05 · Statistics (CSV)"]
        E1["5.1–5.3 FireCCI · GABAM · MODIS"]
        E2["5.4 MapBiomas by region and version"]
    end
    subgraph P6["06 · Publication (Brazil team)"]
        F1["6.1 Copy to mapbiomas-public"]
    end
    A5 --> B1
    B2 -- "adjust samples and retrain" --> A5
    B2 --> C1
    E2 -. "supports the review" .-> B2
    C2 --> D1
    D8 --> F1
    C2 --> E2
```

The same workflow, with responsibilities and assets, is available as editable diagrams in [`docs/diagrams/`](docs/diagrams/) (open with [diagrams.net](https://app.diagrams.net/)).

## 2. Requirements

| You need | For |
|---|---|
| Google Earth Engine account with read access to `users/mapbiomasworkspace1/mapbiomas-fire` | Opening and running the scripts exactly as in production (request it from the Fire team). |
| Write permission on `projects/mapbiomas-paraguay` | Saving samples, classifications and sub-products. |
| Network Google Cloud Storage bucket | Steps 1.4 (mosaics) and 2.1 (notebook input). |
| Google Colab | Steps 2.1 (DNN classification) and 4.5 (vectorization). |
| Google Drive | Exports of steps 4.4 and 5.x (CSV). |

## 3. Step by step

| Step | Script | What it does | Parameters to set |
|---|---|---|---|
| 1.1 | *(assets)* | Processing regions and a 30 km grid used as visual support for sampling and validation. | — |
| 1.2 | [`investigate-scenes`](01-pre_classification/investigate-scenes) | Identifies Landsat scenes to exclude. | Click *Run* and choose: country Paraguay, year, Landsat sensor. |
| 1.3 | [`blockList-paraguai`](01-pre_classification/blockList-paraguai) | Records the IDs of scenes excluded from the mosaics. | Add the IDs found in step 1.2. |
| 1.4 | [`Toolkit_samples_collection`](01-pre_classification/Toolkit_samples_collection) | Reviews the final mosaic and exports it to Cloud Storage. | Country, region, year, minNBR mosaic, Cloud Storage export. |
| 1.5 | [`Toolkit_samples_collection`](01-pre_classification/Toolkit_samples_collection) | Rescues Col1 samples (*Rescue Samples*), re-exports them to the Col2 folder and collects new samples. | Country, region, year, Col1 source folder, Col2 target, sample version. The grid is added at the end of the code as support. |
| 2.1 | [`mapbiomas_fire_classification_v1_paraguai.ipynb`](https://colab.research.google.com/drive/1K9GEm8GjhRQutB0OpHx22kLks0zPvJuC) (Colab) | One notebook: libraries and authentication; DNN training; prediction, *opening/closing* filters and export to GEE. | Country, collection, sample version per region, trained model, years to classify. |
| 2.2 | [`Toolkit_samples_collection`](01-pre_classification/Toolkit_samples_collection) | Reviews results; if needed, samples are adjusted and training is repeated. | Country, region, year and classification version (at the end of the code). |
| 3.1 | [`1-final_classifications_no_masks`](03-post_classification/1-final_classifications_no_masks) | Merges the final versions of each region and year into one version without masks. | Country, collection number, year, final version per region and year. |
| 3.2 | [`2-export_masks_lulc_and_pixel_date`](03-post_classification/2-export_masks_lulc_and_pixel_date) | Applies land use and cover masks and filters; produces the final masked collection. | Country, collection, input and output paths, LULC Col3, regions, mask classes (25 non-vegetated area, 33 water). |
| 4.1 | [`1_burned_area_products_monthly_annual_coverage`](04-subproducts/1_burned_area_products_monthly_annual_coverage) | Annual and monthly burned area and their crossing with land cover. | Country, collection, LULC Col3. Check input and output paths. |
| 4.2 | [`2_burned_area_frequency_accumulated_coverage`](04-subproducts/2_burned_area_frequency_accumulated_coverage) | Frequency and accumulated burned area, crossed with land cover. | Country, collection, annual burned area, LULC Col3. |
| 4.3 | [`3_year_last_fire`](04-subproducts/3_year_last_fire) | Year of the last fire occurrence. | Country, collection, annual burned area. |
| 4.4 | [`4-export_vectorization_annual_burned`](04-subproducts/4-export_vectorization_annual_burned) | Exports annual binary rasters for vectorization. | Country, collection, annual burned area, Drive folder. |
| 4.5 | [`Col1_Fire_4.2-subproduct_export_vectorization_annual_burned.ipynb`](https://colab.research.google.com/drive/17IGlEKKtAC8mD_3iGiWTAHjc7_IUigAz?usp=sharing) (Colab) | Vectorizes scars, assigns IDs and sends them to GEE (Colab). | Country, collection, years. |
| 4.6 | [`5-export_annual_burned_id_and_size_by_year`](04-subproducts/5-export_annual_burned_id_and_size_by_year) | Multi-band images of scar ID and area (ha). | Country, collection, year range, vectorized scars. Check output paths. |
| 4.7 | [`6-export_scar_size_range_by_year`](04-subproducts/6-export_scar_size_range_by_year) | Classifies scars into eight size ranges. | Country, collection, scar area, ranges. Check output path. |
| 4.8 | [`Visualize-Collections-Fire`](04-subproducts/Visualize-Collections-Fire) | Visual review of sub-products before publication. | Country, collection, period, product paths, visualization. |
| 5.1 | [`toDrive-area-annual-FireCCI`](05-statistics/reference_products/toDrive-area-annual-FireCCI) | Annual FireCCI areas. | Country, boundary, regions, period, export folder. |
| 5.2 | [`toDrive-area-annual-GABAM`](05-statistics/reference_products/toDrive-area-annual-GABAM) | Annual GABAM areas. | Same. |
| 5.3 | [`toDrive-area-annual-MCD64A1`](05-statistics/reference_products/toDrive-area-annual-MCD64A1) | Annual MODIS MCD64A1 areas. | Same. |
| 5.4 | [`toDrive-area-annual-mapbiomas-fuego-paraguay`](05-statistics/reference_products/toDrive-area-annual-mapbiomas-fuego-paraguay) | Compares MapBiomas areas by region and version (validation of preliminary classifications and Col2 vs Col1). | Country, version, years, classification asset. |
| 5.x | [`05-statistics/subproducts/`](05-statistics/subproducts/) | Statistics of the C2 sub-products by land-cover class, month, frequency, last fire and scar size. | Year range and sub-product paths. |
| 6.1 | [`1-toAsset-Public`](06-publication/1-toAsset-Public) | Copies sub-products to `mapbiomas-public` and enables public read access. **Run by the Brazil team.** | `COUNTRY`, `COLLECTION`, `VERSION`, products in `rasters_names`. |

> Comparative statistics (step 5) support the review of classifications (step 2.2). GeoTIFF files and download links are produced by the Brazil team.

## 4. Folder structure

```
collection_02/
├── README.md · README-ES.md     ← this guide
├── SOURCES.md                   ← step → file → GEE path → SHA-256
├── 01-pre_classification/       ← steps 1.2 to 1.5 (and 2.2)
├── 02-classification/           ← step 2.1 (Colab notebook)
├── 03-post_classification/      ← steps 3.1 and 3.2
├── 04-subproducts/              ← steps 4.1 to 4.8
├── 05-statistics/
│   ├── reference_products/      ← steps 5.1 to 5.4
│   └── subproducts/             ← C2 sub-product statistics
├── 06-publication/              ← step 6.1 (Brazil team)
└── docs/diagrams/               ← editable diagrams (.drawio)
```

## 5. How to reuse this workflow

1. Request read access to the Network GEE repository and write access to `projects/mapbiomas-paraguay`.
2. Open each script from its link in [SOURCES.md](SOURCES.md) (live version) or paste the file from this folder into a new script in your GEE repository.
3. Follow the table in section 3 in order. Each script starts with a "what should I modify?" block listing its parameters.
4. For a new collection, copy this folder as `collection_03/`, update the scripts and regenerate `SOURCES.md`. Do not modify `collection_01/` or `collection_02/` once published.

## 6. Credits

- **Methodology and algorithms:** MapBiomas Fire Network, Amazon Environmental Research Institute (IPAM): Wallace Silva and Vera Arruda.
- **Paraguay Collection 2 production:** MapBiomas Paraguay Fire team. Focal point: Marcelo Pérez. Execution guide: Karim Aguilera.
- **Repository organization and documentation:** Claudia Palacios.

Full team and contacts in [`fire_landsat_30m/README.md`](../README.md).
