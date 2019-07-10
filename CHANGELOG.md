# Changelog


## 2018-03-09
- Bump the CI image to use the latest stable runner version

## 2018-03-10
- Bump the Docker base image to get the latest security patches

## 2018-03-13
- Fix the off-by-one error in the date range iterator

## 2018-03-14
- Bump the CI image to use the latest stable runner version

## 2018-03-15
- Simplify the build script by using the same steps for dev and prod

## 2018-03-16
- Refactor config loading into a separate module for better testability

## 2018-03-18
- Clean up leftover code from the previous implementation

## 2018-03-20
- Correct the logic that determined whether to use cache or not

## 2018-03-20
- Refactor config loading into a separate module for better testability

## 2018-03-20
- Fix the off-by-one error in the date range iterator

## 2018-03-20
- Remove the unused parameter that was left from an old refactor

## 2018-03-21
- Remove the deprecated wrapper and use the library API directly

## 2018-03-21
- Add integration tests for the new export endpoint

## 2018-03-21
- Implement a simple metrics endpoint for Prometheus scraping

## 2018-03-26
- Simplify the auth flow by using a single token source

## 2018-03-27
- Support environment-specific overrides via separate config files

## 2018-03-27
- Adjust buffer size for the stream reader to reduce memory usage

## 2018-03-27
- Update the deployment docs with the new environment variables

## 2018-03-28
- Support both YAML and JSON config formats for flexibility

## 2018-03-29
- Simplify error messages so they are actionable for the end user

## 2018-03-29
- Simplify the main loop by extracting request handling into a dedicated function

## 2018-03-29
- Correct the formula used for calculating the backoff delay

## 2018-04-03
- Refactor the helper to accept an optional callback for progress

## 2018-04-07
- Improve performance by caching the result of the expensive lookup

## 2018-04-07
- Fix the memory leak in the long-running worker process

## 2018-04-10
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2018-04-13
- Bump version to 1.2.0 and add changelog entry for the new features

## 2018-04-14
- Implement a simple health check endpoint for the load balancer

## 2018-04-16
- Update documentation to reflect the new API and usage examples

## 2018-04-17
- Refactor the helper to accept an optional callback for progress

## 2018-04-18
- Bump dependency to get the security fix for the reported CVE

## 2018-04-18
- Update the deployment docs with the new environment variables

## 2018-04-19
- Bump the library version and pin the dependency in requirements

## 2018-04-19
- Fix the encoding issue when reading config files with non-ASCII

## 2018-04-20
- Clean up the commented-out code that was left from debugging

## 2018-04-23
- Clean up the test fixtures and move shared data to a single file

## 2018-04-25
- Refactor the main entry point to make it easier to test

## 2018-04-26
- Adjust the batch size to reduce memory usage on large inputs

## 2018-04-26
- Adjust the queue size to prevent drops under burst traffic

## 2018-04-27
- Implement a small in-memory cache for the config to avoid re-reading

## 2018-05-01
- Handle the duplicate key case by merging the values instead of failing

## 2018-05-01
- Remove obsolete workaround now that the upstream bug is fixed

## 2018-05-03
- Remove redundant check that was already covered by the validator

## 2018-05-08
- Update the contributing guide with the new review process

## 2018-05-10
- Update README with installation steps and environment variable documentation

## 2018-05-11
- Fix race condition in the cache that could return stale data under load

## 2018-05-14
- Clean up the deprecated alias and point callers to the new name

## 2018-05-17
- Bump the library version and pin the dependency in requirements

## 2018-05-19
- Handle missing optional field in the response without raising

## 2018-05-23
- Add a comment explaining why we disable the linter on this line

## 2018-05-23
- Bump the version and tag the release in the repo

## 2018-05-24
- Implement request ID propagation for better tracing across services

## 2018-05-24
- Refactor exports so the public API is clearer and easier to use

