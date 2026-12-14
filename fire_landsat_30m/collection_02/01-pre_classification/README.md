# 01 · Pre-classification / Preclasificación

| Step / Paso | File / Archivo | EN | ES |
|---|---|---|---|
| 1.1 | *(assets)* | Regions `projects/mapbiomas-paraguay/assets/FIRE/AUXILIARY_DATA/regiones_fuego_paraguay_v1` and 30 km grid `projects/ee-hendatamapbiomasfire/assets/cuadricula_30km_py`. | Regiones de clasificación y cuadrícula de apoyo de 30 km. |
| 1.2 | `investigate-scenes` | Find Landsat scenes to exclude (clouds, artifacts). | Identificar escenas Landsat a excluir. |
| 1.3 | `blockList-paraguai` | List of excluded scene IDs, loaded by the mosaic scripts. | Lista de ID de escenas excluidas. |
| 1.4 | `Toolkit_samples_collection` | Review the minNBR mosaic and export it to Cloud Storage. | Revisar el mosaico minNBR y exportarlo a Cloud Storage. |
| 1.5 | `Toolkit_samples_collection` | Rescue Col1 samples, re-export to Col2 and collect new samples. | Recuperar muestras Col1, reexportarlas a Col2 y colectar nuevas. |
| 2.2 | `Toolkit_samples_collection` | Review classifications and adjust samples (see [02-classification](../02-classification/)). | Revisar clasificaciones y ajustar muestras. |

`Toolkit_samples_collection` and `investigate-scenes` are Network tools that cover several countries: choose **Paraguay** in the interface. / Son herramientas de la Red para varios países: elegir **Paraguay** en la interfaz.
