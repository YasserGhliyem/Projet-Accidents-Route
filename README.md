# 🚗 Prédiction de la Sévérité des Accidents de la Route

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

## 📌 Contexte du Projet
Ce projet s'inscrit dans le cadre du module **"Mathématiques pour la Science des Données"**. 
L'objectif est d'analyser un dataset d'accidents de la route (UK 2024) et de développer des modèles de Machine Learning capables de prédire la gravité d'un accident (**Mortel, Grave, Léger**) en fonction de conditions telles que la météo, la vitesse, et l'heure.

---

## 🛠️ Étapes du Projet

### 1. Analyse Exploratoire des Données (EDA)
*   Analyse de la distribution des accidents.
*   **Constat majeur :** Déséquilibre critique des classes (Classe "Léger" sur-représentée vs "Mortel" très rare).
*   Visualisation géospatiale avec **Folium**.

### 2. Prétraitement (Data Engineering)
*   Nettoyage des valeurs manquantes (`-1`).
*   Feature Engineering : Conversion des données temporelles.
*   Sélection des variables (Feature Selection) basée sur la corrélation.

### 3. Gestion du Déséquilibre (SMOTE)
Utilisation de la technique **SMOTE** (Synthetic Minority Over-sampling Technique) pour générer des données synthétiques et équilibrer les classes d'entraînement.
*   *Avant :* 1 500 cas mortels.
*   *Après :* 60 000 cas mortels (Données d'entraînement).

### 4. Modélisation & Comparaison
Nous avons comparé deux approches :
1.  **Scikit-Learn :** Random Forest vs Decision Tree.
2.  **Implémentation "From Scratch" :** Codage manuel des algorithmes (Arbre de décision & Random Forest) en Python pur pour comprendre les mathématiques sous-jacentes (Entropie, Gain d'information).

---

## 📊 Résultats Clés

| Modèle | Accuracy | Observation |
| :--- | :---: | :--- |
| **Hasard (Dummy)** | 33.14% | Baseline |
| **Scikit-Learn Decision Tree** | 49.73% | Risque d'overfitting |
| **Scikit-Learn Random Forest** | 49.03% | Robuste |
| **Mon Algo "From Scratch"** | **50.25%** | **Performance validée** |

✅ **Conclusion :** Notre modèle apporte un gain de performance de **+16%** par rapport au hasard. L'implémentation manuelle a donné des résultats équivalents à la librairie professionnelle.

---

## 💻 Technologies Utilisées
*   **Langage :** Python
*   **Bibliothèques :** Pandas, Numpy, Matplotlib, Seaborn.
*   **ML & Preprocessing :** Scikit-learn, Imbalanced-learn (SMOTE).
*   **Cartographie :** Folium.

---

## 🚀 Comment lancer le projet ?
1. Cloner le repo :
   ```bash

   git clone https://github.com/YasserGhliyem/Projet-Accidents-Route
