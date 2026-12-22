# Heirloom

[![CI](https://github.com/mathiscapart/Heirloom/actions/workflows/ci.yml/badge.svg)](https://github.com/mathiscapart/Heirloom/actions/workflows/ci.yml)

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
docker compose run --rm blockchain npm run lint            # solhint + eslint
docker compose run --rm blockchain npm run format          # prettier
docker compose run --rm blockchain npm run format:check
```

## CI

Le workflow `.github/workflows/ci.yml` tourne sur chaque push et sur les PR vers `main` :

- **commitlint** : messages au format conventional commits.
- **gitleaks** : recherche de secrets dans tout l'historique.
- **lint** : solhint, eslint et prettier sur `blockchain/`.
- **hadolint** : lint des Dockerfile.
- **npm audit** : signale les failles high et critical sans bloquer la CI (zod 3.x requis par hardhat 3.25.0).
- **tests** : tests Hardhat avec couverture (artefact `coverage`) et statistiques de gas.
- **slither** : analyse statique des contrats, échec sur les findings high.

`.github/workflows/codeql.yml` lance CodeQL (JavaScript/TypeScript et GitHub Actions) sur `main`, les PR et chaque semaine.

## Workflow Git

- `main` est protégée : on ne pousse jamais directement dessus.
- Une branche par tâche (`feat/...`, `fix/...`, `chore/...`), puis une pull request vers `main`.
- Commits au format conventional commits : `type(scope): description`.
