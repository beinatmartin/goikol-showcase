# Testing without compromising real data

## Problem
Integration tests need realistic database behavior without risking operational records.

## Approach
The documented test environment uses a dedicated MySQL instance, synthetic records, temporary storage and separate migration and test privileges. The test procedure checks database identity before writes. CI defines the preparation, execution and cleanup of the isolated environment.

## Engineering value
Testing against MySQL preserves database-specific behavior while isolation reduces the risk of accidental writes to unrelated environments.

## Evidence boundary
Historical CI records from 27 November 2026 show the MySQL-backed Pest suite and cleanup steps succeeding in both runs. This review inspected those records. A fresh run under the current repository identity remains unverified.

[Back to GOIKOL](../README.md)
