# Business rules as system guarantees

## Problem
A competition needs consistent deadlines, submissions and scoring, including rounds with delayed matches.

## Approach
The documented workflow uses server-controlled deadlines, explicit submission confirmation and read-only submitted predictions. Administrative results and scoring are separate operations, allowing pending results to be represented without treating them as completed.

## Engineering value
Explicit states and authorization boundaries make the competition easier to reason about and reduce accidental changes.

## Evidence boundary
The reviewed routes establish role separation, and project documentation describes the workflows and associated tests. A full service-level audit and fresh concurrency test execution remain outside this review.

[Back to GOIKOL](../README.md)
