# Projet BI — Analyse des départs des salariés

## Présentation

Projet réalisé dans le cadre du module Atelier Business Intelligence,
Master 2 Business Analytics — Esprit School of Business, 2026-2027.

Encadrant : Anis Ben Haddada.

## Équipe

- Eya Ben Salah — Product Owner
- Emna Ben Boubaker — Scrum Master
- Ryma Aouni — Developer
- Rimeh Laroussi — Developer

## Problématique

Dans quels départements et pour quels profils la direction RH
devrait-elle examiner les départs en priorité afin de cibler
ses actions de fidélisation ?

## Source des données

- IBM HR Analytics — Employee Attrition & Performance.
- Source : Kaggle.
- 1 470 salariés et 35 variables initiales.
- Données fictives.

## Méthodologie

Le projet combine SCRUM pour la gestion agile du travail
et CRISP-DM pour la réalisation analytique.

## Organisation des sprints

| Sprint | Objectif |
|---|---|
| Sprint 0 | Cadrage du projet |
| Sprint 1 | Compréhension des données |
| Sprint 2 | Préparation des données |
| Sprint 3 | Modélisation prédictive |
| Sprint 4 | Modélisation dimensionnelle et analyses Power BI |
| Sprint 5 | Évaluation finale et déploiement |

## Outils utilisés

- Python et Google Colab
- Pandas, Matplotlib et Seaborn
- Scikit-learn et XGBoost
- Power BI, Power Query et DAX
- Jira
- GanttProject
- GitHub
- Excel

## Principaux résultats

- Effectif total : 1 470 salariés.
- Nombre de départs : 237.
- Salariés actifs : 1 233.
- Proportion d'attrition : 16,12 %.
- Proportion de rétention : 83,88 %.

## Modèle prédictif retenu

Régression logistique avec C = 0,1.

| Indicateur | Résultat sur le test |
|---|---|
| Accuracy | 77,21 % |
| Precision | 38,37 % |
| Recall | 70,21 % |
| F1-score | 49,62 % |
| ROC-AUC | 83,91 % |

## Tableau de bord Power BI

Le tableau de bord comporte quatre pages :

1. Vue globale RH.
2. Analyse détaillée de l'attrition.
3. Analyse des facteurs d'attrition.
4. Analyse prédictive.

## Organisation du dépôt

- 01_Cadrage : cadrage et problématique.
- 02_Données : compréhension et exploration.
- 03_Planification : planning GanttProject.
- 04_Scrum_Jira : organisation Scrum.
- 05_PowerBI : tableaux de bord et captures.
- 06_Rapport_Sprint1 : rapport du Sprint 1.
- 07_Collaboration_GitHub : collaboration et versionnement.
- 08_Sprint2_Préparation_des_données : préparation des données.
- 09_Sprint3_Modélisation : modélisation prédictive.
- 10_Sprint4_Évaluation_Déploiement : travaux des Sprints 4 et 5.

## Limites

Les données sont fictives et ne comportent pas d'historique daté.
Les associations observées ne représentent pas des relations
de causalité. Le modèle nécessite une validation sur des données
réelles avant toute utilisation opérationnelle.


## Limites

Le dataset est fictif et ne contient pas d'historique daté. Les résultats permettent d'identifier des associations entre variables, mais pas de démontrer des relations de causalité.
