# From source code to traceable artifacts

## Problem
A container tag alone does not establish which validated source revision produced an image.

## Approach
The reviewed CI workflow ties validation to a specific commit, builds from that revision, records OCI revision metadata and checks the resulting images. Publication is explicitly gated and targets a private registry. Registry digests and image configuration identities are checked after publication.

## Engineering value
Traceability, reproducible source selection and controlled release authorization reduce ambiguity between tested code and distributed artifacts. A digest identifies content; it does not by itself establish publisher trust.

## Historical CI evidence
On 27 November 2026, GitHub Actions recorded one successful validation run and one successful validation and distribution run. The latter recorded successful steps for the MySQL-backed Pest suite, building and inspecting both images from the validated revision, publishing them to the private registry and checking their digests.

## Evidence boundary
The reviewed publication gate still names the previous repository identity. Repeating the workflow under the current identity requires separate verification. Deployment acceptance, signed deployment manifests and recovery on a target host are outside the scope of these CI runs.

[Back to GOIKOL](../README.md)
