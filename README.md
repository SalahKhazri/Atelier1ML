# Atelier 1 — Régression

Description
-----------

Ce dépôt contient un atelier pédagogique sur les techniques de régression (linéaire simple, multiple et polynomiale) appliquées à trois jeux de données. L'objectif est d'apprendre le prétraitement, l'exploration, l'entraînement de modèles et l'évaluation (MSE, RMSE, MAE).

Contenu du dépôt
----------------

- `Atelier1.ipynb` : notebook Jupyter contenant l'atelier complet (EDA, modèles et visualisations).
- `DataSet/Salary_Data.csv` : dataset Expérience → Salaire (régression linéaire simple).
- `DataSet/insurance.csv` : dataset Assurance (régression multiple).
- `DataSet/china_gdp.csv` : données du PIB chinois (régression linéaire et polynomiale).

Pré-requis
----------

Python 3.8+ et les bibliothèques suivantes :

```
pip install pandas matplotlib seaborn scikit-learn
```

Exécution
---------

1. Ouvrir le dossier du projet dans un terminal.
2. Lancer Jupyter Notebook ou JupyterLab :

```powershell
jupyter notebook
```

3. Ouvrir `Atelier1.ipynb` et exécuter les cellules (Shift+Enter).

Personnalisation du rendu Markdown
---------------------------------

Le notebook utilise du HTML inline pour centrer et colorer les titres (par exemple la cellule de titre principale). Si vous exportez vers certains viewers (ex. GitHub ou nbviewer), les attributs inline sont généralement supportés, mais un bloc `<style>` peut être filtré selon la plateforme.

Structure principale du notebook
-------------------------------

- Partie 1 : Data Visualisation (EDA)
- Partie 2 : Régression linéaire simple (Expérience vs Salaire)
- Partie 3 : Régression multiple (Assurance)
- Partie 4 : Régression polynomiale (China GDP)

Contribuer
---------

Proposez des améliorations via des commits ou ouvrez une issue pour suggérer des ajouts (ex. export du notebook en HTML, fichier `requirements.txt`, ou scripts de prétraitement).

Contact
-------

Pour toute question, modifiez directement le notebook ou écrivez un commentaire dans le dépôt.

