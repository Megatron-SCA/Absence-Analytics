<div align="center">

# Absence Analytics — Projet BI & Data Mining

**Analyse décisionnelle de l'absentéisme et segmentation des profils collaborateurs (ETL, OLAP & K-Means).**

![SQL Server](https://img.shields.io/badge/SQL%20Server-SSMS-CC2927?logo=microsoftsqlserver&logoColor=white)
![Talend](https://img.shields.io/badge/ETL-Talend%20Open%20Studio-FF6D70)
![SSAS](https://img.shields.io/badge/OLAP-SSAS%20Multidimensional-5C2D91?logo=visualstudio&logoColor=white)
![Weka](https://img.shields.io/badge/Data%20Mining-Weka%20%2F%20K--Means-00599C)
![Power BI](https://img.shields.io/badge/BI-Power%20BI-F2C811?logo=powerbi&logoColor=black)

<img src="assets/synthese-direction-generale.png" alt="Tableau de bord Power BI Absence Analytics" width="850">

</div>

Projet académique de **Business Intelligence & Data Mining** permettant de centraliser les demandes d'absence d'une entreprise (`AbsenceDB`), de les transformer vers un entrepôt en étoile R-OLAP (`AbsenceDWH`), de segmenter les employés en 3 profils de risque via **K-Means**, puis d'exposer les KPI dans un **cube SSAS** et un tableau de bord interactif **Power BI**.

> **Note :** les données utilisées dans ce dépôt sont simulées à des fins pédagogiques et académiques.

---

## Table des matières

- [Architecture du projet](#architecture-du-projet)
- [Structure du dépôt](#structure-du-dépôt)
- [Prérequis](#prérequis)
- [Installation et exécution (pas à pas)](#installation-et-exécution-pas-à-pas)
  - [1. Bases de données SQL Server (SSMS)](#1-bases-de-données-sql-server-ssms)
  - [2. Pipeline ETL (Talend Open Studio)](#2-pipeline-etl-talend-open-studio)
  - [3. Data Mining (Weka / K-Means)](#3-data-mining-weka--k-means)
  - [4. Cube OLAP (Visual Studio / SSAS)](#4-cube-olap-visual-studio--ssas)
  - [5. Tableau de bord (Power BI)](#5-tableau-de-bord-power-bi)
- [Dépannage (Troubleshooting)](#dépannage-troubleshooting)

---

## Architecture du projet

```mermaid
flowchart LR
    SRC[("AbsenceDB\n(SQL Server OLTP)")]
    ETL["Talend Open Studio\n(PROJET_ABSENCEDB_2)"]
    DWH[("AbsenceDWH\n(Schéma en étoile)")]
    DM["Weka / K-Means\n(K = 3)"]
    CUBE["SSAS Multidimensional\n(Project_BI_Absence)"]
    PBI["Power BI Desktop\n(projet_BI_new.pbix)"]

    SRC --> ETL --> DWH
    DWH --> DM --> ETL
    DWH --> CUBE --> PBI
    DWH --> PBI
```

---

## Structure du dépôt

```text
Projet_BI/
├── assets/                                                      # Captures d'écran du tableau de bord (noms normalisés)
│   ├── data-source-view.png
│   ├── synthese-direction-generale.png
│   ├── analyse-financiere-capacite.png
│   ├── analyse-absence-motif-employe.png
│   ├── data-mining-kmeans.png
│   ├── dynamique-temporelle-mdx.png
│   └── olap-clusters-kmeans.png
├── datamining/
│   ├── elbow_curve.png                                          # Courbe du coude (choix de K = 3)
│   ├── features_kmeans.csv                                      # Jeu de données extrait pour le clustering
│   └── Ref_Clusters_KMeans_final.csv                            # Référentiel des clusters généré par K-Means
├── etl/
│   └── PROJET_ABSENCEDB_2/                                      # Projet Talend Open Studio
│       └── process/                                             # Jobs (dimensions, faits, jLoad_Cluster_KMeans)
├── powerbi/
│   └── projet_BI_new.pbix                                       # Rapport Power BI Desktop
├── report/
│   ├── Rapport de Projet — Absence Analytics (BI & Data Mining).pdf
│   └── *.png                                                    # Captures des pages du tableau de bord
├── sql/
│   ├── AbsenceDB.sql                                            # Script de création et données OLTP
│   └── AbsenceDWH.sql                                           # Script de création du Data Warehouse
├── ssas/
│   └── Project_BI_Absence/
│       └── Project_BI_Absence.slnx                              # Solution Visual Studio / SSAS
└── .gitignore                                                   # Exclusions (.mdf, .ldf, .bak, bin/, obj/, .vs/, Talend, SSAS)
```

---

## Prérequis

- **SQL Server** (Developer ou Express) + **SQL Server Management Studio (SSMS)**
- **Talend Open Studio for Data Integration** (compatible avec le projet `PROJET_ABSENCEDB_2`)
- **Weka** (ou Python avec `scikit-learn` / `pandas`) pour l'exploration K-Means
- **Visual Studio** avec l'extension **Microsoft Analysis Services Projects** + instance **SSAS Multidimensional**
- **Power BI Desktop**

---

## Installation et exécution (pas à pas)

### 1. Bases de données SQL Server (SSMS)

1. Ouvrez **SSMS** et connectez-vous à votre instance SQL Server locale.
2. Exécutez d'abord le script [`sql/AbsenceDB.sql`](sql/AbsenceDB.sql) pour créer la base OLTP `AbsenceDB` et ses données.
3. Exécutez ensuite [`sql/AbsenceDWH.sql`](sql/AbsenceDWH.sql) pour créer l'entrepôt en étoile `AbsenceDWH`.

### 2. Pipeline ETL (Talend Open Studio)

1. Importez le projet Talend situé dans [`etl/PROJET_ABSENCEDB_2/`](etl/PROJET_ABSENCEDB_2/).
2. **Adaptez les connexions SQL Server** (hôte, port, base, identifiants) dans les métadonnées / composants du projet vers votre instance locale.
3. Dans le job **`jLoad_Cluster_KMeans`**, mettez à jour le chemin local du fichier CSV d'entrée vers votre copie locale de [`datamining/Ref_Clusters_KMeans_final.csv`](datamining/Ref_Clusters_KMeans_final.csv) (le job pointe par défaut vers un chemin local absolu).
4. Exécutez les jobs dans l'ordre strict (les dimensions avant les faits) :
   1. `job_dim_categorie` (`AbsenceDB.Categorie` → `Dim_Categorie`)
   2. `job_dim_temps` (génération calendaire → `Dim_Temps`)
   3. `jLoad_Cluster_KMeans` (`../../datamining/Ref_Clusters_KMeans_final.csv` → `Employe_Cluster_KMeans`)
   4. `job_dim_employe` (`Employee` + `Employe_Cluster_KMeans` → `Dim_Employe`)
   5. `job_fait_absence` (lookups sur les 3 dimensions → `Fait_Absence`)
   6. `jLoad_Fait_Presence_Theorique` (capacité ouvrée `est_ouvre = 1` → `Fait_Presence_Theorique`)

### 3. Data Mining (Weka / K-Means)

Les résultats du clustering (`K = 3`) sont déjà fournis dans [`datamining/`](datamining/) :
- [`datamining/features_kmeans.csv`](datamining/features_kmeans.csv) : variables extraites par employé
- [`datamining/Ref_Clusters_KMeans_final.csv`](datamining/Ref_Clusters_KMeans_final.csv) : affectation des clusters
- [`datamining/elbow_curve.png`](datamining/elbow_curve.png) : justification du nombre de clusters

### 4. Cube OLAP (Visual Studio / SSAS)

1. Ouvrez la solution [`ssas/Project_BI_Absence/Project_BI_Absence.slnx`](ssas/Project_BI_Absence/Project_BI_Absence.slnx) dans **Visual Studio**.
2. Adaptez la **Source de données (Data Source)** pour pointer vers votre instance SQL Server contenant `AbsenceDWH`.
3. Dans les propriétés du projet, adaptez le **Target Server** vers votre instance **SSAS Multidimensional** locale.
4. Lancez **Deploy** puis **Process** sur le cube.

### 5. Tableau de bord (Power BI)

1. Ouvrez [`powerbi/projet_BI_new.pbix`](powerbi/projet_BI_new.pbix) dans **Power BI Desktop**.
2. Allez dans **Transformer les données → Paramètres de la source de données** et mettez à jour le serveur SQL Server / SSAS vers votre instance locale.
3. Cliquez sur **Actualiser** pour charger les données.

---

## Dépannage (Troubleshooting)

| Problème | Cause fréquente | Solution |
| :--- | :--- | :--- |
| Échec de `jLoad_Cluster_KMeans` dans Talend | Chemin absolu local vers `Ref_Clusters_KMeans_final.csv` | Remplacer le chemin dans le composant `tFileInputDelimited` par le chemin local de `datamining/Ref_Clusters_KMeans_final.csv` |
| Erreur de connexion SQL Server dans Talend / SSAS | Nom d'instance ou mode d'authentification différent | Vérifier le nom du serveur (`localhost` ou `.\SQLEXPRESS`), le port TCP 1433 et les droits d'accès |
| Échec du déploiement SSAS | `Target Server` incorrect ou service SSAS arrêté | Vérifier que le service `SQL Server Analysis Services` est démarré en mode **Multidimensional** et mettre à jour `Target Server` |
| Données non actualisées dans Power BI | Ancien nom de serveur conservé dans le `.pbix` | Mettre à jour la source dans *Paramètres de la source de données* puis cliquer sur *Actualiser* |
