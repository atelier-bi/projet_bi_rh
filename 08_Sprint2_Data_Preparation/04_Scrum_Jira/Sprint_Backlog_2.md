# Sprint Backlog 2 – Préparation des données

## 1. Informations générales

- **Projet :** Analyse des départs des salariés – BI RH
- **Sprint :** Sprint 2 – Data Preparation
- **Période prévue :** du 28/11/2026 au 02/12/2026
- **Product Owner :** Eya Ben Salah
- **Scrum Master :** Emna Ben Boubaker
- **Developers :** Ryma Aouni et Rimeh Laroussi

## 2. Objectif du sprint

Nettoyer, harmoniser, enrichir et valider les données RH à l'aide de Python sur Google Colab afin d'obtenir un dataset fiable, documenté et exploitable pour les prochains sprints.

## 3. User Stories

| Référence | User Story | Priorité | Story Points |
|---|---|---|---:|
| US-05 | Nettoyer et préparer les données RH | Haute | 5 |
| US-06 | Transformer et enrichir les données RH | Haute | 5 |
| US-09 | Documenter et valider la préparation des données | Moyenne | 2 |
| **Total** | | | **12** |

## 4. Tâches et critères d'acceptation

### US-05 – Nettoyage et préparation des données RH

**Responsable proposé :** Ryma Aouni.

- Vérifier les types de données.
- Contrôler les valeurs manquantes et les doublons.
- Vérifier l'unicité des identifiants.
- Analyser les valeurs atypiques.
- Supprimer les variables constantes.

**Critère d'acceptation :** disposer d'un dataset nettoyé dont les décisions de traitement sont justifiées.

### US-06 – Transformation et enrichissement des données RH

**Responsable proposé :** Rimeh Laroussi.

- Harmoniser les variables catégorielles.
- Créer les tranches d'âge.
- Créer les catégories d'ancienneté.
- Créer les tranches de salaire.
- Exporter le dataset préparé.

**Critère d'acceptation :** disposer d'un dataset enrichi, sans nouvelles anomalies détectées et conservant les indicateurs RH initiaux.

### US-09 – Documentation et validation

**Responsable proposé :** Eya Ben Salah.

- Effectuer les contrôles finaux de qualité.
- Comparer les données avant et après préparation.
- Actualiser le dictionnaire de données.
- Rédiger le rapport de préparation.
- Déposer les livrables sur GitHub.

**Critère d'acceptation :** disposer de livrables documentés, accessibles et reproductibles.

## 5. Réajustement du périmètre

Le périmètre initial du Sprint 2 représentait 20 Story Points.

Les User Stories US-07 (modélisation Power BI) et US-08 (mesures DAX), représentant 8 Story Points, sont reportées au Sprint 4.

Le périmètre révisé du Sprint 2 représente donc 12 Story Points.

## 6. Livrables techniques attendus

- Notebook Python de préparation des données.
- Dataset RH préparé au format CSV.
- Dictionnaire de données actualisé.
- Rapport de préparation des données.

## 7. Outils utilisés

- Google Colab
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jira
- GitHub
