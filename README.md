# paraguay-fire

**English** · [Español](README-ES.md)

Official scripts and documentation of **MapBiomas Fire Paraguay**: annual burned-area mapping of Paraguay with Landsat imagery, produced within the MapBiomas Fire Network.

## Repository map

```
paraguay-fire/
├── README.md · README-ES.md
└── fire_landsat_30m/                 ← Landsat 30 m burned-area mapping
    ├── README.md · README-ES.md      ← collections, team and contacts
    ├── collection_01/                ← Collection 1
    └── collection_02/                ← Collection 2
        ├── README.md · README-ES.md  ← step-by-step execution guide
        ├── SOURCES.md                ← steps, files and GEE origin
        ├── 01-pre_classification/ … 06-publication/
        └── docs/diagrams/            ← workflow, assets, repo map, publication and roles
```

Start here: **[Collection 2 execution guide](fire_landsat_30m/collection_02/README.md)**.

## Conventions

- One folder per sensor and resolution (`fire_landsat_30m/`) and one per collection (`collection_NN/`); step folders start with `01-`, `02-`…
- `README.md` (English) and `README-ES.md` (Spanish) at the root and in each collection.
- Google Earth Engine scripts keep the name they have in the GEE Code Editor (no extension). Their source is recorded in `SOURCES.md`.
- Shared Network algorithms are linked, not copied (see [`mapbiomas/brazil-fire`](https://github.com/mapbiomas/brazil-fire)).
- No credentials, service-account keys or heavy data in the repository: assets are referenced by their GEE path.
- One release per delivery (e.g. `fire-c2-v1`).

## Team

**MapBiomas Paraguay Fire team** (Tekolab and Hendata), according to [paraguay.mapbiomas.org](https://paraguay.mapbiomas.org/conoce-mapbiomas/#equipes):

| Name | Role | Institution | Email |
|---|---|---|---|
| Atahualpa Ayala | Coordinador Interinstitucional | Hendata/Tekolab | <ayala@hendata.info> |
| Génesis Ruiz | Coordinadora del equipo de Fuego | Hendata | <gruiz@hendata.info> |
| Marcelo Pérez | Equipo de Fuego | Hendata | <mperez@hendata.info> |
| Karim Aguilera | Equipo de Fuego | Hendata | <kaguilera@hendata.info> |
| Carolina Álvarez | Equipo de Fuego | Hendata | <calvarez@hendata.info> |
| María Paz Benitez | Equipo de Fuego | Tekolab | <mpbenitez@hendata.info> |


**MapBiomas Paraguay coordination:** Edder Ortiz (technical coordinator, Guyra Paraguay, <edder.ortiz@guyra.org.py>) · Fernando Palacios (general coordinator, WWF Paraguay, <fpalacios@wwf.org.py>).


## Contact

- This repository (structure, documentation, issues): Claudia Palacios, repository management and technical documentation, MapBiomas Paraguay · <cpalacios01@gmail.com>

More about MapBiomas Paraguay: <https://paraguay.mapbiomas.org>
