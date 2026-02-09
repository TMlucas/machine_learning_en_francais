# Défi Titanic - Notebook Pédagogique Kaggle

Ce dépôt contient un **notebook Jupyter pédagogique** pour résoudre le célèbre défi Kaggle **"Titanic: Machine Learning from Disaster"**. Ce notebook est conçu comme un tutoriel complet et commenté pour apprendre les bases du machine learning appliqué à un problème de classification binaire.

## 📋 À propos du défi

Le défi Titanic est un problème de classification binaire classique : prédire quels passagers ont survécu au naufrage du Titanic en 1912. C'est souvent le premier défi que les débutants en machine learning abordent sur Kaggle.

**Lien vers la compétition Kaggle :** https://www.kaggle.com/competitions/titanic/

## 📥 Téléchargement des données

Pour utiliser ce notebook, vous devez télécharger les données depuis Kaggle :

1. Rendez-vous sur la [page de la compétition Titanic](https://www.kaggle.com/competitions/titanic/)
2. Cliquez sur **"Join Competition"** (rejoindre la compétition) si ce n'est pas déjà fait
3. Téléchargez les fichiers suivants dans le dossier de ce projet :
   - `train.csv` - Données d'entraînement (891 passagers avec la variable cible `Survived`)
   - `test.csv` - Données de test (418 passagers pour lesquels il faut prédire la survie)
   - `gender_submission.csv` - Fichier de soumission exemple (format attendu par Kaggle)

## 📚 Structure du notebook

Le notebook `titanic_tutoriel.ipynb` est organisé en 10 sections principales :

1. **Import des bibliothèques et chargement des données**
2. **Comprendre les données** - Exploration et visualisation
3. **Préparation des données** - Nettoyage, gestion des valeurs manquantes, encodage
4. **Modèle de base** - Régression logistique avec scikit-learn
5. **Comparaison de modèles** - Arbres de décision, forêts aléatoires
6. **Feature Engineering avancé** - Création de nouvelles variables (titre, famille, etc.)
7. **Entraînement final** - Sélection du meilleur modèle et génération de la soumission
8. **Méthodes avancées** - Validation croisée, optimisation de seuil, blending d'ensembles
9. **Régression logistique "from scratch"** - Implémentation manuelle pour comprendre les mathématiques
10. **Conclusion** - Conseils pédagogiques pour continuer l'apprentissage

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
  - `xgboost` (optionnel, pour la section XGBoost)

## 📦 Installation

### Option 1 : Installation avec pip

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

### Option 2 : Installation avec conda

```bash
conda install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

## Utilisation

1. **Cloner ou télécharger ce dépôt**
   ```bash
   git clone <url-du-depot>
   cd titanic
   ```

2. **Télécharger les données depuis Kaggle** (voir section "Téléchargement des données" ci-dessus)

3. **Lancer Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

4. **Ouvrir le notebook** `titanic_tutoriel.ipynb`

5. **Exécuter les cellules** dans l'ordre (de haut en bas) pour suivre le tutoriel

## Résultats

Ce notebook explore plusieurs approches et techniques :

- **Modèles testés** : Régression logistique, Arbres de décision, Forêts aléatoires, Gradient Boosting, XGBoost, SVM, KNN
- **Techniques avancées** : Feature engineering, optimisation d'hyperparamètres, méthodes d'ensemble (Voting, Stacking), blending
- **Score Kaggle obtenu** : ~0.77 (77% d'accuracy sur le jeu de test public)

> **Note** : Les performances peuvent varier selon les données et les techniques utilisées. L'objectif de ce notebook est avant tout pédagogique.

## Objectifs pédagogiques

Ce notebook a été conçu pour :

- ✅ Comprendre le workflow complet d'un projet de machine learning
- ✅ Apprendre à explorer et préparer des données
- ✅ Découvrir plusieurs algorithmes de classification
- ✅ Comprendre les mathématiques derrière la régression logistique (implémentation manuelle)
- ✅ Apprendre des techniques avancées utilisées en compétition Kaggle
- ✅ Générer un fichier de soumission pour Kaggle

## Fichiers générés

En exécutant le notebook, plusieurs fichiers de soumission seront créés :

- `gender_submission_pred.csv` - Soumission basique
- `gender_submission_improved.csv` - Soumission avec features enrichies
- `gender_submission_advanced.csv` - Soumission avec méthodes avancées (blending, seuil optimisé)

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
- [Fast.ai](https://www.fast.ai/) - Ressources pédagogiques sur le deep learning et le ML

## 💡 Conseils pour débuter

Si vous débutez en machine learning :

1. **Lisez les commentaires** dans le notebook - ils expliquent chaque étape
2. **Expérimentez** - Modifiez les paramètres, testez d'autres modèles
3. **Ne vous découragez pas** - La progression n'est pas linéaire, chaque erreur est un apprentissage
4. **Commencez tôt** - Mieux vaut se lancer dans un projet concret que d'attendre de tout maîtriser

---

**Bon apprentissage et bonne chance sur ce projet ! 🚢**
