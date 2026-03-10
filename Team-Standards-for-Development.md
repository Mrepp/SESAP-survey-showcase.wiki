- **Team Communication Standards** - Asynchronous first, regular check-ins via Zoom with our sponsor. Discord for team communication.

- **Coding Standards** -
    - Languages: Python, JavaScript

    - Frontend Framework: Next.js

    - Component Library: Chakra UI

    - Linting included in CI pipeline

- **Testing Plan & How to Run Tests** - 
    - Vitest used for unit testing in CI pipeline

- **Branching & Release** -

    - **`main`** — Production. Deploys automatically. Merge PRs here for releases.
    - **`staging`** — Staging. Deploys automatically. Push here to test changes live.
    - **Feature branches** — Create off `staging`, open PRs back to `main` when ready.

- **Coding Review** - Code is reviewed via pull requests

### CI/CD

Deployments are fully automated via GitHub Actions. **Push your code to the right branch and it deploys.**

| Branch      | Environment | Trigger     |
|-------------|-------------|-------------|
| `staging`  | **Staging** | Push        |
| `main`      | **Production** | Push     |

**Workflow:**

1. Push or merge to `staging` → deploys all 4 workers to **staging**
2. Push or merge to `main` → deploys all 4 workers to **production**
3. PRs to `main` → runs CI (lint, typecheck, test, build) but does **not** deploy

The deploy pipeline ([.github/workflows/deploy.yml](.github/workflows/deploy.yml)):
- Builds shared packages (`@sesap/types`, `@sesap/shared`) first
- Generates `wrangler.toml` from each worker's `wrangler.example.toml` template
- Injects secrets (KV IDs, R2 bucket, API tokens) via environment variables
- Deploys all 4 workers in parallel using `cloudflare/wrangler-action`