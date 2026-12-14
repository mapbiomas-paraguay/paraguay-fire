# 02 · Classification / Clasificación

| Step / Paso | Resource / Recurso | EN | ES |
|---|---|---|---|
| 2.1 | [`mapbiomas_fire_classification_v1_paraguai.ipynb`](https://colab.research.google.com/drive/1K9GEm8GjhRQutB0OpHx22kLks0zPvJuC) | Colab notebook: libraries and authentication, DNN training per region, prediction with *opening/closing* filters and export to GEE. | Notebook de Colab: librerías y autenticación, entrenamiento DNN por región, predicción con filtros *opening/closing* y exportación a GEE. |
| 2.2 | [`../01-pre_classification/Toolkit_samples_collection`](../01-pre_classification/Toolkit_samples_collection) | Review results and, if needed, adjust samples and retrain. | Revisar resultados y, si hace falta, ajustar muestras y reentrenar. |

**Parameters / Parámetros (2.1):** country, collection, sample version per region, trained model, years to classify. / País, colección, versión de muestras por región, modelo entrenado, años a clasificar.

**Shared algorithms / Algoritmos compartidos:** the notebook does not contain Paraguay-specific classification code. It runs the Network algorithms published in [`mapbiomas/brazil-fire`](https://github.com/mapbiomas/brazil-fire) (`network/`) with `country = 'paraguay'`. They are linked, not copied, as in the Brazil repository. / El notebook ejecuta los algoritmos de la Red con `country = 'paraguay'`; se enlazan, no se copian.

> **Notebook file / Archivo del notebook:** the clean copy (no outputs, no credentials) is saved in this folder with its original name. Before every commit, clear the outputs in Colab (*Edit → Clear all outputs*) and make sure there are no tokens or service-account keys. / La copia limpia (sin salidas ni credenciales) va en esta carpeta con su nombre original. Antes de cada commit, borrar salidas en Colab y verificar que no haya tokens ni claves.
