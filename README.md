<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="GOIKOL — Engineering beyond the application" src="assets/header-light.svg" width="100%">
</picture>

# Engineering beyond the application.

GOIKOL is a web application for a sports prediction competition in an educational community. It combines reactive interfaces, explicit business rules and a controlled software delivery pipeline.

> Public engineering case study. The original implementation and operational configuration remain private.

## 01 — Product

Participants submit predictions and consult rankings. Administrators manage competition rounds and results. The design emphasizes explicit confirmation, server-controlled deadlines and consistent scoring.

## 02 — Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg"><img alt="Conceptual local container architecture" src="assets/architecture-light.svg" width="100%"></picture>

The local container environment separates the web server, application runtime and database. Laravel and Livewire provide server-side application logic and reactive interfaces. This diagram describes the local environment, not the production network topology.

## 03 — Controlled delivery

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/delivery-dark.svg"><img alt="Source revision, validation, build, inspection and private registry" src="assets/delivery-light.svg" width="100%"></picture>

The CI workflow defines automated validation, builds from the validated revision, artifact inspection and explicitly gated publication to a private container registry. Immutable digests and revision metadata support traceability. Workflow implementation is distinct from successful execution in a target environment.

## 04 — Engineering challenges

- [From source code to traceable artifacts](case-studies/artifact-integrity.md)
- [Testing without compromising real data](case-studies/test-isolation.md)
- [Business rules as system guarantees](case-studies/business-rules.md)

## 05 — Development status

| Area | Evidence and scope |
| --- | --- |
| Application | Student and administrative routes, role checks and documented competition workflows |
| Local infrastructure | Container configuration with separate services and networks |
| Automated validation | CI workflow and documented isolated MySQL test environment |
| Artifact distribution | Gated publication and digest verification defined in CI |
| Deployment and recovery | Further verification required before claiming end-to-end operational readiness |

This case study reflects a reviewed remote development snapshot. It does not claim production readiness, completed institutional authentication, or independently verified end-to-end deployment and recovery.

## 06 — Technology

PHP · Laravel · Livewire · Flux UI · MySQL · Tailwind CSS · Vite · Pest · Docker · Nginx · GitHub Actions · GHCR

---

Developed by [Beñat Martín Ulanga](https://github.com/beinatmartin).

*Independent by Design.*
