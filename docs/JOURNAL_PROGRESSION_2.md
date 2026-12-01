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

### Prochaine étape — J12

Intégration des données de scolarisation par âge et sexe, optimisation des requêtes DuckDB et approfondissement de l'architecture Big Data.
