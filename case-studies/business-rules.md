# Scoring a round that finishes late

A round can close for predictions while some of its matches still have no result. GOIKOL keeps the confirmed submission, the recorded result and the scoring record separate.

## Decisions at the deadline

Participants review and confirm a complete set of picks. The service checks the server deadline and any existing submission when it accepts the write. Interface tests cover a review left open past the deadline and a submission already made in another session. Administrative scoring also checks authority and refuses to run while predictions are open.

## What the delayed-result test checks

The test starts with a match whose result is missing. Scoring other available results leaves that match unscored. When its result is recorded, a later calculation uses the original predictions. The test checks that an earlier scoring timestamp stays the same and that another calculation with no new result returns zero.

## Two calculations at once

A separate database test arranges two competing calculations. Its assertions check one scoring record for the prediction, one scoring audit entry and no work left for the competing calculation. These are specific scenarios in the reviewed development revision. They do not establish idempotence for every operation or behaviour under production load.

[Back to GOIKOL](../README.md)
