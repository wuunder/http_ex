# Changelog

## v0.2.9 (2026-12-24)

### Changes

- Combine HTTP and method spans into one.

## v0.2.7 (2026-04-28)

### Bug Fixes

- Handle Finch.TransportError and Finch.HTTPError.

## v0.2.7 (2026-04-28)

### Bug Fixes

- Check if the response body is binary before tracing it with open telemetry.

## v0.2.6 (2025-08-15)

### Bug Fixes

- Fix expect_request! when multiple requests are made to the same URL with different bodys.
    When a `:body` matcher is used, the matcher is now prefering that over Expectations that omitted this.

## v0.2.5 (2025-08-15)

### Bug Fixes

- Fixed `http_client`  option not being allowed in `expect_request!`

## v0.2.4 (2025-08-15)

### Bug Fixes

- Fixed `stacktrace`  option not being allowed in `expect_request!`

## v0.2.3 (2025-07-22)

### Bug Fixes

- Fixed `max_calls` and `min_calls` options not being respected in `expect_request!`

## v0.2.2 (2025-04-30)

### Bug Fixes

- When testing with an `expect_request!`, `expect_body: {json_as_string, :json}` now returns the diff as 
  Map in the assertion. Which makes differences easier to spot.

## v0.2.1 (2025-04-30)

### Bug Fixes

- Unzip the body when the content-encoding states is gzipped for the client httpoison

## v0.2 (2025-04-23)

### Bug Fixes

- Fixed a bug where the export logging would sometimes trigger twice 
  instead of once.

## v0.1 (2025-03-03)

First release
