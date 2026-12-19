# Security

Security here is treated as a **process**, not a checklist: the codebase went through an internal security review, every finding was fixed, and every fix was verified against the live environment with real HTTP calls. Regression tests lock the fixes in place. This document summarizes the main classes of findings and how they are handled today.

## Server-authoritative money

The earliest and most important rule: **the client is never trusted with money.**

- Order prices and currencies come from the catalog at checkout. A request claiming a unit price of `0.01` produces an order at the real price (verified live: sent `0.01`, order stored `45,999.00`).
- Deposit amounts are computed server-side from the product's configured rate.
- Refunds are capped at the amount actually paid; RMA quantities are capped at the ordered quantity.
- Overpayment is rejected at the domain level.

## Authorization: two gates on every path

1. **Role gate** — controllers declare which roles may call an endpoint (warehouse staff cannot approve refunds; customers cannot see the operations panel).
2. **Tenant gate** — services verify the specific row belongs to the caller's company (or, for customers, to the caller personally). A foreign row behaves as if it does not exist (*not found*), so its existence is not even confirmed.

The tenant gate is uniform across orders, customers, inventory, transfers, production, RMA, fulfillment, payments and the audit trail. This was verified live with two tenants: company A's staff receive `404` for company B's stock and `422` when trying to produce into company B's warehouse.

Cross-tenant *references* are validated too: you cannot create a transfer or production order pointing at another company's warehouse or product, even if you know its ID.

## Ownership beyond tenancy

Some resources belong to a person, not a company:

- A courier can only advance **their own** deliveries.
- A customer sees only their own orders, addresses and payment labels; guests prove order ownership with the order's guest token (RMA, order lookup).
- Order timelines are visible to the order's company, the order's customer, or an admin — nobody else.

## Concurrency as a security property

Race conditions can be abused, so the two money/stock-critical races are closed structurally:

- **Stock**: reservation is one conditional `UPDATE` — two racing checkouts cannot both take the last unit.
- **Payments**: the `Pending → Succeeded/Failed` transition is *claimed* with one conditional `UPDATE`; a double confirmation applies its effects exactly once.

## Platform hardening

- **JWT**: outside of local development, the signing key must be supplied through environment configuration and meet a minimum length — otherwise the application refuses to start (fail-fast beats a silently weak default).
- **Rate limiting**: fixed-window limits on the auth endpoints (brute-force) and per-IP limits on the anonymous checkout/payment endpoints (abuse).
- **Error responses**: internal exception details are logged but never returned; clients get generic messages plus stable, machine-readable error codes.
- **Secrets**: never committed. Configuration files with real values live only on the servers and in CI secrets; the repository carries placeholders. Deployment syncs exclude them.
- **PCI scope**: no card data is stored — saved payment methods keep a label, brand and last-4 only.
- **Auditability**: the activity trail (see [operations](operations.md)) records every consequential action with its actor, atomically with the action itself.

## Runtime and container hardening

The application layers above assume the process they run in is trustworthy. The deployment does not take that for granted:

- **Patched runtime.** The frontend runs Next.js 16.3.8 with React 19.2.8, which include the fix for the React Server Components remote-code-execution flaw (CVE-2025-55182). Every deploy builds with `--pull`, so security fixes in the Node, .NET and OS base images arrive without a manual step.
- **No root inside containers.** The frontend runs as a dedicated unprivileged user; the API runs as the non-root user that ships with the .NET runtime image.
- **Read-only filesystems.** In the frontend and API containers the root filesystem is mounted read-only; only `/tmp` and the Next.js cache are writable, in memory. Code that gets executed inside a container cannot install tools or leave files behind.
- **Nothing to escalate to.** Both application containers drop all Linux capabilities, set `no-new-privileges` and cap the number of processes.
- **Segmented networks.** The frontend and API share one network; the API and SQL Server share another that is marked internal (no route to the internet). The frontend cannot reach the database at all, and the database has no host port. Containers listen on `127.0.0.1` only — nginx is the single public entry point.
- **Pinned database version.** SQL Server runs on a fixed cumulative-update tag instead of `latest`, so upgrades are deliberate and reviewable.
- **Fail-fast secrets.** The stack refuses to start when a required secret is missing, instead of falling back to an empty value. `.env` files are excluded from Docker build contexts, so a secret can never end up inside an image.
- **Less fingerprinting.** The `X-Powered-By` header is switched off.

## Honest notes

- The demo signs visitors in with one click to shared role accounts — it exists to be explored. Those accounts are read-only, and production onboarding would replace seeded users entirely.
- Payments are simulated; integrating a real PSP adds its own hardening steps (webhook signature verification, idempotency keys), which the current pending→claim→effects flow is already shaped for.
