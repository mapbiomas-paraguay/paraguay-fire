# MapBiomas Fire Paraguay · Landsat 30 m

**English** · [Español](README-ES.md)

Burned-area mapping of Paraguay with Landsat imagery (30 m), produced within the **MapBiomas Fire Network**. Methodology developed by the [Amazon Environmental Research Institute – IPAM](https://ipam.org.br/pt/); see the MapBiomas Fire [Algorithm Theoretical Basis Document (ATBD)](https://paraguay.mapbiomas.org/metodo-mapbiomas-fogo/).

## Collections

| Collection | Folder | Status | Contents |
|---|---|---|---|
| Collection 1 | [`collection_01/`](collection_01/) | Published | Classification notebook, Network classification algorithms, post-classification and sub-product scripts, training material (PDF). Kept as published. |
| Collection 2 (1985–2025) | [`collection_02/`](collection_02/) | Production scripts documented | Full workflow in 6 phases (pre-classification → publication), 23 GEE scripts, traceability in [`SOURCES.md`](collection_02/SOURCES.md) and editable diagrams. |

```mermaid
flowchart LR
    P1["01 Pre-classification"] --> P2["02 Classification<br/>(DNN · Colab)"] --> P3["03 Post-classification"] --> P4["04 Sub-products"] --> P6["06 Publication<br/>(Brazil team)"]
    P3 --> P5["05 Statistics"]
    P5 -. review .-> P2
```

## Team

**MapBiomas Paraguay Fire team** (Tekolab and Hendata), according to [paraguay.mapbiomas.org](https://paraguay.mapbiomas.org/conoce-mapbiomas/#equipes):

| Name | Role | Institution |
|---|---|---|
| Génesis Ruiz | Fire team coordinator | Tekolab |
| Karim Aguilera | Fire focal point · Collection 2 | Tekolab |
| Marcelo Pérez | Fire team | Tekolab |
| Carolina Álvarez | Fire team | Tekolab |
| María Paz Benitez | Fire team | — |
| Luis Amarilla | Fire team | Tekolab |

**MapBiomas Paraguay coordination:** Edder Ortiz (technical coordinator, Guyra Paraguay) · Fernando Palacios (general coordinator, WWF Paraguay).

**Methodology (MapBiomas Fire Network, IPAM):** Vera Arruda · Wallace Silva.

## Contact

- Methodology and Network algorithms: <vera.arruda@ipam.org.br> · <wallace.silva@ipam.org.br>
- This repository (structure, documentation, issues): Claudia Palacios, repository management and technical documentation, MapBiomas Paraguay · <cpalacios01@gmail.com>
- Publication in the MapBiomas Network repository: Camilo Benítez, Network focal point, Guyra Paraguay
