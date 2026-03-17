# Codenex Images

This repository is the umbrella repo for the Codenex Images stack.

It links the standalone service repositories as submodules:

- `codenex-images-ui`
- `codenex-images-api`

The root repository owns the full-stack local orchestration layer:

- `docker-compose.yml` for UI, API, and MongoDB
- root `.env.example` for compose-driven local setup
- root `LICENSE` and onboarding documentation

## Repository layout

```text
codenex-images/
├── codenex-images-ui/   # git submodule
├── codenex-images-api/  # git submodule
├── docker-compose.yml
├── .env.example
└── LICENSE
```

## Clone

Clone the umbrella repo with submodules:

```bash
git clone --recurse-submodules https://github.com/Nikunj2003/codenex-images.git
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Local Docker workflow

1. Copy the root env template:

```bash
cp .env.example .env
```

2. Fill in the required values in `.env`.
   - `GEMINI_API_KEY` is required by the API.
   - `VITE_AUTH0_*` and `AUTH0_*` values are required if you want Auth0 login enabled.

3. Build and start the stack:

```bash
docker compose up --build
```

4. Open the services:
   - UI: `http://localhost:8080`
   - API health: `http://localhost:3000/api/health`
   - API docs: `http://localhost:3000/api/docs`

## Submodule workflow

Update submodules after pulling root changes:

```bash
git submodule update --init --recursive
```

Pull the latest commits from submodule remotes when needed:

```bash
git submodule update --remote --merge
```

When a submodule changes, commit inside the child repo first, then commit the updated submodule pointer in the root repo.

## Environment ownership

- Root `.env.example` is for the combined Docker Compose workflow.
- Service-specific env templates remain in each child repo:
  - `codenex-images-ui/.env.example`
  - `codenex-images-api/.env.example`

## Notes

- The canonical local UI port is `8080`.
- Dockerfiles live in each child repo; the root repo only composes them together.
- Each child repo also has its own standalone `docker-compose.yml` for running that repo independently.
- The child repositories keep their own git history, release flow, and repository-specific documentation.
