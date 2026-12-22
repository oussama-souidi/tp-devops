# TP DevOps — API Catalogue

![CI](https://github.com/oussama-souidi/tp-devops/actions/workflows/ci.yml/badge.svg)

API REST de catalogue de produits (FastAPI), testée avec GitHub Actions, conteneurisée avec Docker et déployée sur Kubernetes.

## Lancer en local

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest tests/ -v
uvicorn app.main:app --reload    # http://127.0.0.1:8000/docs
```

## Lancer avec Docker Compose (API + PostgreSQL)

```bash
docker compose up --build -d     # http://localhost:8000/docs
docker compose down              # ajouter -v pour supprimer aussi les données
```

## Déployer sur Minikube

```bash
minikube start --driver=docker
docker build -t tp-api:1.0 .
minikube image load tp-api:1.0
kubectl apply -f k8s/deployment.yaml
minikube service tp-api-service --url
```

## Livrables

- Pipeline : [.github/workflows/ci.yml](.github/workflows/ci.yml)
- Conteneurs : [Dockerfile](Dockerfile), [.dockerignore](.dockerignore), [docker-compose.yml](docker-compose.yml)
- Kubernetes : [k8s/deployment.yaml](k8s/deployment.yaml)
- Réponses aux questions : [docs/reponses.md](docs/reponses.md)
- Captures : [docs/captures/](docs/captures/)
