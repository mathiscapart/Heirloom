# Heirloom

Coffre d'héritage numérique décentralisé (projet 5BLOC).

## Structure

| Dossier       | Rôle                                                   |
| ------------- | ------------------------------------------------------ |
| `blockchain/` | Smart contracts Solidity (Hardhat)                     |
| `frontend/`   | DApp web connectée au wallet                           |
| `backend/`    | Petit service Node (upload IPFS via Pinata)            |

## Prérequis

Docker et Docker Compose uniquement : Node et Hardhat tournent dans un conteneur.

## Démarrage

```bash
cp .env.example .env          # fixe le tag de l'image Node
docker compose build blockchain
docker compose run --rm blockchain                          # tests Hardhat
docker compose run --rm blockchain npx hardhat compile
docker compose run --rm blockchain npx hardhat test --coverage
```

## Workflow Git

- `main` est protégée : on ne pousse jamais directement dessus.
- Une branche par tâche (`feat/...`, `fix/...`, `chore/...`), puis une pull request vers `main`.
- Commits au format conventional commits : `type(scope): description`.
