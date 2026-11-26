# 🛒 Lakehouse e-commerce sur Databricks

Projet data de bout en bout sur **Databricks Free Edition** : ingestion incrémentale, nettoyage, indicateurs métier, segmentation clients par machine learning et dashboard, le tout orchestré automatiquement par un Job.

![Dashboard des ventes](images/dashboard.png)

---

## 🏗️ Architecture

```
Fichiers JSON / CSV  (volume raw)
        │
        ▼
┌──────────────── Job Databricks : pipeline_ecommerce ────────────────┐
│                                                                     │
│  BRONZE  ──►  SILVER  ──►  GOLD  ──►  ML  ──►  DASHBOARD            │
│  Auto Loader  nettoyage    KPI       K-Means   rafraîchissement     │
│  (streaming)  quarantaine  jointures + MLflow  + e-mail             │
│                                                                     │
└──────────── déclenché à l'arrivée d'un nouveau fichier ─────────────┘
```

Architecture **médaillon** :
- **Bronze** : copie brute et fidèle des sources, avec traçabilité (date d'ingestion, fichier d'origine).
- **Silver** : données typées, dédoublonnées et validées. Les lignes invalides sont mises en quarantaine.
- **Gold** : tables métier prêtes pour la BI et le ML.

---

## 📁 Structure du dépôt

```
Ecommerce-lakehouse/
├── README.md
├── 01_setup.ipynb                      # Schéma, volume, données de référence + générateur de commandes
├── 02_bronze.ipynb                     # Ingestion incrémentale (Auto Loader)
├── 03_silver.ipynb                     # Nettoyage, typage, quarantaine
├── 04_gold.ipynb                       # Table de faits et indicateurs métier
├── 05_ml.ipynb                         # Segmentation clients (K-Means + MLflow)
├── resources/
│   └── pipeline_ecommerce.job.yml      # Définition du Job (orchestration)
├── dashboards/
│   └── Ventes e-commerce.lvdash.json   # Définition du dashboard
└── images/
    └── dashboard.png                   # Capture du dashboard
```

---

## Notebooks

| Notebook | Rôle | Tables produites |
|---|---|---|
| `01_setup` | Crée le schéma `ecommerce`, le volume `raw`, les fichiers clients et produits (CSV). Contient le **générateur de commandes** (JSON) qui simule l'arrivée de nouvelles données | — |
| `02_bronze` | Ingestion **incrémentale** des commandes avec **Auto Loader** (seuls les nouveaux fichiers sont traités, grâce au checkpoint). Clients et produits en batch | `bronze_orders`, `bronze_customers`, `bronze_products` |
| `03_silver` | Typage, suppression des doublons, validation des règles métier. Les lignes rejetées sont conservées avec leur motif | `silver_orders`, `silver_orders_rejected`, `silver_customers`, `silver_products` |
| `04_gold` | Jointures (modèle en étoile) et agrégations : ventes par jour, par catégorie, par ville, statistiques par client | `gold_fact_orders`, `gold_daily_sales`, `gold_sales_by_category`, `gold_sales_by_city`, `gold_customer_stats` |
| `05_ml` | Segmentation des clients avec **K-Means**, choix du nombre de segments par score silhouette, suivi des essais et du modèle avec **MLflow** | `gold_customer_segments` |

---

## Qualité des données (couche silver)

| Problème détecté | Traitement |
|---|---|
| Types incorrects (tout en texte) | Conversion en nombres et dates |
| Commandes en double | Dédoublonnage sur `order_id` |
| Client manquant | Rejet → `silver_orders_rejected` (`client_manquant`) |
| Quantité ≤ 0 | Rejet → `silver_orders_rejected` (`quantite_invalide`) |

Contrôle de réconciliation : `lignes valides + lignes rejetées = lignes après dédoublonnage`.

---

## 🤖 Segmentation clients (ML)

Variables utilisées : nombre de commandes, nombre d'annulations, dépense totale, panier moyen, nombre de catégories, jours depuis la dernière commande.

Les segments sont nommés automatiquement à partir de leur profil :

| Segment | Profil |
|---|---|
| **Premium** | Panier moyen le plus élevé |
| **Annulent souvent** | Taux d'annulation le plus élevé |
| **Petits paniers** | Panier moyen le plus bas |
| **Standard** | Comportement moyen |
| **Inactifs** | Dernière commande il y a plus de 14 jours (si présent) |

---

## ⚙️ Orchestration

Le Job `pipeline_ecommerce` (défini dans `resources/pipeline_ecommerce.job.yml`) enchaîne :

```
bronze → silver → gold → ml → dashboard
```

- **Déclencheur** : arrivée d'un nouveau fichier dans `/Volumes/workspace/ecommerce/raw/orders/`.
- **Dépendances** : chaque tâche ne démarre que si la précédente a réussi.
- **Dashboard** : rafraîchi en fin de pipeline, avec envoi d'une capture par e-mail.

---

## 📊 Dashboard

Le dashboard `Ventes e-commerce` (défini dans `dashboards/`) présente :
- les indicateurs clés : chiffre d'affaires, nombre de commandes, panier moyen ;
- l'évolution du chiffre d'affaires par jour ;
- la répartition par catégorie et par ville ;
- le détail par produit ;
- la répartition des clients par segment et leur dépense moyenne.

---

## 🚀 Lancer le projet

1. Cloner ce dépôt dans Databricks (**Workspace → Create → Git folder**).
2. Exécuter `01_setup` une fois, pour créer le schéma, le volume et les premières données.
3. Créer le Job à partir de `resources/pipeline_ecommerce.job.yml` (ou manuellement : 5 tâches enchaînées).
4. Importer le dashboard depuis `dashboards/Ventes e-commerce.lvdash.json`.
5. Relancer la cellule du **générateur de commandes** dans `01_setup` pour faire arriver de nouvelles données : le Job se déclenche et met tout à jour.

---

## 🛠️ Technologies

**Databricks Free Edition** · **Delta Lake** · **Unity Catalog** · **Auto Loader** · **PySpark** · **SQL** · **MLflow** · **scikit-learn** · **Databricks Jobs** · **AI/BI Dashboards** · **Git folders**

---

## 📝 Remarques

- Les données sont **simulées** (clients, produits et commandes générés aléatoirement), avec des erreurs volontaires pour illustrer le nettoyage.
- Dans la Free Edition, le calcul serverless impose un streaming en **micro-batch** (`trigger(availableNow=True)`) plutôt qu'en continu.