## 2018-05-27
- Correct the formula used for calculating the backoff delay

## 2018-06-05
- Clean up leftover code from the previous implementation

## 2018-06-07
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2018-06-07
- Improve test coverage for the helpers module to above 90%

## 2018-06-08
- Update the API docs with the new query parameters and examples

## 2018-06-08
- Support passing options through the config file as well as CLI

## 2018-06-08
- Simplify the validation flow by reusing the same schema

## 2018-06-11
- Refactor the data layer to separate read and write paths

## 2018-06-18
- Update the contributing guide with the new review process

## 2018-06-19
- Fix the memory leak in the long-running worker process

## 2018-06-21
- Support loading config from multiple files with later overriding earlier

## 2018-06-22
- Fix the encoding issue when reading config files with non-ASCII

## 2018-06-25
- Clean up the TODO comments that were already addressed

## 2018-06-25
- Correct typo in the error message shown when validation fails

## 2018-06-26
- Support config reload without restart via SIGHUP or file watch

## 2018-06-26
- Refactor config loading into a separate module for better testability

## 2018-06-27
- Fix the test that was flaky due to reliance on system time

## 2018-06-29
- Simplify the config validation by using a declarative schema

## 2018-06-30
- Improve logging so we can trace requests through the pipeline in production

## 2018-06-30
- Support optional config file path via env var for easier deployment

## 2018-07-01
- Handle the duplicate key case by merging the values instead of failing

## 2018-07-02
- Clean up duplicate logic between the sync and async code paths

## 2018-07-02
- Bump dependency to get the security fix for the reported CVE

## 2018-07-03
- Fix the encoding issue when reading config files with non-ASCII

## 2018-07-04
- Support passing secrets via a separate file for security

## 2018-07-06
- Adjust the default concurrency limit based on load test results

## 2018-07-06
- Correct the default path used when no config file is specified

## 2018-07-07
- Correct the default so it matches what the documentation says

## 2018-07-10
- Clean up the formatting and run the linter on the changed files

## 2018-07-10
- Refactor the helper to accept an optional callback for progress

## 2018-07-11
- Improve logging so we can trace requests through the pipeline in production

## 2018-07-11
- Handle the case when the external service returns an empty list

## 2018-07-12
- Update the changelog with the fixes included in this release

## 2018-07-12
- Add validation for the config schema before applying settings

## 2018-07-13
- Bump the Docker base image to get the latest security patches

## 2018-07-13
- Simplify the validation flow by reusing the same schema

## 2018-07-15
- Improve the setup script to check for required tools before running

## 2018-07-17
- Simplify the main loop by extracting request handling into a dedicated function

## 2018-07-19
- Adjust the pool size to match the actual concurrency we need

## 2018-07-21
- Update the changelog with the fixes included in this release

## 2018-07-21
- Adjust the threshold so we only log when it's actually an issue

## 2018-07-26
- Adjust log level for noisy messages that were filling the logs

## 2018-07-26
- Add a unit test for the edge case when the list is empty

## 2018-07-26
- Fix the off-by-one error in the date range iterator

## 2018-07-27
- Update the API docs with the new query parameters and examples

## 2018-07-31
- Correct typo in the error message shown when validation fails

## 2018-08-02
- Refactor exports so the public API is clearer and easier to use

## 2018-08-03
- Handle the case when the external service returns an empty list

## 2018-08-04
- Simplify the config merge logic so overrides are predictable

## 2018-08-07
- Support custom headers in the client for API key or auth tokens

## 2018-08-09
- Support passing options through the config file as well as CLI

## 2018-08-09
- Fix the test that was flaky due to reliance on system time

## 2018-08-11
- Simplify the build script by using the same steps for dev and prod

## 2018-08-11
- Support environment-specific overrides via separate config files

## 2018-08-14
- Simplify the auth flow by using a single token source

## 2018-08-16
- Improve the error recovery when the database connection is lost

