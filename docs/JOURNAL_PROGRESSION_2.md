## J11 — Conditions d'emploi, secteurs économiques et initiation au Big Data

**Projet :** GeoMobility360 AI  
**Date :** 01 décembre 2026 
**Thématique :** Socioeconomic Intelligence, Data Engineering & Big Data

### Travaux

- Exploration des tableaux INSEE ACT2A, ACT2B, ACT3 et ACT4.
- Introduction de l'architecture Bronze/Silver/Gold.
- Mesure de la volumétrie des fichiers Parquet avec DuckDB.
- Analyse des conditions d'emploi selon le sexe et l'âge.
- Calcul des proportions de CDI et titulaires, autres contrats et non-salariés.
- Analyse du temps complet et du temps partiel.
- Croisement des PCS avec les cinq grands secteurs économiques.
- Préparation des indicateurs communaux et des visualisations Plotly.
- Harmonisation des arrondissements parisiens.


### Tâches

- Correspondance des modalités EMPFORM et EMP_ACTIVITY.
- Complétude des données et absence de doubles comptes.
- Cohérence des populations de référence.
- Disponibilité des contrats détaillés dans les sources complémentaires.
- Sauvegarde et relecture des tables analytiques.

### Preuves

- `notebooks/J11_conditions_emploi_secteurs_bigdata.ipynb`
- `data/interim/emploi/ACT2B_communes_2023.parquet`
- `data/processed/J11_indicateurs_communaux_2023.parquet`
- `reports/figures/J11_heatmap_PCS_secteurs.html`
- `reports/figures/J11_carte_temps_partiel.html`

---

## J12 — Scolarisation et disparités éducatives territoriales

**Projet :** GeoMobility360 AI  
**Date :** 6 décembre 2026  
**Thématique :** Education Analytics, GeoAnalytics & Big Data

### Travaux

- Extraction des données INSEE FOR1 avec DuckDB/SQL.
- Adaptation du pipeline en raison de l'absence de la variable STUD.
- Jointure FOR1/POP1 par commune, sexe et âge.
- Harmonisation des arrondissements parisiens et regroupement des 30 ans ou plus.
- Calcul des taux de scolarisation et de non-scolarisation selon sept classes d'âge.
- Comparaisons communales, départementales et femmes-hommes.
- Préparation de cartes choroplèthes et de heatmaps interactives Plotly.
- Analyse des relations entre scolarisation, activité, emploi et chômage des 18–24 ans.
- Mesure de la volumétrie, de la mémoire et des performances DuckDB.

### Tâches

- Cohérence des effectifs et des dénominateurs.
- Comparaison des taux avec les références INSEE.
- Interprétation des corrélations territoriales.
- Sauvegarde et relecture des fichiers produits.

### Preuves

- `notebooks/J12_scolarisation_age_sexe.ipynb`
- `data/interim/education/J12_jointure_FOR1_POP1_2023.parquet`
- `data/processed/J12_indicateurs_scolarisation_2023.parquet`
- `data/processed/J12_education_emploi_18_24_2023.parquet`
- `reports/figures/J12_carte_18_24.html`
- `reports/figures/J12_correlation_education_emploi.html`

---

## J12 — Parquet et optimisation du stockage Big Data

**Travaux :**
- Conversion des données CNAM 2024 en fichiers Parquet avec compression ZSTD.
- Organisation des données selon une architecture Bronze / Silver / Gold.
- Contrôle de l'intégrité des observations, des types et des valeurs manquantes.
- Analyse des métadonnées et des groupes de lignes Parquet.
- Comparaison des tailles de stockage et des performances SQL entre CSV et Parquet.
- Création de visualisations interactives Plotly pour mesurer les gains techniques.

**Résultat vérifié :**
- Nombre d'observations traitées : 579 600.
- Taille CSV initiale : 94 Mio.
- Taille Parquet Bronze : 3,5 Mio.
- Taille Parquet Silver : 3,56 Mio.
- Taux de réduction du stockage : 96,29%.
- Facteur d'accélération SQL : 26,99.

**Tâches validées :**
- Conservation intégrale des observations après conversion.
- Cohérence des schémas et des valeurs manquantes.
- Reproductibilité des benchmarks.
- Optimisation future du partitionnement pluriannuel.

**Preuve :**
- `notebooks/J12_parquet_optimisation_bigdata.ipynb`
- `data/bigdata/bronze/cnam_raw_2024.parquet`
- `data/bigdata/silver/cnam_clean_2024.parquet`
- `outputs/tables/j12_controle_integrite.csv`
- `outputs/tables/j12_benchmark_csv_parquet.csv`
- `outputs/figures/j12_compression_stockage.html`
- `outputs/figures/j12_benchmark_performances.html`
