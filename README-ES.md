# paraguay-fire

[English](README.md) · **Español**

Scripts y documentación oficiales de **MapBiomas Fuego Paraguay**: mapeo anual de áreas quemadas de Paraguay con imágenes Landsat, producido dentro de la Red MapBiomas Fuego.

## Mapa del repositorio

```
paraguay-fire/
├── README.md · README-ES.md
└── fire_landsat_30m/                 ← mapeo de áreas quemadas Landsat 30 m
    ├── README.md · README-ES.md      ← colecciones, equipo y contactos
    ├── collection_01/                ← Colección 1 
    └── collection_02/                ← Colección 2
        ├── README.md · README-ES.md  ← guía de ejecución paso a paso
        ├── SOURCES.md                ← pasos, archivos, origen en GEE
        ├── 01-pre_classification/ … 06-publication/
        └── docs/diagrams/            ← diagramas: flujo, assets, mapa del repo, publicación y roles
```

Empezá por acá: **[Guía de ejecución de la Colección 2](fire_landsat_30m/collection_02/README-ES.md)**.

## Convenciones

- Una carpeta por sensor y resolución (`fire_landsat_30m/`) y una por colección (`collection_NN/`); las carpetas de pasos empiezan con `01-`, `02-`…
- `README.md` (inglés) y `README-ES.md` (español) en la raíz y en cada colección.
- Los scripts de Google Earth Engine conservan el nombre que tienen en el Code Editor (sin extensión). Su origen queda en `SOURCES.md`.
- Los algoritmos compartidos de la Red se enlazan, no se copian (ver [`mapbiomas/brazil-fire`](https://github.com/mapbiomas/brazil-fire)).
- Sin credenciales, claves de cuentas de servicio ni datos pesados: los assets se referencian por su ruta en GEE.
- Un release por entrega (ej. `fire-c2-v1`).

## Equipo

**Equipo de Fuego de MapBiomas Paraguay** (Tekolab y Hendata), según [paraguay.mapbiomas.org](https://paraguay.mapbiomas.org/conoce-mapbiomas/#equipes):

| Nombre | Rol | Institución | Correo |
|---|---|---|---|
| Atahualpa Ayala | Coordinador Interinstitucional | Hendata/Tekolab | <ayala@hendata.info> |
| Génesis Ruiz | Coordinadora del equipo de Fuego | Hendata | <gruiz@hendata.info> |
| Marcelo Pérez | Equipo de Fuego | Hendata | <mperez@hendata.info> |
| Karim Aguilera | Equipo de Fuego | Hendata | <kaguilera@hendata.info> |
| Carolina Álvarez | Equipo de Fuego | Hendata | <calvarez@hendata.info> |
| María Paz Benitez | Equipo de Fuego | Tekolab | <mpbenitez@hendata.info> |

**Coordinación de MapBiomas Paraguay:** Edder Ortiz (coordinador técnico, Guyra Paraguay, <edder.ortiz@guyra.org.py>) · Fernando Palacios (coordinador general, WWF Paraguay, <fpalacios@wwf.org.py>).

## Contacto

- Este repositorio (estructura, documentación, consultas): Claudia Palacios, gestión de repositorios y documentación técnica, MapBiomas Paraguay · <cpalacios01@gmail.com>

Más sobre MapBiomas Paraguay: <https://paraguay.mapbiomas.org>
