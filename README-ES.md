# paraguay-fire

[English](README.md) · **Español**

Scripts y documentación oficiales de **MapBiomas Fuego Paraguay**: mapeo anual de áreas quemadas de Paraguay con imágenes Landsat, producido dentro de la Red MapBiomas Fuego.

## Mapa del repositorio

```
paraguay-fire/
├── README.md · README-ES.md
└── fire_landsat_30m/                 ← mapeo de áreas quemadas Landsat 30 m
    ├── README.md · README-ES.md      ← colecciones, equipo y contactos
    ├── collection_01/                ← Colección 1 (publicada, sin cambios)
    └── collection_02/                ← Colección 2 (1985–2025)
        ├── README.md · README-ES.md  ← guía de ejecución paso a paso
        ├── SOURCES.md                ← paso → archivo → origen en GEE
        ├── 01-pre_classification/ … 06-publication/
        └── docs/diagrams/            ← diagramas editables (.drawio)
```

Empezá por acá: **[Guía de ejecución de la Colección 2](fire_landsat_30m/collection_02/README-ES.md)**.

## Convenciones

- Una carpeta por sensor y resolución (`fire_landsat_30m/`) y una por colección (`collection_NN/`); las carpetas de pasos empiezan con `01-`, `02-`…
- `README.md` (inglés) y `README-ES.md` (español) en la raíz y en cada colección.
- Los scripts de Google Earth Engine conservan el nombre que tienen en el Code Editor (sin extensión). Su origen queda en `SOURCES.md`.
- Los algoritmos compartidos de la Red se enlazan, no se copian (ver [`mapbiomas/brazil-fire`](https://github.com/mapbiomas/brazil-fire)).
- Sin credenciales, claves de cuentas de servicio ni datos pesados: los assets se referencian por su ruta en GEE.
- Un release por entrega (ej. `fire-c2-v1`).

## Créditos

Metodología: Red MapBiomas Fuego, [IPAM](https://ipam.org.br/pt/). Producción: equipo de Fuego de MapBiomas Paraguay (Tekolab y Hendata). Coordinación: Guyra Paraguay y WWF Paraguay. Equipo y contactos en [`fire_landsat_30m/README-ES.md`](fire_landsat_30m/README-ES.md).

Más sobre MapBiomas Paraguay: <https://paraguay.mapbiomas.org>
