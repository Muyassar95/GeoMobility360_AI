## J11 — Conditions d'emploi, secteurs économiques et initiation au Big Data

**Projet :** GeoMobility360 AI\
**Date :** 01 décembre 2026\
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

### Tâches effectuées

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

## J13 — Niveaux de diplôme, disparités éducatives et Big Data

**Projet :** GeoMobility360 AI  
**Date :** 8 décembre 2026 
**Thématique :** Education Analytics, GeoAnalytics & Big Data

### Travaux

- Exploration des données INSEE FOR2 — Recensement 2023.
- Extraction SQL des données franciliennes avec DuckDB.
- Conservation des sept niveaux de diplôme et des onze classes d'âge originales.
- Harmonisation des arrondissements parisiens.
- Segmentation par sexe et groupe d'âge : 15–24, 25–54, 55–64 et 65 ans ou plus.
- Construction des dix indicateurs communaux de formation.
- Comparaisons communales et départementales.
- Analyse des relations entre diplômes, emploi, chômage et PCS.
- Préparation de graphiques, heatmaps et cartes interactives Plotly.
- Introduction du partitionnement Parquet par année et département.
- Benchmark des performances de lecture avec DuckDB.

### Tâches effectuées

- Correspondance des modalités EDUC et AGE.
- Cohérence des effectifs avec les totaux FOR2.
- Absence de doubles comptes et jointures géographiques.
- Équivalence des données classiques et partitionnées.
- Sauvegarde et relecture des fichiers produits.

### Preuves

- `notebooks/J13_diplomes_formation_bigdata.ipynb`
- `sql/J13_extraction_FOR2.sql`
- `data/interim/education/FOR2_partitionne/`
- `data/processed/J13_indicateurs_diplomes_2023.parquet`
- `data/processed/J13_benchmark_parquet.parquet`
- `reports/figures/J13_correlation_formation_emploi.html`
- `reports/figures/J13_carte_part_superieur_pct.html`

---

## J14 — Ménages, familles et Big Data multifichier

**Projet :** GeoMobility360 AI  
**Date :** 14 décembre 2026  
**Thématique :** Socioeconomic Intelligence, GeoAnalytics & Data Engineering

### Travaux

- Exploration des tableaux INSEE MEN4, MEN5, MEN6 et FAM1.
- Suppression du paramétrage interactif dans Jupyter.
- Identification des modalités à partir des références nationales INSEE.
- Harmonisation des arrondissements parisiens.
- Analyse de la taille et de la composition des ménages.
- Analyse de la monoparentalité, des familles recomposées et du nombre d'enfants.
- Construction de 30 variables analytiques communales.
- Analyse multidimensionnelle avec l'emploi, les PCS et les diplômes.
- Création de treemaps, sunbursts, heatmaps et cartes interactives.
- Adaptation de la cartographie pour éviter la dépendance à WebGL.
- Lecture multifichier Parquet et benchmark Pandas/DuckDB.


### Tâches validées

- Identification automatique des profils statistiques.
- Complétude des modalités et absence de doubles comptes.
- Équivalence des données partitionnées et originales.
- Sauvegarde et relecture des fichiers produits.

### Preuves

- `notebooks/J14_menages_familles_bigdata.ipynb`
- `data/interim/menages_familles/J14_configuration.json`
- `data/processed/J14_indicateurs_menages_familles_2023.parquet`
- `data/processed/J14_base_menages_familles.gpkg`
- `reports/figures/J14_sunburst_familles.html`

---

## J15 — Revenus, pauvreté et disparités socio-économiques

**Projet :** GeoMobility360 AI\
**Date :** 20 décembre 2026\
**Thématique :** Socioeconomic Intelligence & Feature Engineering

### Travaux

- Acquisition et nettoyage des données INSEE Filosofi 2 de 2023.
- Analyse des niveaux de vie médians et des taux de pauvreté.
- Création d'indicateurs économiques relatifs à la région.
- Introduction des fonctions SQL de classement avec DuckDB.
- Segmentation des communes par quartiles.
- Analyse des corrélations statistiques.
- Cartographie interactive avec Plotly.
- Introduction à la mesure des performances Pandas et DuckDB.

### Résultats vérifiés

