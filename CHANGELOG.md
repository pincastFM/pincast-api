# Changelog

Each release of `@pincast/api`, newest first. The README's Versions section explains what a patch, a minor and a major mean for this package. There are no dates here because npm keeps them.

## 0.2.0

Built from version 1.1.0 of the Placecard registry's API file.

### Added

- `postTestApp` returns `terms`, the address of the developer terms the test app runs under.

### Changed

- The API file now says to send `at` with every collect. A collect sent again with the same `at` changes nothing. Without `at`, Placecard uses its own clock, so each resend counts as another collect.

### Fixed

- `@pincast/api/resend-queue` gives a collect kept without `at` the time it was kept, so a collect sent again later still counts once, at the time it happened.
- `@pincast/api/mock` answers `putSet`, `getSet`, `getCollects` and `postClaim` with the set the call named. It used to answer with the example set's name.

## 0.1.0

The first release, built from version 1.0.0 of the Placecard registry's API file.

### Added

- A client with one method for each of the API file's 8 calls: `putSet`, `getSet`, `postCollect`, `getCollects`, `postClaim`, `postPerson`, `getApps` and `postTestApp`.
- Types generated from the API file. The file itself ships in the package as `@pincast/api/openapi.json`.
- An `Idempotency-Key` on each of the three writes, which stays the same through the client's own retries.
- Retries that wait on `Retry-After` for `rate_limited`, `quota_exceeded` and `signin_check_unavailable`, up to 60 seconds at a time unless you set `maxRetryWait`.
- `PincastError`, which carries the status, code, field, fix and kind of each refusal.
- A refusal of every key, test or live, when the client runs in a web page.
- Helpers for test people: `testPerson`, `testActor`, `isTestPerson`, `isTestKey` and `keyInfo`.
- `@pincast/api/resend-queue`, an optional queue that keeps each collect until Placecard has it.
- `@pincast/api/mock`, a local registry built from the API file, for your own tests.
