🇫🇷 Version française | [🇬🇧 English version](README.md)

---

# 🌍 geo_data

> *Données géographiques et outils pour les télécharger, les extraire et les normaliser : découpages administratifs de l'INSEE, de geoBoundaries et de GeoNames, exportés en zones GeoJSON.*

![Python](https://img.shields.io/badge/Python-3.14+-3776AB?logo=python&logoColor=white)

## 💡 Concept

Télécharge et normalise les données de découpage administratif (INSEE, geoBoundaries, GeoNames)
au format GeoJSON attendu par GeoChallenge-Tracker.

---

## 🧱 Stack technique

- **Langage** : Python 3.14+
- **Gestionnaire de paquets** : uv
- **Téléchargements** : httpx
- **Géométrie** : shapely
- **Tests** : pytest, pytest-cov

---

## 🏗️ Architecture

Le pipeline comporte trois étapes, chacune écrivant ses fichiers pour la suivante :

```
scripts/
├── download_geoboundaries.py   # Archives des découpages, vers data/geoboundaries/
├── download_geonames.py        # Exports GeoNames, vers data/geonames/
└── normalize/
    ├── common/                 # Normalisation générique, vers data/normalized/
    └── gctracker/              # Export pour GeoChallenge-Tracker, vers data/gctracker_export/
```

La France et l'Italie sont configurées à ce jour (`scripts/normalize/common/countries/`). Voir [scripts/README.md](scripts/README.md) pour le détail de chaque étape et [scripts/docs/CONTRACT.md](scripts/docs/CONTRACT.md) pour le schéma de sortie.

---

## 🚀 Démarrage

**Prérequis :** Python 3.14+ et [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/MarvinLeRouge/geo_data.git && cd geo_data
uv sync
```

Les données sources ne sont pas dans le dépôt. L'Italie est le pays qui demande le moins de fichiers : télécharger les archives ADM2 et ADM3 depuis [geoBoundaries](https://www.geoboundaries.org/countryDownloads.html) et les placer ici :

```
data/geoboundaries/ITA/geoBoundaries-ITA-ADM2-all.zip
data/geoboundaries/ITA/geoBoundaries-ITA-ADM3-all.zip
```

Lancer ensuite la normalisation et l'export :

```bash
uv run python -m normalize.common.pipeline IT
uv run python -m normalize.gctracker.export_contract IT
```

Les zones sont écrites dans `data/gctracker_export/IT/`.

La France (`FR`) demande les archives ADM1 et ADM2 dans `data/geoboundaries/FRA/`, et les fichiers INSEE `v_region_2026.csv` et `v_departement_2026.csv` dans `data/insee/`, issus du [code officiel géographique](https://www.insee.fr/fr/information/2560452).

`uv run scripts/download_geoboundaries.py` télécharge les archives de tous les pays, environ 9 Go. Ajouter `--dry-run` pour les lister d'abord.

---

## 🧪 Tests

```bash
uv run pytest
```

Certains tests lisent les vrais fichiers sources de la France et de l'Italie : sans eux, 6 des 94 tests échouent.

---

## 🗺️ Feuille de route

Voir [docs/roadmap.fr.md](docs/roadmap.fr.md) pour les tâches terminées. Aucune autre tâche n'est prévue pour l'instant.

---

## 📚 Documentation

- [Contexte produit](docs/product-context.fr.md)
- [Scripts du pipeline](scripts/README.md) (en anglais)
- [Contrat de sortie](scripts/docs/CONTRACT.md) (en anglais)
- [Sources de données par pays et par niveau](scripts/docs/SOURCES.md) (en anglais)
- [Crédits et licences des données](CREDITS.md) (en anglais)
