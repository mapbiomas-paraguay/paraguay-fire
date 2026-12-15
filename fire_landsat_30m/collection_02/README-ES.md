# MapBiomas Fuego Paraguay · Colección 2 (1985–2025)

[English](README.md) · **Español**

Scripts y guía de ejecución usados para producir la **Colección 2 de áreas quemadas de Paraguay** (Landsat, 30 m, serie anual 1985–2025) dentro de la Red MapBiomas Fuego.

La clasificación usa una red neuronal profunda (DNN) entrenada por región con muestras de área quemada y no quemada sobre mosaicos Landsat de mínimo NBR. La metodología y los algoritmos compartidos son de la Red MapBiomas Fuego (IPAM, Brasil); este repositorio documenta cómo se aplicaron a Paraguay y en qué orden.

> **Importante:** los scripts de esta carpeta son copias exactas de producción. No se renombraron ni se modificaron. La trazabilidad de cada archivo (paso, ruta de origen en GEE y huella SHA-256) está en [SOURCES.md](SOURCES.md).

---

## 1. Flujo de trabajo

```mermaid
flowchart LR
    subgraph P1["01 · Preclasificación (GEE)"]
        A1["1.1 Regiones y<br/>cuadrícula 30 km"] --> A2["1.2 investigate-scenes"]
        A2 --> A3["1.3 blockList-paraguai"]
        A3 --> A4["1.4 Mosaico minNBR<br/>→ Cloud Storage"]
        A4 --> A5["1.5 Muestras Col1 → Col2<br/>+ muestras nuevas"]
    end
    subgraph P2["02 · Clasificación (Colab)"]
        B1["2.1 Notebook DNN<br/>entrenar · predecir · exportar"] --> B2["2.2 Revisión en el Toolkit"]
    end
    subgraph P3["03 · Postclasificación (GEE)"]
        C1["3.1 Versión final por<br/>región y año, sin máscaras"] --> C2["3.2 Máscaras LULC<br/>y fecha de píxel"]
    end
    subgraph P4["04 · Subproductos"]
        D1["4.1 Anual y mensual"] --> D2["4.2 Frecuencia y acumulado"] --> D3["4.3 Año del último fuego"]
        D3 --> D4["4.4 Rásteres binarios"] --> D5["4.5 Vectorización (Colab)"] --> D6["4.6 ID y superficie"] --> D7["4.7 Rangos de tamaño"] --> D8["4.8 Visualización"]
    end
    subgraph P5["05 · Estadísticas (CSV)"]
        E1["5.1–5.3 FireCCI · GABAM · MODIS"]
        E2["5.4 MapBiomas por región y versión"]
    end
    subgraph P6["06 · Publicación (equipo Brasil)"]
        F1["6.1 Copia a mapbiomas-public"]
    end
    A5 --> B1
    B2 -- "ajustar muestras y repetir" --> A5
    B2 --> C1
    E2 -. "acompaña la revisión" .-> B2
    C2 --> D1
    D8 --> F1
    C2 --> E2
```

