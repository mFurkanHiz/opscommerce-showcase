# CI/CD

## Pipeline shape

The private repository deploys through GitHub Actions with a strict gate order:

```mermaid
flowchart LR
    P[push to deploy branch] --> B[dotnet build]
    B --> T[dotnet test — red = STOP]
    T --> F[next build]
    F --> R[rsync to VPS<br/>secrets excluded]
    R --> D[docker compose build --pull + up]
    D --> M[EF migrations run at startup]
```

- **Tests gate the deploy.** The deploy job depends on the build+test job; a failing test means no artifact reaches the server.
- **Secrets never travel with code.** Environment files are excluded from sync and live only on the server and in CI secrets; the repo carries placeholders.
- **Fresh base images.** Images are built with `--pull` on every deploy, so patched Node, .NET and OS layers are picked up automatically.
- **Migrations at startup.** Containerized environments apply EF migrations on boot, so a deploy is one atomic unit: code + schema. All migrations in the project's history are additive, which keeps this safe.
- **Branch flow.** Development happens on a dev branch; merging to the staging branch triggers the staging deploy; production deploys only from an explicitly promoted branch.

## Environments

| Environment | Purpose |
|---|---|
| Local | development against a local SQL Server |
| Staging (VPS, Docker) | every merged change lands here first and is verified live |
| Demo | public demo with seeded roles and a nightly reset of the application database |

The staging stack is Docker Compose behind an nginx reverse proxy (TLS, routing) with Cloudflare in front. SQL Server runs as a container that is **not** exposed to the internet — only the API reaches it, over an internal network the frontend is not part of. The frontend and API containers run as non-root users with read-only filesystems and no Linux capabilities; see [security](security.md#runtime-and-container-hardening).

## This repository's CI

The same build+test gate runs here on every push ([workflow](../.github/workflows/ci.yml)): the domain core is compiled and its 31 tests must pass. The README badge reflects the latest run — the point is that the code you are reading is code that builds.

## Operational safety habits

- Health endpoints (`/health/live`, `/health/ready`) for container orchestration and uptime checks.
- Deploys are observed, not fire-and-forget: after each staging deploy, a scripted smoke pass hits the key flows (checkout, reservation, transfer, RMA) against the live environment.
- Transient CI/SSH hiccups are retried at the failed step only — the build artifacts are not rebuilt, so a network blip cannot produce a different binary.