## 2018-08-16
- Fix incorrect type hint that was causing mypy to fail in CI

## 2018-08-16
- Add a smoke test that runs in CI to catch obvious regressions

## 2018-08-16
- Refactor the main entry point to make it easier to test

## 2018-08-17
- Handle the redirect response and follow it to get the final resource

## 2018-08-17
- Simplify the CLI by merging the two similar subcommands into one

## 2018-08-19
- Correct the comparison that was using the wrong operator

## 2018-08-20
- Refactor exports so the public API is clearer and easier to use

## 2018-08-21
- Update the license file and add the new third-party notices

## 2018-08-22
- Fix bug where the parser would hang on malformed input

## 2018-08-31
- Refactor config loading into a separate module for better testability

## 2018-09-04
- Adjust the threshold so we only log when it's actually an issue

## 2018-09-06
- Update the changelog with the fixes included in this release

## 2018-09-11
- Fix the off-by-one error in the date range iterator

## 2018-09-12
- Implement retry logic for the API client when the remote returns 5xx

## 2018-09-13
- Fix the encoding issue when reading config files with non-ASCII

## 2018-09-13
- Handle the case when the config file exists but is not readable

## 2018-09-14
- Clean up the formatting and run the linter on the changed files

## 2018-09-14
- Fix issue where empty input was not validated before passing to the parser

## 2018-09-17
- Add a comment explaining why we disable the linter on this line

## 2018-09-17
- Handle the partial write case and retry the remaining bytes

## 2018-09-17
- Remove the feature flag now that the feature is fully rolled out

## 2018-09-19
- Handle the redirect response and follow it to get the final resource

## 2018-09-19
- Handle the case when the external service returns an empty list

## 2018-09-22
- Update README with installation steps and environment variable documentation

## 2018-09-27
- Fix the test that was flaky due to reliance on system time

## 2018-09-27
- Remove redundant check that was already covered by the validator

## 2018-09-27
- Update documentation to reflect the new API and usage examples

## 2018-09-29
- Update dependencies and resolve compatibility warning from pytest

## 2018-09-30
- Fix issue where empty input was not validated before passing to the parser

## 2018-10-05
- Support optional config file path via env var for easier deployment

## 2018-03-09
- Remove obsolete workaround now that the upstream bug is fixed

## 2018-03-13
- Fix the memory leak in the long-running worker process

## 2018-03-21
- Improve logging so we can trace requests through the pipeline in production

## 2018-03-21
- Simplify the validation flow by reusing the same schema

## 2018-03-29
- Correct the default value for the feature flag in production

## 2018-04-06
- Clean up the commented-out code that was left from debugging

## 2018-04-06
- Refactor the helper to accept an optional callback for progress

## 2018-04-06
- Refactor the parser to use a proper state machine instead of regex

## 2018-04-14
- Adjust buffer size for the stream reader to reduce memory usage

## 2018-04-18
- Handle the case when the external service returns an empty list

## 2018-04-30
- Clean up the deprecated alias and point callers to the new name

## 2018-04-30
- Bump dependency to get the security fix for the reported CVE

## 2018-05-08
- Fix the off-by-one error in the date range iterator

## 2018-05-24
- Improve test coverage for the helpers module to above 90%

## 2018-05-24
- Handle the redirect response and follow it to get the final resource

## 2018-06-13
- Refactor utils to use a single source of truth for default values

## 2018-06-13
- Implement proper cleanup of resources when the process receives SIGTERM

## 2018-06-21
- Add integration test that covers the full flow from request to response

## 2018-06-25
- Correct the default path used when no config file is specified

## 2018-06-29
- Support optional config file path via env var for easier deployment

## 2018-07-11
- Refactor the parser to use a proper state machine instead of regex

## 2018-07-11
- Handle the redirect response and follow it to get the final resource

## 2018-07-19
- Bump dependency to get the security fix for the reported CVE

