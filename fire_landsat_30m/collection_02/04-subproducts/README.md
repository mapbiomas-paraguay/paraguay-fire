# 04 · Sub-products / Subproductos

| Step / Paso | File / Archivo | Product / Producto |
|---|---|---|
| 4.1 | `1_burned_area_products_monthly_annual_coverage` | Annual and monthly burned area, crossed with land cover / Área quemada anual y mensual, con cruces con cobertura |
| 4.2 | `2_burned_area_frequency_accumulated_coverage` | Frequency and accumulated burned area / Frecuencia y área quemada acumulada |
| 4.3 | `3_year_last_fire` | Year of last fire / Año del último fuego |
| 4.4 | `4-export_vectorization_annual_burned` | Scar size (1/4): annual binary rasters to Drive / Tamaño de cicatriz (1/4): rásteres binarios anuales a Drive |
| 4.5 | [`Col1_Fire_4.2-subproduct_export_vectorization_annual_burned.ipynb`](https://colab.research.google.com/drive/17IGlEKKtAC8mD_3iGiWTAHjc7_IUigAz?usp=sharing) | Scar size (2/4): vectorization and IDs in Colab / Tamaño de cicatriz (2/4): vectorización e ID en Colab |
| 4.6 | `5-export_annual_burned_id_and_size_by_year` | Scar size (3/4): ID and area (ha) images / Tamaño de cicatriz (3/4): imágenes de ID y superficie (ha) |
| 4.7 | `6-export_scar_size_range_by_year` | Scar size (4/4): eight size ranges / Tamaño de cicatriz (4/4): ocho rangos de tamaño |
| 4.8 | `Visualize-Collections-Fire` | Visual review before publication / Revisión visual antes de publicar |

Run them in order: 4.2 and 4.3 use the annual product of 4.1, and 4.4 → 4.7 form one chain. / Ejecutar en orden: 4.2 y 4.3 usan el producto anual de 4.1, y 4.4 → 4.7 son una cadena.

The 4.5 notebook is saved here with its original name, with outputs cleared and no credentials. / El notebook 4.5 va aquí con su nombre original, sin salidas ni credenciales.
