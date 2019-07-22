Home Assistant for Apple Platforms
=================

[![TestFlight Beta invite](https://img.shields.io/badge/TestFlight-Beta-blue.svg)](https://www.home-assistant.io/ios/beta/)
[![Download on the App Store](https://img.shields.io/itunes/v/1099568401.svg)](https://itunes.apple.com/app/home-assistant-open-source-home-automation/id1099568401)
[![GitHub issues](https://img.shields.io/github/issues/home-assistant/iOS.svg?style=flat)](https://github.com/home-assistant/iOS/issues)
[![License Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-green.svg?style=flat)](https://github.com/home-assistant/iOS/blob/master/LICENSE)

## Getting Started

Home Assistant uses Bundler, Homebrew, and SPM to manage build dependencies. You'll need Xcode 27.0 (or later), currently a beta, which you can download from [Apple Developer Downloads](https://developer.apple.com/download/). You can get the app running using the following commands:

```bash
git clone https://github.com/home-assistant/iOS.git
cd iOS

# Install the Ruby tooling (Fastlane) using one of the following.
# Swift Package Manager dependencies are resolved automatically by Xcode.

## install ruby via homebrew, use that
brew install ruby@$(cut -d. -f1-2 .ruby-version)
$(brew --prefix)/opt/ruby@$(cut -d. -f1-2 .ruby-version)/bin/bundle install

## install ruby via rbenv, use that
brew install rbenv ruby-build
rbenv install
bundle install

## install ruby via mise, use that
brew install mise
mise install
bundle install
```

Once this completes, you can launch  `HomeAssistant.xcodeproj` and run the `App-Debug` scheme onto your simulator or iOS device.

## Testing just the frontend

To just test the [frontend](https://github.com/home-assistant/frontend), you can use a simulator version built by our GitHub actions.

1. Install Xcode from the [App Store](https://developer.apple.com/download/) making sure it's at least the version noted above. You do not need to install or run anything else.
2. Launch the simulator at `/Applications/Xcode.app/Contents/Developer/Applications/Simulator.app` or in Xcode under the Xcode menu > Open Developer Tool.
3. Open a simulator under File > Open Simulator. You can install older versions of iOS in Xcode's Components preferences.
4. Download a simulator build from the [the GitHub action](https://github.com/home-assistant/iOS/actions/workflows/ci.yml?query=branch%3Amaster) under "Artifacts."
5. Drag the result `.app` on drop it on top of the simulator.
6. Locate the app on the home screen and click it to launch.

The simulator behaves different than you might expect:

| Action | Effect |
| -- | -- |
| Click | Tap |
| Click & drag | Scroll |
| Hold ⌥ | Add a second touch point |
| Hold ⇧⌥ | Move both touch points |
| ⌘←, ⌘→ | Rotate |
| ⌘S | Take screenshot |
| ⌘R | Record video |
| ⌘K | Toggle software keyboard |

You can now debug the WebView in this simulator build using Safari's Web Inspector:

1. Make sure "Show Develop menu in menu bar" is enabled in Safari's Advanced preferences.
2. Under the Develop menu, expand the "Simulator" menu for the simulator you've opened.
3. Choose the WebView you want to inspect. A new window will open.

## Code Signing

Although the app is set up to use Automatic provisioning for Debug builds, you'll need to customize a few of the options. This is because the app makes heavy use of entitlements that require code signing, even for simulator builds.

Edit the file `Configuration/HomeAssistant.overrides.xcconfig` (which will not exist by default and is ignored by git) and add the following:

```bash
DEVELOPMENT_TEAM = YourTeamID
BUNDLE_ID_PREFIX = some.bundle.prefix
```

Xcode should generate provisioning profiles in your Team ID and our configuration will disable features your team doesn't have like Critical Alerts. You can find your Team ID on Apple's [developer portal](https://developer.apple.com/account); it looks something like `ABCDEFG123`.

## Code style

Linters run as part of Pull Request checks. Additionally, some linting requirements can be autocorrected.

```bash
# checks for linting problems, doesn't fix
bundle exec fastlane lint
# checks for linting problems and fixes them
bundle exec fastlane autocorrect
```

To run `autocorrect` automatically before each commit, install the git pre-commit hook once:

```bash
bundle exec fastlane install_git_hooks
```

In the Xcode project, the autocorrectable linters will not modify your source code but will provide warnings. This project uses several linters:

- [SwiftFormat](https://github.com/nicklockwood/SwiftFormat)
- [SwiftLint](https://github.com/realm/swiftlint) (for things SwiftFormat doesn't automate)
- [Rubocop](https://rubocop.org) (largely for Fastlane)
- [YamlLint](https://yamllint.readthedocs.io/en/stable/index.html) (largely for GitHub Actions)

## Continuous Integration

We use [Github Actions](https://github.com/home-assistant/iOS/actions) alongside [Fastlane](https://fastlane.tools/) to perform continuous integration both by unit testing and deploying to [App Store Connect](https://appstoreconnect.apple.com). Mac Developer ID builds are available as an artifact on every build of master.

### Environment variables

Fastlane scripts read from the environment or `.env` file for configuration like team IDs. See [`.env.sample`](https://github.com/home-assistant/iOS/blob/master/.env.sample) for available values.

### Deployment

Although all the deployment is done through Github Actions, you can do it manually through [Fastlane](https://github.com/home-assistant/iOS/blob/master/fastlane/README.md):

### Deployment to App Store Connect

```bash
# creates the builds and uploads to the app store
# each save their artifacts to build/
bundle exec fastlane mac build
bundle exec fastlane ios build
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## LICENSE

Apache-2.0

## Credits

The format and some content of this README.md comes from the [SwipeIt](https://github.com/ivanbruel/SwipeIt) project.

[![Home Assistant - A project from the Open Home Foundation](https://www.openhomefoundation.org/badges/home-assistant.png)](https://www.openhomefoundation.org/)

- Bump the library version and pin the dependency in requirements

- Add a unit test for the edge case when the list is empty

- Simplify the build script by using the same steps for dev and prod

- Simplify the build script by using the same steps for dev and prod

- Improve test coverage for the helpers module to above 90%

- Update the example config with all available options and comments

- Refactor error handling to use a custom exception hierarchy

- Add proper error handling for invalid config so the app doesn't crash on startup

- Improve the startup time by lazy-loading the heavy modules

- Adjust log level for noisy messages that were filling the logs

- Improve error message when the required env var is not set

- Simplify the auth flow by using a single token source

- Update the example config with all available options and comments

- Improve error message when the required env var is not set

- Correct the formula used for calculating the backoff delay

- Support passing secrets via a separate file for security

- Support passing secrets via a separate file for security

- Improve the default config so it works out of the box for dev

- Add a small delay between retries to avoid thundering herd

- Support both YAML and JSON config formats for flexibility

- Implement a simple metrics endpoint for Prometheus scraping

- Simplify the auth flow by using a single token source

- Refactor the parser to use a proper state machine instead of regex

- Handle the case when the external service returns an empty list

- Support custom headers in the client for API key or auth tokens

- Implement request ID propagation for better tracing across services

- Bump the tool version and update the pre-commit hook config

- Refactor the client to use async context manager for the session

- Remove redundant check that was already covered by the validator

- Simplify the build script by using the same steps for dev and prod

- Fix bug where the parser would hang on malformed input

- Correct the comparison that was using the wrong operator

- Adjust the pool size to match the actual concurrency we need

- Refactor error handling to use a custom exception hierarchy

- Remove deprecated CLI flag and update docs to use the new option

- Bump dependency to get the security fix for the reported CVE

- Update README with installation steps and environment variable documentation

- Improve the startup time by lazy-loading the heavy modules

- Implement proper cleanup of resources when the process receives SIGTERM

- Add a small delay between retries to avoid thundering herd

- Support optional config file path via env var for easier deployment

- Improve test coverage for the helpers module to above 90%

- Improve the default config so it works out of the box for dev

- Refactor the main entry point to make it easier to test

- Handle missing optional field in the response without raising

- Add a unit test for the edge case when the list is empty

- Refactor config loading into a separate module for better testability

- Refactor the main entry point to make it easier to test

- Add integration test that covers the full flow from request to response

- Fix incorrect type hint that was causing mypy to fail in CI

- Fix the memory leak in the long-running worker process

- Handle the redirect response and follow it to get the final resource

- Bump the CI image to use the latest stable runner version

- Clean up the formatting and run the linter on the changed files

- Add validation for the config schema before applying settings

- Correct the formula used for calculating the backoff delay

- Improve error message when the required env var is not set

- Support passing secrets via a separate file for security

- Handle the redirect response and follow it to get the final resource

- Support both YAML and JSON config formats for flexibility

- Simplify the CLI by merging the two similar subcommands into one

- Remove the experimental feature that didn't make it into the release

- Implement basic rate limiting to avoid overwhelming the downstream service

- Remove the deprecated wrapper and use the library API directly

- Clean up the test fixtures and move shared data to a single file

- Simplify the auth flow by using a single token source

- Fix race condition in the cache that could return stale data under load

- Correct the default so it matches what the documentation says

- Remove deprecated CLI flag and update docs to use the new option

- Remove the unused parameter that was left from an old refactor

- Bump the CI image to use the latest stable runner version

- Simplify the main loop by extracting request handling into a dedicated function

- Correct typo in the error message shown when validation fails

- Clean up unused imports and fix formatting to match the project style guide

- Handle edge case when the response body is empty but status is 200

- Fix the test that was flaky due to reliance on system time

- Improve the CLI help text so it's clear how to use each option

- Fix bug where the parser would hang on malformed input

- Simplify the auth flow by using a single token source

- Implement basic rate limiting to avoid overwhelming the downstream service

- Remove the temporary debug endpoint before the release

- Improve logging so we can trace requests through the pipeline in production

- Fix the encoding issue when reading config files with non-ASCII

- Update the contributing guide with the new review process

- Implement a simple health check endpoint for the load balancer

- Add a unit test for the edge case when the list is empty

- Implement a simple health check endpoint for the load balancer

- Improve performance by caching the result of the expensive lookup

- Implement a small in-memory cache for the config to avoid re-reading

- Support passing secrets via a separate file for security

- Support environment-specific overrides via separate config files

- Fix bug where the parser would hang on malformed input

- Fix race condition in the cache that could return stale data under load

- Fix the encoding issue when reading config files with non-ASCII

- Support loading config from multiple files with later overriding earlier

- Improve the startup time by lazy-loading the heavy modules

- Bump the library version and pin the dependency in requirements

- Support passing secrets via a separate file for security

- Support config reload without restart via SIGHUP or file watch

- Fix the ordering of middleware so auth runs before the handler

- Bump the CI image to use the latest stable runner version

- Refactor the helper to accept an optional callback for progress

- Implement request ID propagation for better tracing across services

- Update the changelog with the fixes included in this release

- Refactor the helper to accept an optional callback for progress

- Remove hardcoded credentials and move to env-based configuration

- Add a comment explaining why we disable the linter on this line

- Refactor the client to use async context manager for the session

- Fix the encoding issue when reading config files with non-ASCII

- Remove the deprecated wrapper and use the library API directly

- Remove the temporary debug endpoint before the release

- Remove the unused parameter that was left from an old refactor

- Clean up the TODO comments that were already addressed

- Remove the temporary debug endpoint before the release

- Handle connection reset by the peer without crashing the worker

- Add integration test that covers the full flow from request to response

- Update documentation to reflect the new API and usage examples

- Correct the default so it matches what the documentation says

- Support passing options through the config file as well as CLI

- Remove the feature flag now that the feature is fully rolled out

- Handle the partial write case and retry the remaining bytes

- Adjust buffer size for the stream reader to reduce memory usage

- Refactor the main entry point to make it easier to test

- Add integration test that covers the full flow from request to response

- Update the deployment docs with the new environment variables

- Bump dependency to get the security fix for the reported CVE

- Fix the ordering of middleware so auth runs before the handler

- Adjust the pool size to match the actual concurrency we need

- Bump the dependency to fix the compatibility issue with Python 3.12

- Clean up debug print statements before the release

- Update the contributing guide with the new review process

- Refactor the client to use async context manager for the session

- Refactor utils to use a single source of truth for default values

- Adjust log level for noisy messages that were filling the logs

- Add validation for the config schema before applying settings

- Clean up the deprecated alias and point callers to the new name

- Refactor the helper to accept an optional callback for progress

- Remove hardcoded credentials and move to env-based configuration

- Fix issue where empty input was not validated before passing to the parser

- Simplify the dependency injection so it's easier to mock in tests

- Simplify the CLI by merging the two similar subcommands into one

- Update the changelog with the fixes included in this release

- Update the deployment docs with the new environment variables

- Simplify the CLI by merging the two similar subcommands into one

- Adjust log level for noisy messages that were filling the logs

- Refactor the parser to use a proper state machine instead of regex

- Bump the Docker base image to get the latest security patches

- Adjust log level for noisy messages that were filling the logs

- Update README with installation steps and environment variable documentation

- Simplify the dependency injection so it's easier to mock in tests

- Update the API docs with the new query parameters and examples

- Adjust the batch size to reduce memory usage on large inputs

- Correct the docstring to match the actual behavior of the function

- Correct the default so it matches what the documentation says

- Implement proper cleanup of resources when the process receives SIGTERM

- Update the example config with all available options and comments

- Simplify the auth flow by using a single token source

- Support loading config from multiple files with later overriding earlier

- Bump the tool version and update the pre-commit hook config

- Update README with installation steps and environment variable documentation

- Support config reload without restart via SIGHUP or file watch

- Clean up duplicate logic between the sync and async code paths

- Simplify the build script by using the same steps for dev and prod

- Correct the docstring to match the actual behavior of the function

- Support custom headers in the client for API key or auth tokens

- Improve test coverage for the helpers module to above 90%

- Simplify the config merge logic so overrides are predictable

- Update the changelog with the fixes included in this release

- Handle the case when the config file exists but is not readable

- Remove the feature flag now that the feature is fully rolled out

- Support both YAML and JSON config formats for flexibility

- Refactor the data layer to separate read and write paths

- Improve the error recovery when the database connection is lost

- Simplify the config validation by using a declarative schema

- Update the contributing guide with the new review process

- Handle the partial write case and retry the remaining bytes

- Update dependencies and resolve compatibility warning from pytest

- Correct the timestamp format to use ISO 8601 for consistency

- Adjust the queue size to prevent drops under burst traffic

- Simplify the dependency injection so it's easier to mock in tests

- Support both relative and absolute paths for the config file

- Implement a simple health check endpoint for the load balancer

- Update the example config with all available options and comments

- Implement a small in-memory cache for the config to avoid re-reading

- Support both YAML and JSON config formats for flexibility

- Refactor utils to use a single source of truth for default values

- Implement a simple health check endpoint for the load balancer

- Add a smoke test that runs in CI to catch obvious regressions

- Update the changelog with the fixes included in this release

- Remove redundant check that was already covered by the validator

- Add integration test that covers the full flow from request to response

- Simplify error messages so they are actionable for the end user

- Correct the comparison that was using the wrong operator

- Clean up the deprecated alias and point callers to the new name

- Implement a simple metrics endpoint for Prometheus scraping

- Add a note in the README about the breaking change in 2.0

- Update dependencies and resolve compatibility warning from pytest

- Handle timeout gracefully and return a clear error to the caller

- Clean up debug print statements before the release

- Clean up leftover code from the previous implementation

- Correct the default path used when no config file is specified

- Adjust default timeout value to prevent premature connection drops

- Fix the ordering of middleware so auth runs before the handler

- Handle timeout gracefully and return a clear error to the caller

- Simplify the CLI by merging the two similar subcommands into one

- Implement proper cleanup of resources when the process receives SIGTERM

- Improve test coverage for the helpers module to above 90%

- Update the contributing guide with the new review process

- Support both YAML and JSON config formats for flexibility

- Fix the off-by-one error in the date range iterator

- Clean up unused imports and fix formatting to match the project style guide

- Implement proper cleanup of resources when the process receives SIGTERM

- Correct the timestamp format to use ISO 8601 for consistency

- Support loading config from multiple files with later overriding earlier

- Remove the temporary debug endpoint before the release

- Adjust timeout and retry settings based on production observations

- Fix race condition in the cache that could return stale data under load

- Update the license file and add the new third-party notices

- Support environment-specific overrides via separate config files

- Refactor utils to use a single source of truth for default values

- Simplify the auth flow by using a single token source

- Clean up the test fixtures and move shared data to a single file

- Fix incorrect type hint that was causing mypy to fail in CI

- Improve performance by caching the result of the expensive lookup

- Implement proper backoff with jitter for the retry logic

- Correct the docstring to match the actual behavior of the function

- Fix race condition in the cache that could return stale data under load

- Implement a small in-memory cache for the config to avoid re-reading

- Refactor error handling to use a custom exception hierarchy

- Adjust log level for noisy messages that were filling the logs

- Improve the setup script to check for required tools before running

- Refactor the helper to accept an optional callback for progress

- Clean up unused imports and fix formatting to match the project style guide

- Improve the CLI help text so it's clear how to use each option