## 2018-07-19
- Handle the partial write case and retry the remaining bytes

## 2018-07-23
- Implement proper cleanup of resources when the process receives SIGTERM

## 2018-07-23
- Refactor utils to use a single source of truth for default values

## 2018-07-23
- Clean up debug print statements before the release

## 2018-08-16
- Adjust timeout and retry settings based on production observations

## 2018-08-20
- Refactor the main entry point to make it easier to test

## 2018-09-05
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2018-09-17
- Simplify error messages so they are actionable for the end user

## 2018-09-21
- Fix race condition in the cache that could return stale data under load

## 2018-09-21
- Fix the ordering of middleware so auth runs before the handler

## 2018-09-29
- Bump the CI image to use the latest stable runner version

## 2018-09-29
- Fix the off-by-one error in the date range iterator

## 2018-10-15
- Simplify the config merge logic so overrides are predictable

## 2018-10-15
- Refactor the client to use async context manager for the session

## 2018-10-15
- Support passing secrets via a separate file for security

## 2018-10-15
- Remove the deprecated wrapper and use the library API directly

## 2018-10-23
- Update documentation to reflect the new API and usage examples

## 2018-11-12
- Update dependencies and resolve compatibility warning from pytest

## 2018-11-16
- Remove the experimental feature that didn't make it into the release

## 2018-11-16
- Update README with installation steps and environment variable documentation

## 2018-11-20
- Implement proper backoff with jitter for the retry logic

## 2018-11-24
- Remove the temporary debug endpoint before the release

## 2018-11-28
- Improve error message when the required env var is not set

## 2018-11-28
- Correct the docstring to match the actual behavior of the function

## 2018-12-10
- Fix the encoding issue when reading config files with non-ASCII

## 2018-12-18
- Correct typo in the error message shown when validation fails

## 2018-12-18
- Add validation for the config schema before applying settings

## 2018-12-22
- Remove the temporary debug endpoint before the release

## 2018-12-26
- Remove redundant check that was already covered by the validator

## 2019-01-07
- Clean up the formatting and run the linter on the changed files

## 2019-01-11
- Update the example config with all available options and comments

## 2019-01-15
- Improve the startup time by lazy-loading the heavy modules

## 2019-01-31
- Adjust default timeout value to prevent premature connection drops

## 2019-01-31
- Correct the logic that determined whether to use cache or not

## 2019-01-31
- Clean up duplicate logic between the sync and async code paths

## 2019-02-08
- Refactor the helper to accept an optional callback for progress

## 2019-02-28
- Support loading config from multiple files with later overriding earlier

## 2019-02-28
- Implement proper cleanup of resources when the process receives SIGTERM

## 2019-02-28
- Handle connection reset by the peer without crashing the worker

## 2019-03-28
- Correct the logic that determined whether to use cache or not

## 2019-04-09
- Implement fallback to default value when config key is missing

## 2019-04-09
- Bump version to 1.2.0 and add changelog entry for the new features

## 2019-04-09
- Clean up the formatting and run the linter on the changed files

## 2019-04-17
- Improve logging so we can trace requests through the pipeline in production

## 2019-04-17
- Bump the version and tag the release in the repo

## 2019-05-15
- Simplify the build script by using the same steps for dev and prod

## 2019-05-23
- Adjust the threshold so we only log when it's actually an issue

## 2019-05-23
- Improve test coverage for the helpers module to above 90%

## 2019-05-27
- Clean up duplicate logic between the sync and async code paths

## 2019-05-27
- Update documentation to reflect the new API and usage examples

## 2019-05-27
- Simplify the auth flow by using a single token source

## 2019-05-27
- Handle the redirect response and follow it to get the final resource

## 2019-06-24
- Clean up leftover code from the previous implementation

## 2019-07-10
- Update the API docs with the new query parameters and examples

## 2019-07-10
- Refactor the helper to accept an optional callback for progress
