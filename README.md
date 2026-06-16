# Toulouse Accessibilite CNIG PMR

Exemple de preparation de donnees Open Data de Toulouse Metropole pour une base PostgreSQL/PostGIS inspiree du modele CNIG Accessibilite PMR.

Le depot contient les couches du diagnostic accessibilite 2014 de Toulouse Metropole, telechargees depuis l'API OpenDataSoft, au format GeoJSON et CSV, avec un mapping indicatif vers les tables CNIG.

## Donnees incluses

Les donnees sont rangees dans `data/toulouse_accessibilite/`.

| Couche | Table CNIG ciblee | Geometrie |
|---|---|---|
| `vo_acc_stationnement_adapte` | `Stationnement_PMR` | Point |
| `vo_acc_ressauts` | `Noeud`, `Obstacle` | Point |
| `vo_acc_qualite_revetement` | `Troncon_Cheminement`, `Circulation` | Point |
| `vo_acc_retrecissement` | `Obstacle`, `Troncon_Cheminement` | Point |
| `vo_acc_droite_niveau_accessibilite` | `Troncon_Cheminement` | MultiLineString |
| `vo_acc_gauche_niveau_accessibilite` | `Troncon_Cheminement` | MultiLineString |
| `vo_acc_escalier` | `Escalier`, `Obstacle` | Point |
| `vo_acc_dispositif_information` | `Noeud`, `Traversee`, `Entree` | Point |

Chaque dossier de couche contient :

- un fichier `.geojson` en EPSG:4326 ;
- un fichier `.csv` ;
- un `metadata.json` avec source, champs, geometrie et tables ciblees.

## Structure

```text
.
├── data/
│   └── toulouse_accessibilite/
│       ├── README_mapping.md
│       ├── download_summary.json
│       └── vo_acc_*/
│           ├── metadata.json
│           ├── *.csv
│           └── *.geojson
├── docs/
│   └── publication_github.md
├── scripts/
│   ├── download_toulouse_accessibilite.py
│   └── import_with_ogr2ogr.ps1
├── sql/
│   ├── 00_create_extensions_and_schemas.sql
│   ├── 01_create_cnig_minimal_schema.sql
│   ├── 02_mapping_from_staging.sql
│   └── README_sql.md
├── .gitignore
├── LICENSE
└── README.md
```

## Reproduire le telechargement

```powershell
python scripts/download_toulouse_accessibilite.py
```

Le script telecharge les exports OpenDataSoft et regenere `data/toulouse_accessibilite/`.

## Import PostGIS

Preparer la base :

```bash
psql -d pmr_toulouse -f sql/00_create_extensions_and_schemas.sql
psql -d pmr_toulouse -f sql/01_create_cnig_minimal_schema.sql
```

Importer les GeoJSON en tables de staging avec `ogr2ogr` :

```powershell
.\scripts\import_with_ogr2ogr.ps1 -DbName pmr_toulouse -DbUser postgres
```

Puis executer le mapping vers les tables CNIG minimales :

```bash
psql -d pmr_toulouse -f sql/02_mapping_from_staging.sql
```

## Sources et licence des donnees

Les donnees source proviennent du portail Open Data de Toulouse Metropole, via l'API OpenDataSoft.

La licence indiquee par les fiches data.gouv des jeux "Diagnostic accessibilite 2014 Toulouse Metropole" est Licence Ouverte v2.0 (Etalab). Le code de ce depot est distribue sous licence MIT.

## Avertissement

Ce depot est un exemple pedagogique. Le modele SQL fourni est volontairement minimal pour faciliter l'import et l'exploration. Pour une mise en production, il faut l'adapter au schema CNIG complet, aux contraintes metier, aux nomenclatures officielles et aux controles qualite attendus.
