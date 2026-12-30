<!-- SPDX-License-Identifier: MIT -->
# CLAUDE.md – konversacio apps

Rules for working in this repository. This file is public: nothing personal goes here.

## What this is

The apps of konversacio – one Flutter app for macOS, iOS, Linux, Android and Windows. A falkOSS project. The README has
the purpose and the licence boundary; there is no app yet.

## Principles

- **Everything included:** one edition, every feature free; no paid tiers, licence keys or unlocks.
- **No telemetry.** Only connections that are technically needed or that users start themselves.
- **On the open interface only:** konversacio's API (`api/openapi.json`, MIT) or an MIT SDK – never code of konversacio's
  program, which is AGPL.
- The same functions on every platform; mobile can do what desktop can.
- Platforms as in falkoss/starterpack `docs/practices.md` ("Platforms").

## Licences

- Everything here: **MIT**, an SPDX header in every own source file; REUSE checked in CI.
- App icons, once there are any, are copies from konversacio/brand under CC BY-ND 4.0 – update them by copying, never
  edit them here.

## Rules

- English in code, docs and commits; commits signed off (`git commit -s`).
- No personal data in tracked files (names, paths like `/Users/…`, hostnames, keys, passwords).
- Claims need a source; unverified statements are marked **OPEN**.
- Dependencies exact (`pubspec.lock` checked in) and at least 14 days old.

## Deviations from falkOSS practices

- `release-workflow`: there is no app yet, so nothing to release; it comes with the first app.
