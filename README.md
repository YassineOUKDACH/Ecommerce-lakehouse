# Lakehouse e-commerce sur Databricks

Pipeline data de bout en bout : ingestion, nettoyage, indicateurs, machine learning et dashboard.

## Architecture

    Fichiers JSON/CSV → Bronze → Silver → Gold → ML → Dashboard
                └──────── orchestré par un Databricks Job ────────┘

## Notebooks

| Notebook | Rôle |
|---|---|
| `00_simulateur` | Simule l'arrivée de nouvelles commandes (JSON) |
| `01_setup` | Crée le schéma, le volume et les données de référence |
| `02_bronze` | Ingestion incrémentale avec Auto Loader (streaming) |
| `03_silver` | Typage, dédoublonnage, quarantaine des lignes invalides |
| `04_gold` | Table de faits enrichie et indicateurs métier |
| `05_ml` | Segmentation clients (K-Means) suivie avec MLflow |

## Technologies

Databricks Free Edition · Delta Lake · Unity Catalog · Auto Loader · PySpark · SQL · MLflow · scikit-learn · Databricks Jobs · AI/BI Dashboards

## Lancer le projet

1. Exécuter `01_setup` une fois.
2. Lancer le Job `bronze → silver → gold → ml → dashboard`.
3. Exécuter `00_simulateur` pour faire arriver de nouvelles données.