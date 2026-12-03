<div align="center">
  <a href="https://openclassrooms.com">
    <img src="https://upload.wikimedia.org/wikipedia/fr/0/0d/Logo_OpenClassrooms.png?utm_source=fr.wikipedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled" alt="Logo" width="80" height="80">
  </a>
  <h3 align="center">OCR Projet 5 - Futurisys</h3>
  <p align="center">
    Déploiement d'une API de prédiction du risque de départ
    <br />
    <a href="https://github.com/TOSThomas/OCR-P5"><strong>Explore »</strong></a>
  </p>
</div>

## Présentation

L'entreprise Futurisys souhaite déployer ses modèles ML grâce à une API.
Le projet porte donc sur le déploiement d'une API, d'une base de données, ainsi que la mise en oeuvre des bonnes pratiques git (git Actions, tags & branches).

Le projet repose sur un modèle de régression logistique
entraîné lors du Projet 4, pour prédire le risque de départ d'un salarié à partir de ses caractéristiques personnelles et professionnielles.

## Technologies utilisées
* **Technologies :**
* [![Python][Python]][Python-url]
* [![uv][uv]][uv-url]
* [![FastAPI][FastAPI]][FastAPI-url]
* [![PostgreSQL][PostgreSQL]][PostgreSQL-url]

**Bibliothèques principales :**
* Scikit-learn & Pandas
* SQLAlchemy & Pydantic
* Joblib
* Pytest

## Architecture du projet

```text
projet/
├── app/
│   ├── main.py
│   ├── bdd.py
│   ├── preprocessing.py
│   └── model.joblib
├── tests/
│   ├── test_main.py
│   └── test_preprocessing.py
├── docs/
│   ├── documentation_api.md
│   └── documentation_modele.md
├── .env.exemple
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```

## Installation

Installer les dépendances :
```
uv sync --locked
```
Ouvrir le fichier `.ipynb` et sélectionner l'environnement virtuel `.venv` comme Kernel.

## Configuration du .env

Créer le fichier `.env` à la racine du projet.
Compléter le fichier à l'aide du `.env.exemple`.

Hébergeur utilisé : Neon

## Lancement de l'application

Démarrer l'API :

```bash
uv run uvicorn app.main:app --reload
```

L'API est accessible à l'adresse :

http://127.0.0.1:8000

## Documentation de l'API

Swagger :
http://127.0.0.1:8000/docs

ReDoc :
http://127.0.0.1:8000/redoc

## Endpoints disponibles

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | / | Accueil |
| GET | /health | État de l'API |
| POST | /predict | Prédiction du risque de départ |

## Exemple d'utilisation

Envoyer une requête POST sur `/predict`
avec les caractéristiques d'un salarié au format JSON.

L'API retourne :

- L'identifiant de la prédiction.
- La classe prédite.
- L'interprétation du résultat.
- La probabilité de départ.
- La probabilité de rester.

## Tests

Exécuter l'ensemble des tests :

```bash
uv run python -m pytest -v
```

Générer un rapport de couverture :

```bash
uv run python -m pytest --cov=app --cov-report=term-missing
```

Générer un rapport HTML :

```bash
uv run python -m pytest --cov=app --cov-report=html
```
## Besoins analytique 

- Cohérence des données : les données transmises doivent respecter le format et les caractéristiques attendus par le modèle.
- Prétraitement identique : les transformations appliquées aux données en production doivent être conformes à celles utilisées lors de l'entraînement.
- Traçabilité : chaque prédiction doit pouvoir être identifiée et enregistrée en base de données.

### Finalité du projet
L'API Futurisys doit être accessible au travers d'un service web.

Il s'agirait d'une interface entre le modèle de régression logistique et les applications métier, permettant d'intégrer les prédictions dans un processus d'analyse RH.

De ce fait, un tableau de bord et des visuels graphiques sont nécessaires, ainsi qu'un accès aux entrées en base.

## Documentation technique

* [Documentation de l'API](docs/documentation_api.md)
* [Documentation du modèle](docs/documentation_modele.md)


<br />**Auteur :** Thomas TOUFFIC - [@TOSThomas](https://github.com/TOSThomas)

[uv]: https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white
[uv-url]: https://docs.astral.sh/uv/

[Python]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/

[FastAPI]: https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white
[FastAPI-url]: https://fastapi.tiangolo.com/

[PostgreSQL]: https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white
[PostgreSQL-url]: https://www.postgresql.org/
