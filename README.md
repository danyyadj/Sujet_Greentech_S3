# Projet Greentech – Power BI

Projet du semestre 3 du BUT Science des Données réalisé pour Enedis.

## Présentation du projet

Le projet Greentech étudie la performance énergétique des logements neufs et existants en Auvergne-Rhône-Alpes (AURA) et en Provence-Alpes-Côte d’Azur (PACA). 
L’analyse s’appuie sur les diagnostics de performance énergétique (DPE) publiés par l’ADEME.

**Le logement performant est-il le même selon le climat/ l'altitude de son territoire ?**

Pour répondre à cette question, le rapport Power BI compare les logements selon leur zone climatique et leur classe d’altitude. 
Il permet d’explorer leurs caractéristiques, leur consommation d’énergie et leurs coûts estimés.

## Objectifs du projet

- Comparer la répartition des classes DPE en AURA et en PACA, notamment la part des logements performants (A et B) et celle des passoires énergétiques (F et G).
- Comparer les consommations d’énergie et les coûts estimés selon la zone climatique et l’altitude.
- Identifier les caractéristiques les plus fréquentes parmi les logements classés A ou B, comme la période de construction, la qualité de l’isolation et l’énergie principale de chauffage.
- Présenter les résultats dans un rapport interactif avec des filtres par région, département, commune et type de logement.

## Contenu du dépôt

- **Rapport interactif** — [PBI_REPORTING_PACAAURA.pbix](PBI_REPORTING_PACAAURA.pbix)
- **Données sources** — [dossier Sources](Sources)
  - `dpePACA-AURAexistant.csv` — DPE des logements existants
  - `dpePACA-AURAneuf.csv` — DPE des logements neufs
  - `Logement.zip` — archive des données détaillées sur les logements
  - `v_commune_2026.csv` — référentiel des communes
- **Documentation technique** — [Fiche technique Power BI](Fiche_technique_PowerBI_DPE.docx)
- **Documentation fonctionnelle** — [Fiche fonctionnelle Power BI](Fiche_fonctionnelle_PowerBI_DPE.docx)
- **Maquette du rapport (Canva)** : https://canva.link/49p8e0qd5zf8kqw
- **Vidéo de démonstration (YouTube)** : https://youtu.be/J5dCcqz5DZY


## Outils utilisés

- **Power BI Desktop et Power Query** pour préparer les données et créer le rapport interactif
- **Excel** pour consulter et contrôler les fichiers sources
- **GitHub et Git LFS** pour partager le rapport, les données sources et la documentation
- **Canva** pour créer la maquette du rapport avant de le construire dans Power BI
- **CapCut** pour monter la vidéo de démonstration et y ajouter les sous-titres
- **IA générative** pour la voix off de la vidéo et l'animation dessinée de l'introduction

## Auteurs

Projet réalisé par **Yaël, Maissa et Danya** dans le cadre du BUT Science des Données.
