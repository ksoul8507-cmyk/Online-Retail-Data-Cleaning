# 🛠️ Data Cleaning Pipeline: Online Retail Dataset

Ce projet se concentre sur la phase critique de la préparation des données (Data Preprocessing) d'un jeu de données de vente au détail. L'objectif était de transformer une base de données brute de plus de 540 000 lignes en un dataset fiable, propre et prêt pour l'analyse statistique ou le Machine Learning.

## 🎯 Objectifs du Projet
Le défi principal était de traiter les anomalies qui rendaient les données inexploitables :
- **Prix aberrants :** Élimination des valeurs extrêmes (jusqu'à 38 000$).
- **Incohérences de stock :** Gestion des quantités négatives et des retours.
- **Intégrité :** Identification des doublons et des transactions anonymes.

## 🧰 Pipeline de Nettoyage

### 1. Diagnostic & Valeurs Manquantes (NaN)
- Utilisation de `missingno` pour cartographier les manques.
- Suppression ciblée des descriptions vides.
- Analyse de l'impact de la colonne `CustomerID` sur l'intégrité globale.

### 2. Suppression des Doublons
- Identification de plus de **5 000 lignes identiques**.
- Suppression des doublons pour éviter la surévaluation artificielle du volume de ventes.

### 3. Filtrage des Outliers (Valeurs Aberrantes)
Pour obtenir une distribution cohérente, des seuils ont été appliqués :
- **UnitPrice :** Conservé entre 0 et 20 pour éliminer les frais de port et erreurs de saisie.
- **Quantity :** Conservé entre 0 et 30 unités pour se concentrer sur le comportement d'achat de détail standard.

## 📊 Résultats
- **Avant :** Dataset de 541 909 lignes avec des graphiques écrasés par les valeurs extrêmes.
- **Après :** Dataset de **507 967 lignes** avec une distribution homogène et exploitable.

## 💻 Stack Technique
- **Python 3**
- **Pandas** (Manipulation de données)
- **Seaborn & Matplotlib** (Visualisation de contrôle)
- **Missingno** (Diagnostic de complétude)

---
*Ce projet démontre ma capacité à gérer le cycle de vie initial de la donnée, garantissant que les analyses futures reposent sur des bases saines.*
