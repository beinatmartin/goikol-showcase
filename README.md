# GOIKOL

**Fair competition. Reliable software.**

GOIKOL is a sports prediction app for an educational community. Participants submit their picks and follow the standings. The interesting part comes when the fixture list stops going to plan.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="720" alt="">
</picture>

## 01 — Why GOIKOL exists

A participant should be able to answer two questions at a glance. Are my predictions in? Which results have counted? For the organiser, those answers depend on three separate records: the picks a participant confirmed, the results that have come in, and the matches that have been scored.

## 02 — A postponed match

Imagine three matches in a round. Everyone confirms their picks before the deadline. Two matches finish on Saturday. The third is postponed.

The organiser saves the two results, then runs scoring. The third match stays pending. When its result arrives, the organiser saves it and runs scoring again. The original picks still apply. The first two matches keep their points.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/matchday-dark.svg">
  <img src="assets/matchday-light.svg" width="580" alt="Illustrative round. First calculation: score A and B, wait for C. Later calculation: skip A and B, score C.">
</picture>

In the reviewed test, the later calculation processed the outstanding result. Repeating it immediately afterwards processed nothing. [Read the scoring case study](case-studies/business-rules.md).

## 03 — Engineering the rules

- **Before submission.** A participant reviews the full set of predictions and explicitly confirms it. The server checks the deadline at submission, even if the review screen was opened earlier.
- **After confirmation.** The submitted picks are read-only. A second submission cannot replace the first through the reviewed workflow.
- **After the deadline.** An administrator records results and requests scoring. A match becomes eligible when it has a saved result and is still unscored. A missing result stays pending, including when other matches in the same round have counted.

Laravel enforces the rules on the server. Livewire supplies the participant and administrator interfaces.

## 04 — Testing safely

The tests need a real database engine to exercise transactions and competing writes. CI starts a dedicated MySQL test environment with synthetic records. The setup checks the database identity before migration and uses separate privileges for migrations and tests. Cleanup runs after the suite. [Read the test isolation case study](case-studies/test-isolation.md).

## 05 — From source to artifact

Two records help trace a release. The source revision identifies the code that passed validation. The registry digest identifies the image content that was published. The workflow builds from the validated revision, checks the revision metadata in the images and checks their digests after gated publication.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/delivery-dark.svg">
  <img src="assets/delivery-light.svg" width="580" alt="The build starts at the validated revision. After publication, the registry digest locates the image whose configuration is checked against the local build.">
</picture>

On 27 November 2026, two historical CI runs passed validation. One also built, inspected and published the images to a private registry. [Read the artifact integrity case study](case-studies/artifact-integrity.md).

## 06 — What works, what remains

**Reviewed development snapshot.** The application implements participant submissions, administrative results and scoring, and standings. The MySQL suite covers the delayed-result scenario and specific competing writes. The local container setup separates Nginx, the Laravel runtime and MySQL.

**Still to verify.** The reviewed publication gate refers to the former repository identity. A run under the current identity is pending. The historical registry checks stop at artifact distribution. Deployment, availability and recovery on the target host remain unverified, as does completion of institutional authentication.

## 07 — Closing

If a match moves to Tuesday, a participant should be able to put their predictions away on Saturday and come back to a ranking they understand. Keeping that promise starts with remembering exactly what they submitted and exactly which results have counted.

[Beñat Martín Ulanga](https://github.com/beinatmartin)

Independent by Design. Human by Purpose.