- Communes géographiques : 1266
- Communes fiscales : 1266
- Jointures réussies : 1266 communes
- Niveaux de vie disponibles : 1252
- Taux de pauvreté disponibles : 543
- Corrélation de Pearson : -0.805
- Corrélation de Spearman : -0.833

### Tâches validées

- Compatibilité des millésimes géographiques.
- Traitement des données soumises au secret statistique.
- Cohérence des indicateurs économiques.
- Rapprochement avec les données d'emploi et de chômage.
- Sauvegarde et relecture des fichiers produits.

### Preuves

- notebooks/J15_revenus_pauvrete.ipynb
- data/processed/J15_indicateurs_revenus_pauvrete_2023.parquet
- data/processed/J15_audit_geographique.csv
- reports/figures/J15_niveau_vie_median.html
- reports/figures/J15_taux_pauvrete.html
- reports/figures/J15_ecart_pauvrete.html

---

## J16 — Nationalité, immigration et analyse démographique territoriale

**Date :** 21 décembre 2026  
**Statut :** Validé  
**Source :** INSEE — Recensement de la population 2023 (NAT1, IMG1/IMG2)  
**Technologies :** Python, Pandas, DuckDB, SQL, GeoPandas, Plotly, Parquet.

### Travaux réalisés
- Traitement des données détaillées de nationalité et d'immigration à l'échelle communale en Île-de-France.
- Construction des effectifs et proportions de personnes françaises, étrangères, immigrées et non immigrées.
- Conservation des dimensions détaillées par âge et des dimensions d'origine pour les analyses futures.
- Développement de requêtes SQL pour les comparaisons départementales.
- Réalisation de cartographies interactives avec Plotly.
- Structuration des données en couches Bronze, Silver et Gold.

### Contrôles qualité
- Vérification des codes INSEE et des dénominateurs.
- Contrôle des doublons, des totaux et des valeurs manquantes.
- Distinction entre nationalité et situation quant à l'immigration.
- Vérification de la cohérence géographique des jointures.

### Limites méthodologiques
Les données proviennent du recensement et comportent des incertitudes statistiques. Les catégories « étrangère » et « immigrée » ne sont pas équivalentes. 

### Livrables
- `notebooks/J16_nationalite_immigration.ipynb`
- `data/interim/J16_NAT1_IDF_detail_2023.parquet`
- `data/interim/J16_IMG_IDF_detail_2023.parquet`
- `data/processed/J16_indicateurs_nationalite_immigration_2023.parquet`
- `reports/figures/J16_part_etrangers.html`
- `reports/figures/J16_part_immigres.html`

---

## J17 — Migrations résidentielles et flux territoriaux

**Projet :** GeoMobility360 AI\
**Date :** 26 décembre 2026\
**Thématique :** Residential Mobility Intelligence

### Travaux

- Acquisition des flux migratoires résidentiels INSEE 2023.
- Harmonisation des identifiants géographiques.
- Reconstitution de la commune de Paris.
- Construction d'une table origine-destination.
- Calcul des entrées, sorties et soldes résidentiels internes.
- Développement de requêtes SQL paramétrées.
- Construction d'une matrice départementale 8 × 8.
- Visualisation interactive des flux résidentiels.

### Résultats vérifiés

- Communes étudiées : 1266.
- Relations origine-destination : 34003.
- Personnes ayant changé de commune dans la région : 501 373.
- Total des entrées : 501 373.
- Total des sorties : 501 373.
- Solde régional interne : 0.

### Limites méthodologiques

L'analyse porte sur les échanges entre communes distinctes
d'Île-de-France. Les échanges avec les autres régions et
l'étranger sont exclus du bilan principal.

Les faibles effectifs doivent être interprétés avec précaution.

### Preuves

- notebooks/J17_migrations_residentielles.ipynb
- data/processed/J17_flux_od_idf_2023.parquet
- data/processed/J17_bilan_communes_idf_2023.parquet
- reports/figures/J17_matrice_departements.html

---

## J18 — Logement, habitat et dynamiques résidentielles

**Date :** 27 décembre 2026  
**Source :** INSEE — RP2023, tableaux détaillés du logement  
**Géographie :** Communes d'Île-de-France, géographie 2026  
**Technologies :** Python, Pandas, DuckDB, SQL, GeoPandas, Plotly, Parquet.

### Travaux réalisés

