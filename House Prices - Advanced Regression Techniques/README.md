# Défi House Prices Kaggle - Notebook Pédagogique

Ce dépôt contient un **notebook Jupyter pédagogique** pour résoudre le défi Kaggle **"House Prices - Advanced Regression Techniques"**. Ce notebook est conçu comme un tutoriel complet et commenté pour apprendre les bases du machine learning appliqué à un problème de régression (prédiction de prix immobiliers).

## 📋 À propos du défi

Le défi House Prices est un problème de **régression** : prédire le prix de vente de maisons à Ames (Iowa) à partir de nombreuses caractéristiques (surface, qualité, année de construction, etc.). La métrique d'évaluation est le **RMSLE** (Root Mean Squared Logarithmic Error).

**Lien vers la compétition Kaggle :** https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

## 📥 Téléchargement des données

Pour utiliser ce notebook, vous devez télécharger les données depuis Kaggle :

1. Rendez-vous sur la [page de la compétition House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)
2. Cliquez sur **"Join Competition"** (rejoindre la compétition) si ce n'est pas déjà fait
3. Téléchargez les fichiers suivants dans le dossier de ce projet :
   - `train.csv` - Données d'entraînement (1460 maisons avec la variable cible `SalePrice`)
   - `test.csv` - Données de test (1459 maisons pour lesquelles il faut prédire le prix)
   - `data_description.txt` - Description détaillée de chaque variable
   - `sample_submission.csv` - Fichier de soumission exemple (format attendu par Kaggle)

## 📚 Structure du notebook

Le notebook `tutoriel prédiction prix.ipynb` est organisé en plusieurs sections :

1. **Import des bibliothèques et chargement des données**
2. **Exploration des données** - Valeurs manquantes, distribution de SalePrice, corrélations
3. **Préparation des données** - Imputation, features dérivées (TotalSF, Age, RemodAge)
4. **Régression linéaire** - Fondements mathématiques et solution par moindres carrés
5. **Implémentations manuelles** - StandardScaler, RMSE/RMSLE, régression linéaire from scratch
6. **Modèles avancés** - Ridge, Lasso, Random Forest, XGBoost, Gradient Boosting
7. **Amélioration** - Prédiction sur log(SalePrice)
8. **Entraînement final et soumission** - Génération du fichier CSV pour Kaggle
9. **Améliorations avancées** - Outliers, variables catégorielles, GridSearchCV, ensembles (moyennage, stacking)
10. **Comparaison finale** - Tableau récapitulatif de toutes les méthodes
11. **Conclusion** - Synthèse des résultats et pistes d'amélioration

## 🛠️ Prérequis

Pour exécuter ce notebook, vous aurez besoin de :

- **Python 3.7+**
- **Jupyter Notebook** ou **JupyterLab**
- Les bibliothèques Python suivantes :
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `scikit-learn`
  - `scipy`
  - `xgboost` (optionnel, pour la section XGBoost)

## 📦 Installation

### Option 1 : Installation avec pip

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy xgboost jupyter
```

### Option 2 : Installation avec conda

```bash
conda install pandas numpy matplotlib seaborn scikit-learn scipy xgboost jupyter
```

## Utilisation

1. **Cloner ou télécharger ce dépôt**
   ```bash
   git clone <url-du-depot>
   cd "House Prices - Advanced Regression Techniques"
   ```

2. **Télécharger les données depuis Kaggle** (voir section "Téléchargement des données" ci-dessus)

3. **Lancer Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

4. **Ouvrir le notebook** `tutoriel prédiction prix.ipynb`

5. **Exécuter les cellules** dans l'ordre (de haut en bas) pour suivre le tutoriel

## Résultats

Ce notebook explore plusieurs approches et techniques :

- **Modèles testés** : Régression linéaire, Ridge, Lasso, Random Forest, Gradient Boosting, XGBoost, ensembles (moyennage, stacking)
- **Techniques avancées** : Feature engineering, encodage des variables catégorielles (Neighborhood, MSZoning), nettoyage des outliers, optimisation des hyperparamètres (GridSearchCV)
- **Scores Kaggle obtenus** :
  - `submission.csv` (modèle baseline) : RMSLE ≈ **0,14957**
  - `submission_improved.csv` (avec améliorations avancées) : RMSLE ≈ **0,14497**

> **Note** : Les performances peuvent varier selon les données et les techniques utilisées. L'objectif de ce notebook est avant tout pédagogique.

## Objectifs pédagogiques

Ce notebook a été conçu pour :

- ✅ Comprendre le workflow complet d'un projet de machine learning en régression
- ✅ Apprendre à explorer et préparer des données immobilières
- ✅ Découvrir les fondements mathématiques de la régression linéaire
- ✅ Recoder manuellement des fonctions clés (StandardScaler, RMSE, moindres carrés)
- ✅ Comparer plusieurs algorithmes de régression
- ✅ Maîtriser des techniques avancées (régularisation, ensembles, optimisation)
- ✅ Générer un fichier de soumission pour Kaggle

## Fichiers générés

En exécutant le notebook, les fichiers de soumission suivants seront créés :

- `submission.csv` - Soumission basique (Gradient Boosting sur log(SalePrice))
- `submission_improved.csv` - Soumission avec améliorations avancées (outliers, features catégorielles, stacking)

## Contribution

Ce notebook est un projet pédagogique. N'hésitez pas à :

- ⭐ Mettre une étoile si vous trouvez ce projet utile
- 🐛 Signaler des bugs ou proposer des améliorations
- 📖 Partager vos propres variantes et expérimentations

## 📄 Licence

Ce projet est fourni à des fins éducatives. Les données proviennent de Kaggle et sont soumises aux conditions d'utilisation de Kaggle.

## 🔗 Ressources utiles

- [Documentation scikit-learn](https://scikit-learn.org/stable/)
- [Kaggle Learn](https://www.kaggle.com/learn) - Cours gratuits sur le machine learning
- [Page du défi House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

## 💡 Conseils pour débuter

Si vous débutez en machine learning appliqué à la régression :

1. **Lisez les commentaires** dans le notebook - ils expliquent chaque étape et les formules mathématiques
2. **Consultez data_description.txt** - Pour bien comprendre chaque variable
3. **Expérimentez** - Modifiez les features, testez d'autres modèles
4. **Comparez les implémentations manuelles** à celles de scikit-learn pour bien saisir le fonctionnement interne

---

**Bon apprentissage et bonne chance sur ce projet ! 🏠**
