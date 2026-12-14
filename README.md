# paraguay-fire

**English** · [Español](README-ES.md)

Official scripts and documentation of **MapBiomas Fire Paraguay**: annual burned-area mapping of Paraguay with Landsat imagery, produced within the MapBiomas Fire Network.

## Repository map

```
paraguay-fire/
├── README.md · README-ES.md
└── fire_landsat_30m/                 ← Landsat 30 m burned-area mapping
    ├── README.md · README-ES.md      ← collections, team and contacts
    ├── collection_01/                ← Collection 1 (published, unchanged)
    └── collection_02/                ← Collection 2 (1985–2025)
        ├── README.md · README-ES.md  ← step-by-step execution guide
        ├── SOURCES.md                ← step → file → GEE origin
        ├── 01-pre_classification/ … 06-publication/
        └── docs/diagrams/            ← editable diagrams (.drawio)
```

Start here: **[Collection 2 execution guide](fire_landsat_30m/collection_02/README.md)**.

## Conventions

- One folder per sensor and resolution (`fire_landsat_30m/`) and one per collection (`collection_NN/`); step folders start with `01-`, `02-`…
- `README.md` (English) and `README-ES.md` (Spanish) at the root and in each collection.
- Google Earth Engine scripts keep the name they have in the GEE Code Editor (no extension). Their source is recorded in `SOURCES.md`.
- Shared Network algorithms are linked, not copied (see [`mapbiomas/brazil-fire`](https://github.com/mapbiomas/brazil-fire)).
- No credentials, service-account keys or heavy data in the repository: assets are referenced by their GEE path.
- One release per delivery (e.g. `fire-c2-v1`).

## Credits

Methodology: MapBiomas Fire Network, [IPAM](https://ipam.org.br/pt/). Production: MapBiomas Paraguay Fire team (Tekolab and Hendata). Coordination: Guyra Paraguay and WWF Paraguay. Team and contacts in [`fire_landsat_30m/README.md`](fire_landsat_30m/README.md).

More about MapBiomas Paraguay: <https://paraguay.mapbiomas.org>
