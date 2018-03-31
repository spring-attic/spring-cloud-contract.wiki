Spring Cloud Contract 2.0 Migration Guide

IMPORTANT: This migration guide is a work in progress

# Migrations

## `StubMode` introduction

Related to https://github.com/spring-cloud/spring-cloud-contract/issues/287.
Example in samples: https://github.com/spring-cloud-samples/spring-cloud-contract-samples/commit/b4f0d332b1ece07b90b58ee54eaddfd0d33fc8e1

TODO: Add description

## `StubsDownloaderBuilder` modification

Related to https://github.com/spring-cloud/spring-cloud-contract/pull/596

- `StubDownloaderBuilder extends ProtocolResovler`. By default the `ProtocolResolver` methods return `null`.
- `stubRunnerOptions.stubRepositoryRoot` is a `Resource` not a `String`
- `generateWireMockClientStubs` Gradle task got removed
- if folder with contracts has a subfolder called contracts, we will pick contracts from the subfolder