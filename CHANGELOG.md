# Changelog

Every release of apogee-testing, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.2.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.2.0 (2026-12-29)

Needs grav 1.24.0 or later.

- `assertInvalid`, `assertValid` and `assertSeeInOrder` take their fields and texts
  written out: `assertInvalid("title", "body")`. Arrays still work.

## 0.1.2 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1.

## 0.1.1 (2026-11-25)

### Dependencies

- Uses apogee-http 0.3.0, apogee-routing 0.3.0 (from their GitHub tags).

## 0.1.0 (2026-11-20)

The first release. Needs grav 1.10.0 or newer.

- `TestClient`: requests into an HTTP kernel in the same process, with form
  and JSON bodies, headers, tokens, cookies kept between requests, redirects
  followed, and requests made as a signed-in user.
- `TestResponse`: status, body, header, cookie, JSON and validation
  assertions that chain, failing with `AssertionFailed`.
