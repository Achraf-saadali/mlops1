# MLOps Lab 01 — prédiction du churn

Petit projet de démonstration d’un cycle MLOps autour d’un modèle de
classification du churn client. Les données sont synthétiques : le dépôt
permet de parcourir les étapes de préparation, d’entraînement, d’évaluation,
de mise en registre et de prédiction sans dépendre d’une source externe.

## Parcours du projet

1. Générer les données, puis les préparer.
2. Entraîner un modèle candidat et choisir un seuil sur le jeu de validation.
3. Évaluer le candidat sur le jeu de test.
4. L’enregistrer et l’activer si ses résultats passent le seuil de qualité.
5. Servir des prédictions avec l’API et surveiller les entrées.

## Installation

Depuis la racine du dépôt, créez un environnement virtuel et installez les
<<<<<<< HEAD
dépendances :
=======
dependances :
>>>>>>> b33c5d37968c0c1654c0cb6fab33ef13658d5f8e

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install numpy pandas scikit-learn joblib fastapi uvicorn
```

## Lancer le pipeline

Exécutez les étapes dans l’ordre :

```powershell
python src\generate_data.py
python src\prepare_data.py
python src\train.py
python src\evaluate.py
python src\register.py
```

L’enregistrement utilise un F1 minimal de `0.70` par défaut. Un candidat est
activé uniquement s’il atteint ce seuil et dépasse le modèle de référence.
Pour choisir un autre seuil :

```powershell
python src\register.py --gate-f1 0.65
```

Si le candidat est refusé, le modèle courant n’est pas remplacé. L’évaluation
et les résultats sont écrits dans `reports\metrics.json` et `registry\`.

## API et suivi

Après l’activation d’un modèle, démarrez l’API :

```powershell
python -m uvicorn src.api:app --reload
```

- `GET /health` vérifie la disponibilité du modèle courant.
- `POST /predict` reçoit les caractéristiques d’un client et renvoie une
  prédiction avec sa probabilité.
- Les requêtes sont ajoutées à `logs\predictions.log`.

Une fois des prédictions enregistrées, vous pouvez contrôler un éventuel
changement des caractéristiques numériques :

```powershell
python src\monitor_drift.py
```

Pour revenir au modèle accepté précédent :

```powershell
python src\rollback.py
```

## Organisation

- `src\` : génération, préparation, entraînement, évaluation, API et outils
  de registre.
- `data\` : données brutes, préparées et jeux train/validation/test.
- `models\` : modèles candidats et versions enregistrées.
- `registry\` : métadonnées et référence du modèle actif.
- `reports\` : métriques d’évaluation.
- `logs\` : journal des prédictions.
<<<<<<< HEAD

Clarification of deployement instructions
=======
>>>>>>> b33c5d37968c0c1654c0cb6fab33ef13658d5f8e