El mismo flujo, con responsables y assets, está en los diagramas editables de [`docs/diagrams/`](docs/diagrams/) (abrir con [diagrams.net](https://app.diagrams.net/)).

## 2. Requisitos

| Necesitás | Para qué |
|---|---|
| Cuenta de Google Earth Engine con acceso de lectura a `users/mapbiomasworkspace1/mapbiomas-fire` | Abrir y ejecutar los scripts tal como están en producción (se pide al equipo de Fuego). |
| Permiso de escritura en `projects/mapbiomas-paraguay` | Guardar muestras, clasificaciones y subproductos. |
| Bucket de Google Cloud Storage de la Red | Pasos 1.4 (mosaicos) y 2.1 (lectura del notebook). |
| Google Colab | Pasos 2.1 (clasificación DNN) y 4.5 (vectorización). |
| Google Drive | Exportaciones de los pasos 4.4 y 5.x (CSV). |

## 3. Paso a paso

| Paso | Script | Qué hace | Qué hay que parametrizar |
|---|---|---|---|
| 1.1 | *(assets)* | Regiones de procesamiento y cuadrícula de 30 km como apoyo visual para muestrear y validar. | — |
| 1.2 | [`investigate-scenes`](01-pre_classification/investigate-scenes) | Identifica escenas Landsat a excluir. | Clic en *Run* y elegir: país Paraguay, año, sensor Landsat. |
| 1.3 | [`blockList-paraguai`](01-pre_classification/blockList-paraguai) | Registra los ID de escenas excluidas de los mosaicos. | Agregar los ID que salen del paso 1.2. |
| 1.4 | [`Toolkit_samples_collection`](01-pre_classification/Toolkit_samples_collection) | Revisa el mosaico final y lo exporta a Cloud Storage. | País, región, año, mosaico minNBR, exportación a Cloud Storage. |
| 1.5 | [`Toolkit_samples_collection`](01-pre_classification/Toolkit_samples_collection) | Recupera muestras de la Col1 (*Rescue Samples*), las reexporta a la carpeta de la Col2 y colecta muestras nuevas. | País, región, año, carpeta de origen Col1, destino Col2, versión de muestras. Al final del código se agrega la cuadrícula como apoyo. |
| 2.1 | [`mapbiomas_fire_classification_v1_paraguai.ipynb`](https://colab.research.google.com/drive/1K9GEm8GjhRQutB0OpHx22kLks0zPvJuC) (Colab) | En un solo notebook: librerías y autenticación; entrenamiento del modelo DNN; predicción, filtros *opening/closing* y exportación a GEE. | País, colección, versión de muestras por región, modelo entrenado, años a clasificar. |
| 2.2 | [`Toolkit_samples_collection`](01-pre_classification/Toolkit_samples_collection) | Revisa resultados; si hace falta se ajustan muestras y se repite el entrenamiento. | País, región, año y versión de clasificación (al final del código). |
| 3.1 | [`1-final_classifications_no_masks`](03-post_classification/1-final_classifications_no_masks) | Consolida las versiones finales de cada región y año en una sola versión sin máscaras. | País, número de colección, año, versión final por región y año. |
| 3.2 | [`2-export_masks_lulc_and_pixel_date`](03-post_classification/2-export_masks_lulc_and_pixel_date) | Aplica máscaras de uso y cobertura y filtros; genera la colección final con máscaras. | País, colección, rutas de entrada y salida, LULC Col3, regiones, clases de máscara (25 área sin vegetación, 33 cuerpo de agua). |
| 4.1 | [`1_burned_area_products_monthly_annual_coverage`](04-subproducts/1_burned_area_products_monthly_annual_coverage) | Área quemada anual y mensual, y sus cruces con cobertura. | País, colección, LULC Col3. Verificar rutas de entrada y salida. |
| 4.2 | [`2_burned_area_frequency_accumulated_coverage`](04-subproducts/2_burned_area_frequency_accumulated_coverage) | Frecuencia y área quemada acumulada, con cruces con cobertura. | País, colección, área quemada anual, LULC Col3. |
| 4.3 | [`3_year_last_fire`](04-subproducts/3_year_last_fire) | Año de la última ocurrencia de fuego. | País, colección, área quemada anual. |
| 4.4 | [`4-export_vectorization_annual_burned`](04-subproducts/4-export_vectorization_annual_burned) | Exporta rásteres binarios anuales para vectorizar. | País, colección, área quemada anual, carpeta de Drive. |
| 4.5 | [`Col1_Fire_4.2-subproduct_export_vectorization_annual_burned.ipynb`](https://colab.research.google.com/drive/17IGlEKKtAC8mD_3iGiWTAHjc7_IUigAz?usp=sharing) (Colab) | Vectoriza las cicatrices, asigna ID y las envía a GEE (Colab). | País, colección, años. |
| 4.6 | [`5-export_annual_burned_id_and_size_by_year`](04-subproducts/5-export_annual_burned_id_and_size_by_year) | Imágenes multibanda de ID y superficie de cicatriz (ha). | País, colección, rango de años, cicatrices vectorizadas. Verificar rutas de salida. |
| 4.7 | [`6-export_scar_size_range_by_year`](04-subproducts/6-export_scar_size_range_by_year) | Clasifica las cicatrices en ocho rangos de tamaño. | País, colección, superficie de cicatriz, rangos. Verificar ruta de salida. |
| 4.8 | [`Visualize-Collections-Fire`](04-subproducts/Visualize-Collections-Fire) | Visualiza y revisa los subproductos antes de publicar. | País, colección, período, rutas de productos, visualización. |
| 5.1 | [`toDrive-area-annual-FireCCI`](05-statistics/reference_products/toDrive-area-annual-FireCCI) | Superficies anuales de FireCCI. | País, límite, regiones, período, carpeta de exportación. |
| 5.2 | [`toDrive-area-annual-GABAM`](05-statistics/reference_products/toDrive-area-annual-GABAM) | Superficies anuales de GABAM. | Ídem. |
| 5.3 | [`toDrive-area-annual-MCD64A1`](05-statistics/reference_products/toDrive-area-annual-MCD64A1) | Superficies anuales de MODIS MCD64A1. | Ídem. |
| 5.4 | [`toDrive-area-annual-mapbiomas-fuego-paraguay`](05-statistics/reference_products/toDrive-area-annual-mapbiomas-fuego-paraguay) | Compara superficies de MapBiomas por región y versión (validación de clasificaciones preliminares y comparación Col2 vs Col1). | País, versión, años, asset de clasificación. |
| 5.x | [`05-statistics/subproducts/`](05-statistics/subproducts/) | Estadísticas de los subproductos C2 por clase de cobertura, mes, frecuencia, último fuego y tamaño de cicatriz. | Rango de años y rutas de subproductos. |
| 6.1 | [`1-toAsset-Public`](06-publication/1-toAsset-Public) | Copia los subproductos a `mapbiomas-public` y habilita lectura pública. **Lo ejecuta el equipo de Brasil.** | `COUNTRY`, `COLLECTION`, `VERSION`, productos en `rasters_names`. |

> Las estadísticas comparativas (paso 5) acompañan la revisión de clasificaciones (paso 2.2). Los GeoTIFF y enlaces de descarga los genera el equipo de Brasil.

## 4. Estructura de la carpeta

```
collection_02/
├── README.md · README-ES.md     ← esta guía
├── SOURCES.md                   ← paso → archivo → ruta GEE → SHA-256
├── 01-pre_classification/       ← pasos 1.2 a 1.5 (y 2.2)
├── 02-classification/           ← paso 2.1 (notebook de Colab)
├── 03-post_classification/      ← pasos 3.1 y 3.2
├── 04-subproducts/              ← pasos 4.1 a 4.8
├── 05-statistics/
│   ├── reference_products/      ← pasos 5.1 a 5.4
│   └── subproducts/             ← estadísticas de los subproductos C2
├── 06-publication/              ← paso 6.1 (equipo Brasil)
└── docs/diagrams/               ← diagramas editables (.drawio)
```

## 5. Cómo reutilizar este flujo

1. Pedí acceso de lectura al repositorio GEE de la Red y de escritura a `projects/mapbiomas-paraguay`.
2. Abrí cada script desde el enlace de [SOURCES.md](SOURCES.md) (versión viva) o copiá el archivo de esta carpeta en un script nuevo de tu repositorio GEE.
3. Seguí la tabla del punto 3 en orden. Cada script trae al inicio un bloque «¿Qué debo modificar?» con los parámetros.
4. Para una colección nueva, copiá esta carpeta como `collection_03/`, actualizá los scripts y regenerá `SOURCES.md`. No modifiques `collection_01/` ni `collection_02/` una vez publicadas.

## 6. Créditos

- **Metodología y algoritmos:** Red MapBiomas Fuego, Instituto de Pesquisa Ambiental da Amazônia (IPAM): Wallace Silva y Vera Arruda.
- **Producción Colección 2 Paraguay:** equipo de Fuego de MapBiomas Paraguay. Punto focal: Marcelo Pérez. Guía de ejecución: Karim Aguilera.
- **Organización del repositorio y documentación:** Claudia Palacios.

Equipo completo y contactos en [`fire_landsat_30m/README-ES.md`](../README-ES.md).
