# Testing without compromising real data

## Problem
Integration tests need realistic database behavior without risking operational records.

## Approach
The documented test environment uses a dedicated MySQL instance, synthetic records, temporary storage and separate migration and test privileges. The test procedure checks database identity before writes. CI defines the preparation, execution and cleanup of the isolated environment.

## Engineering value
Testing against MySQL preserves database-specific behavior while isolation reduces the risk of accidental writes to unrelated environments.

## Evidence boundary
The test environment and workflow are documented in the reviewed repository. This showcase does not claim a fresh successful test run or a coverage percentage.
