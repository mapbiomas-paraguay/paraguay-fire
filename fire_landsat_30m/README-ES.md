# MapBiomas Fuego Paraguay · Landsat 30 m

[English](README.md) · **Español**

Mapeo de áreas quemadas de Paraguay con imágenes Landsat (30 m), producido dentro de la **Red MapBiomas Fuego**. Metodología desarrollada por el [Instituto de Pesquisa Ambiental da Amazônia – IPAM](https://ipam.org.br/pt/); ver el [Documento de Bases Teóricas del Algoritmo (ATBD)](https://paraguay.mapbiomas.org/metodo-mapbiomas-fogo/) de MapBiomas Fuego.

## Colecciones

| Colección | Carpeta | Estado | Contenido |
|---|---|---|---|
| Colección 1 | [`collection_01/`](collection_01/) | Publicada | Notebook de clasificación, algoritmos de la Red, scripts de postclasificación y subproductos, material de capacitación (PDF). Se conserva tal como se publicó. |
| Colección 2 (1985–2025) | [`collection_02/`](collection_02/) | Scripts de producción documentados | Flujo completo en 6 fases (preclasificación → publicación), 23 scripts GEE, trazabilidad en [`SOURCES.md`](collection_02/SOURCES.md) y diagramas editables. |

```mermaid
flowchart LR
    P1["01 Preclasificación"] --> P2["02 Clasificación<br/>(DNN · Colab)"] --> P3["03 Postclasificación"] --> P4["04 Subproductos"] --> P6["06 Publicación<br/>(equipo Brasil)"]
    P3 --> P5["05 Estadísticas"]
    P5 -. revisión .-> P2
```

## Equipo

**Equipo de Fuego de MapBiomas Paraguay** (Tekolab y Hendata), según [paraguay.mapbiomas.org](https://paraguay.mapbiomas.org/conoce-mapbiomas/#equipes):

| Nombre | Rol | Institución |
|---|---|---|
| Génesis Ruiz | Coordinadora del equipo de Fuego | Tekolab |
| Karim Aguilera | Punto focal de Fuego · Colección 2 | Tekolab |
| Marcelo Pérez | Equipo de Fuego | Tekolab |
| Carolina Álvarez | Equipo de Fuego | Tekolab |
| María Paz Benitez | Equipo de Fuego | — |
| Luis Amarilla | Equipo de Fuego | Tekolab |

**Coordinación de MapBiomas Paraguay:** Edder Ortiz (coordinador técnico, Guyra Paraguay) · Fernando Palacios (coordinador general, WWF Paraguay).

**Metodología (Red MapBiomas Fuego, IPAM):** Vera Arruda · Wallace Silva.

## Contacto

- Metodología y algoritmos de la Red: <vera.arruda@ipam.org.br> · <wallace.silva@ipam.org.br>
- Este repositorio (estructura, documentación, consultas): Claudia Palacios, gestión de repositorios y documentación técnica, MapBiomas Paraguay · <cpalacios01@gmail.com>
- Publicación en el repositorio de la Red MapBiomas: Camilo Benítez, punto focal ante la Red, Guyra Paraguay
