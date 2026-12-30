[🇫🇷 Version française](README.fr.md) | 🇬🇧 English version

---

# 🌍 geo_data

> *Geographic data and the tools to download, extract and normalize it: administrative boundaries from INSEE, geoBoundaries and GeoNames, exported as GeoJSON zones.*

![Python](https://img.shields.io/badge/Python-3.14+-3776AB?logo=python&logoColor=white)

## 💡 Concept

Downloads and normalizes administrative boundary data (INSEE, geoBoundaries, GeoNames) into
GeoChallenge-Tracker's zone GeoJSON contract.

---

## 🧱 Tech stack

- **Language**: Python 3.14+
- **Package manager**: uv
- **Downloads**: httpx
- **Geometry**: shapely
- **Tests**: pytest, pytest-cov

---

## 🏗️ Architecture

The pipeline runs in three steps, each one writing its files for the next:

```
scripts/
├── download_geoboundaries.py   # Boundary archives, into data/geoboundaries/
├── download_geonames.py        # GeoNames exports, into data/geonames/
└── normalize/
    ├── common/                 # Generic normalization, into data/normalized/
    └── gctracker/              # Export for GeoChallenge-Tracker, into data/gctracker_export/
```

France and Italy are configured today (`scripts/normalize/common/countries/`). See [scripts/README.md](scripts/README.md) for the detail of each step and [scripts/docs/CONTRACT.md](scripts/docs/CONTRACT.md) for the output schema.

---

## 🚀 Getting started

**Prerequisites:** Python 3.14+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/MarvinLeRouge/geo_data.git && cd geo_data
uv sync
```

The source data is not in the repository. Italy needs the fewest files: download the ADM2 and ADM3 archives from [geoBoundaries](https://www.geoboundaries.org/countryDownloads.html) and place them here:

```
data/geoboundaries/ITA/geoBoundaries-ITA-ADM2-all.zip
data/geoboundaries/ITA/geoBoundaries-ITA-ADM3-all.zip
```

Then run the normalization and the export:

```bash
uv run python -m normalize.common.pipeline IT
uv run python -m normalize.gctracker.export_contract IT
```

The zones are written to `data/gctracker_export/IT/`.

France (`FR`) needs the ADM1 and ADM2 archives in `data/geoboundaries/FRA/`, and the INSEE files `v_region_2026.csv` and `v_departement_2026.csv` in `data/insee/`, from the [official geographic code](https://www.insee.fr/fr/information/2560452).

`uv run scripts/download_geoboundaries.py` downloads the archives of every country, about 9 GB. Add `--dry-run` to list them first.

---

## 🧪 Testing

```bash
uv run pytest
```

Some tests read the real French and Italian source files: without them, 6 of the 94 tests fail.

---

## 🗺️ Roadmap

See [docs/roadmap.md](docs/roadmap.md) for the completed tasks. No further task is planned for now.

---

## 📚 Documentation

- [Product context](docs/product-context.md)
- [Pipeline scripts](scripts/README.md)
- [Output contract](scripts/docs/CONTRACT.md)
- [Data sources by country and level](scripts/docs/SOURCES.md)
- [Credits and data licenses](CREDITS.md)
