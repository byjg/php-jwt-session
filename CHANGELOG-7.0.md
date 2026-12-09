# Changelog - Version 7.0

> **Status: in development.** This document tracks changes landing on the `7.0` branch.
> Nothing here is released yet, and the contents may still change.

## Breaking Changes

- The session cookie is now sent with `Secure` and `SameSite=Lax`. It used to be
  hardcoded to non-`Secure`, with no `SameSite`, and neither could be configured.
  Sites served over plain HTTP lose their session unless they call
  `withSecureCookie(false)`. Use `withSameSite()` to change the `SameSite` value (GHSA-7767-cc3q-53hr).
- The JWT now carries the session context it was issued for, and `read()` rejects a
  token whose context does not match. Before, the context only changed the cookie name,
  so a token from one context (e.g. `default`) could be copied into the cookie of
  another (e.g. `admin`) and was accepted when both shared the secret and server name.
  Tokens issued before 6.0.1 have no context and are rejected, so upgrading from 6.0.0 or
  earlier ends existing sessions once; 6.0.1 tokens are accepted (GHSA-jx8j-hhgg-xfvq).

## Requirements

- PHP 8.3, 8.4, 8.5 and 8.6 are now supported: `"php": ">=8.3 <8.7"`.
  The previous `<8.6` upper bound excluded PHP 8.6, since `<8.6` is exclusive.

### ByJG dependencies

- `byjg/jwt-wrapper` is now `^7.0`.

While 7.0 is unreleased these resolve to `7.0.x-dev` from each component's
`7.0` branch, via `minimum-stability: dev` with `prefer-stable: true`.

## Toolchain

- PHPUnit updated to `^12.5`.
- Psalm is installed as `psalm/phar` instead of `vimeo/psalm`.

  `vimeo/psalm` lists the PHP versions it supports and no published release includes
  8.6, so as a dev dependency it made `composer install` fail on the 8.6 build job
  before any test ran. `psalm/phar` requires only `php ^8.2` and bundles its own
  dependencies, so it installs on every PHP version in the matrix and cannot conflict
  with the project's. Psalm itself still refuses to *run* on 8.6, which is why the
  Psalm job uses 8.5. `composer psalm` runs it.

- PHPUnit 13 is deliberately **not** used. It requires PHP `>=8.4.1`, breaking the
  8.3 floor.

## Continuous Integration

- The build matrix now includes PHP 8.6.
- The Psalm job runs on PHP 8.5.

## Forward compatibility

- `JwtSession` implements `create_sid()` and `validateId()`. PHP 9.0 requires
  both on `SessionHandlerInterface`, and PHP 8.6 raises a warning without them,
  which failed the test suite (`failOnWarning`). Behaviour is unchanged:
  `create_sid()` uses PHP's own generator, and `validateId()` reports a session
  as existing when reading it returns data -- what PHP does for a handler that
  lacks the method.

## Housekeeping

- `phpunit.xml.dist` renamed to `phpunit.xml`.
- Added the `LICENSE` file (MIT); the license was already declared in `composer.json`.
