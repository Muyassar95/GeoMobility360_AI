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

### Résultats vérifiés

- Nombre de communes intégrées : 1266.
- Cohérence des indicateurs : Oui.
- Architecture Bronze/Silver/Gold : Oui.

### À valider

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

### À valider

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

