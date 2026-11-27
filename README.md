<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="" src="assets/header-light.svg" width="100%">
</picture>

# GOIKOL

GOIKOL is a web application for a sports prediction competition in an educational community. It combines reactive interfaces, explicit business rules and a controlled software delivery pipeline.

> Public engineering case study. The original implementation and operational configuration remain private.

## 01 — Product

Participants submit predictions and consult rankings. Administrators manage competition rounds and results. The design emphasizes explicit confirmation, server-controlled deadlines and consistent scoring.

## 02 — Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img alt="Local Docker environment. Nginx and the Laravel app share the web network. The app and MySQL share a separate data network." src="assets/architecture-light.svg" width="100%">
</picture>

The local Docker environment separates Nginx, the Laravel application runtime and MySQL. Nginx and the app share a web network. The app reaches MySQL over a separate data network. Laravel handles server-side rules and Livewire powers the reactive interface. The diagram covers the reviewed local development configuration.

## 03 — Controlled delivery

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/delivery-dark.svg">
  <img alt="CI validates the source revision, builds and inspects container images, then checks their digests in the registry." src="assets/delivery-light.svg" width="100%">
</picture>

CI validates a source revision, builds container images from that revision and inspects them. When the publication conditions are met, CI publishes to a private registry and verifies the resulting digests.

GitHub Actions recorded two successful runs on 27 November 2026. One ran the MySQL-backed Pest suite. The other also built and inspected both images, published them and checked their registry digests. The reviewed publication gate still refers to the previous repository identity. Validation under the current identity, deployment to a target host and recovery remain unverified in this showcase.

## 04 — Engineering challenges

- [From source code to traceable artifacts](case-studies/artifact-integrity.md)
- [Testing without compromising real data](case-studies/test-isolation.md)
- [Business rules as system guarantees](case-studies/business-rules.md)

## 05 — Development status

| Area | Evidence and scope |
| --- | --- |
| Application | Student and administrative routes, role checks and documented competition workflows |
| Local infrastructure | Container configuration with separate services and networks |
| Automated validation | Historical CI success with the Pest suite on isolated MySQL |
| Artifact distribution | Historical success for gated publication and digest verification. Revalidation under the current repository identity is pending |
| Deployment and recovery | Further verification required before claiming end-to-end operational readiness |

This case study covers a reviewed development snapshot and historical CI runs. Institutional authentication and production readiness are outside the verified scope.

## 06 — Technology

PHP · Laravel · Livewire · Flux UI · MySQL · Tailwind CSS · Vite · Pest · Docker · Nginx · GitHub Actions · GHCR

---

Developed by [Beñat Martín Ulanga](https://github.com/beinatmartin).

*Independent by Design.*