- Extraction et exploration des tableaux détaillés du logement avec DuckDB.
- Analyse des catégories de logements : résidences principales, résidences secondaires, logements occasionnels et logements vacants.
- Identification des modalités `OCS` et des périodes de construction `BUILD_END`.
- Traitement des sous-totaux pour éviter le double comptage.
- Construction des indicateurs de vacance sur le parc construit avant 2021.
- Analyse des maisons, appartements, statuts d'occupation et nombres de pièces.
- Conservation des données détaillées d'ancienneté résidentielle, de construction et d'équipement.
- Construction d'une table Gold communale.
- Analyses territoriales SQL et cartographie interactive.
- Croisement exploratoire entre logement et mobilité résidentielle du J17.

### Contrôles qualité

- Unicité des codes INSEE communaux.
- Vérification des modalités et des dénominateurs.
- Identification des valeurs manquantes.
- Contrôle des taux compris entre 0 et 100 %.
- Vérification des jointures géographiques.

### Limites méthodologiques

Les indicateurs de vacance calculés à partir de `BUILD_END = Y_LT2021` concernent les logements construits avant 2021, et non nécessairement l'ensemble du parc de logements 2023.

Les indicateurs de typologie et de statut d'occupation portent sur les résidences principales selon les champs disponibles dans les tableaux détaillés.

Les indicateurs des différents champs ne doivent pas être comparés sans précaution.

### Livrables

- `notebooks/J18_logement_habitat.ipynb`
- `data/processed/J18_indicateurs_logement_2023.parquet`
- `data/processed/J18_habitat_mobilite_2023.parquet`
- `reports/figures/J18_vacance_avant_2021.html`
- `reports/figures/J18_maisons.html`
- `reports/figures/J18_appartements.html`

### Résultats

- Communes étudiées : 1266
- Résidences principales disponibles (Ile-de-France) : 5 358 835
- Taux de vacance — parc avant 2021 (Ile-de-France) : 7.09%
- Cartes produites : 3

---

## J19 — Detailed Socio-Professional Intelligence

**Date :** 28 décembre 2026 
**Source :** INSEE — Recensement de la population 2023  
**Géographie :** Communes d'Île-de-France  
**Technologies :** Python, Pandas, DuckDB, SQL, GeoPandas, Plotly, Parquet  

### Objectifs

Développer une analyse territoriale des professions et catégories socioprofessionnelles (PCS), en combinant les groupes agrégés et les catégories professionnelles détaillées.

### Travaux réalisés

- Extraction des données PCS issues du recensement INSEE 2023.
- Analyse des huit grands groupes socioprofessionnels.
- Identification des 29 catégories professionnelles détaillées.
- Rattachement des 29 catégories aux six groupes professionnels correspondants.
- Calcul des parts des huit groupes parmi la population de 15 ans ou plus.
- Calcul des parts de chaque PCS détaillée au sein de son groupe parent.
- Calcul des parts des PCS détaillées parmi les actifs occupés résidents.
- Analyse des catégories par sexe.
- Contrôles de couverture et signalement des faibles effectifs.
- Pivot des catégories professionnelles en colonnes.
- Construction d'une table communale de 59 colonnes : code INSEE, 29 effectifs et 29 proportions.
- Analyse territoriale SQL avec DuckDB.
- Production de cartes communales interactives avec Plotly.
- Export des tables analytiques au format Parquet.

### Méthodologie

Deux champs statistiques sont conservés séparément :

**POP6 :** population de 15 ans ou plus, répartie entre huit groupes socioprofessionnels.

**NAV3 :** actifs occupés résidant dans la commune, répartis en 29 catégories professionnelles regroupées dans six groupes.

Les proportions des catégories détaillées utilisent comme dénominateur l'effectif des actifs occupés du groupe correspondant.

Les groupes 7 (retraités) et 9 (autres personnes sans activité professionnelle) ne sont pas subdivisés dans le référentiel des 29 catégories professionnelles.

Les observations incomplètes ou de faible effectif sont identifiées afin de limiter les interprétations abusives.

### Livrables principaux

- Notebook J19 consacré aux PCS détaillées.
- Table des huit groupes PCS.
- Table longue des 29 catégories professionnelles.
- Table pivotée communale de 59 colonnes.
- Référentiel des codes et libellés PCS.
- Table analytique des PCS par sexe.
- Cartes interactives de spécialisation socioprofessionnelle.

