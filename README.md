# Déterminants de la part des prestations sociales dans le revenu des ménages

> Analyse économétrique par MCO au niveau des zones d'emploi en France métropolitaine

![R](https://img.shields.io/badge/R-4.x-276DC3?style=flat&logo=r&logoColor=white)
![R Markdown](https://img.shields.io/badge/R_Markdown-rapport_reproductible-blue?style=flat)
![Statut](https://img.shields.io/badge/Statut-Terminé-brightgreen?style=flat)
![Niveau](https://img.shields.io/badge/Niveau-Master_1_MAS-orange?style=flat)

---

## 📋 Présentation

Étude économétrique complète portant sur les **déterminants socio-économiques et démographiques** de la part des prestations sociales dans le revenu disponible des ménages, au niveau des **zones d'emploi de France métropolitaine** (année de référence 2022).

Le projet couvre l'intégralité du pipeline économétrique :

- Collecte et nettoyage de données **INSEE**
- Analyse descriptive uni- et bivariée
- Modélisation **MCO multiple**
- Sélection de variables par **AIC (stepwise)**
- Diagnostics économétriques et corrections (multicolinéarité, hétéroscédasticité, spécification)
- Rapport final en **R Markdown** avec rendu HTML interactif (`rmdformats`)

---

## 🎓 Contexte académique

| | |
|---|---|
| **Formation** | Master 1 MAS — Mathématiques Appliquées et Statistique |
| **Université** | Université Rennes 2 |
| **Période** | 2024–2025 |
| **Source des données** | INSEE — statistiques-locales.insee.fr |
| **Périmètre** | Zones d'emploi de France métropolitaine (Corse et DOM-TOM exclus) |
| **Variables mobilisées** | 14 variables (démographiques, économiques, emploi, CSP) |

---

## 🎯 Objectifs

1. Identifier et quantifier les **déterminants** socio-économiques et démographiques de la part des prestations sociales
2. Tester les effets du **vieillissement, du chômage, du niveau de vie** et de la structure socioprofessionnelle
3. Construire un modèle MCO **parcimonieux** par sélection stepwise (AIC)
4. Vérifier les **hypothèses classiques** du modèle linéaire et appliquer les corrections appropriées
5. Introduire des **effets non linéaires**, une variable dummy et un terme d'interaction

---

## 🔬 Méthodologie

### 1. Préparation des données
- Exclusion des DOM-TOM et de la Corse (valeurs manquantes)
- Conversion des types et recodage des variables de zone

### 2. Analyse descriptive
- Statistiques univariées : la part des prestations sociales varie de **1,8 % à 10,3 %** (moyenne 5,48 %), révélant une forte hétérogénéité territoriale
- Nuages de points, boxplots, test de Welch (t = −11,64, p < 2,2×10⁻¹⁶)

### 3. Matrice de corrélations (Pearson)
- Corrélation de **−0,77** entre prestations et niveau de vie médian
- Corrélation de **+0,75** avec le taux de chômage
- Risques de multicolinéarité identifiés (r > 0,95 entre variables démographiques)

### 4. Modélisation MCO

| Modèle | AIC | R² ajusté |
|--------|-----|-----------|
| Saturé (13 variables) | 258,81 | 0,910 |
| Stepwise (AIC) | 254,14 | 0,910 |
| Non-linéaire + interaction + robustesse | **207,15** | **0,929** |

### 5. Diagnostics économétriques

| Test | Résultat | Action |
|------|----------|--------|
| Shapiro-Wilk | W = 0,987, p = 0,013 | Normalité approximativement vérifiée |
| VIF | Deux variables > 25 | Exclusion → tous VIF < 5 |
| Breusch-Pagan | BP = 43,1, p < 0,0001 | Hétéroscédasticité → erreurs robustes HC1 |
| Ramsey RESET | F = 40,35, p < 10⁻¹⁵ | Spécification → log + interaction |

---

## 📊 Principaux résultats

- **Niveau de vie médian (log)** : déterminant le plus fort (coeff. = −5,704, p < 0,001) — une hausse proportionnelle du niveau de vie réduit fortement la dépendance aux prestations
- **Taux de chômage** : effet positif mais hétérogène — l'interaction log(niveau de vie) × chômage (coeff. = −0,851, p < 0,001) indique que le chômage impacte davantage les zones à faible niveau de vie
- **Variable dummy "niveau de vie bas"** : marginalement significative (coeff. = +0,120, p ≈ 0,059) — effet de seuil structurel entre territoires fragiles et favorisés
- **Structure socioprofessionnelle** : part des artisans-commerçants (effet négatif), part des diplômés BEPC max (effet positif)

---

## 🛠️ Outils & packages R

```r
# Manipulation et visualisation
library(tidyverse)
library(ggcorrplot)

# Modélisation et diagnostics
library(broom)
library(lmtest)   # Breusch-Pagan, RESET
library(car)      # VIF
library(sandwich) # Erreurs robustes HC1

# Mise en forme des tableaux
library(gt)
library(kableExtra)

# Rapport
library(rmdformats) # robobook theme
```

---

## 📁 Structure du projet

```
Projet_econometrie/
├── data/
│   └── donnees_insee.xlsx        # Données brutes INSEE
├── rapport/
│   └── rapport_econometrie.Rmd   # Rapport principal (R Markdown)
├── output/
│   └── rapport_econometrie.html  # Rapport compilé
└── README.md
```

---

## ▶️ Reproduire l'analyse

### Prérequis

- R ≥ 4.0
- RStudio (recommandé)

### Installation des packages

```r
install.packages(c(
  "tidyverse", "ggcorrplot", "broom",
  "lmtest", "car", "sandwich",
  "gt", "kableExtra", "rmdformats"
))
```

### Compilation du rapport

```r
rmarkdown::render("rapport/rapport_econometrie.Rmd")
```

Le rapport HTML sera généré dans le dossier `output/`.

---

## ⚠️ Limites

- **Données en coupe transversale** (2022) : pas d'analyse temporelle, risque de biais par variable omise
- **Test de Ramsey RESET** encore significatif dans le modèle final (F = 9,89, p < 0,001)
- **Absence d'analyse spatiale** : autocorrélation spatiale entre zones d'emploi voisines non testée

---

## 📚 Compétences mobilisées

`R / tidyverse` · `Économétrie MCO` · `Sélection AIC (stepwise)` · `Effets non linéaires & interaction` · `Erreurs robustes HC1` · `R Markdown` · `LaTeX inline` · `Diagnostics économétriques`

---

*Projet réalisé dans le cadre du Master 1 MAS — Université Rennes 2 (2024–2025)*
