# Testing the competition on MySQL

A test that submits predictions or awards points needs permission to write. Giving the test runner that permission makes the choice of database part of the test design.

## Before a write

The reviewed test setup uses a dedicated MySQL instance, synthetic records and temporary storage. It checks the target database identity before migration. The migration account prepares the schema. The test account has the narrower privileges needed to read and change test records. Isolation tests check that the test account cannot read development tables or write to unrelated schemas.

## What the suite exercises

The Pest suite covers deadlines and confirmation as well as delayed results, repeat calculations and selected concurrent writes. These checks exercise the database behaviour used by the application. In the historical CI jobs, the MySQL test step and its cleanup both completed successfully. The validation log for the distribution run recorded 236 passing tests.

This is evidence for the reviewed snapshot. A fresh run under the current repository identity and acceptance on the target host are still pending.

[Back to GOIKOL](../README.md)
