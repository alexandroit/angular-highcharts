# Changelog

## 22.1.10 - 2026-12-18

- Development and build dependencies moved to fixed releases: `css-what` 8.1.0 (CVE-2026-141401), `vite` 8.4.4 (CVE-2026-140097).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 6).

## 22.1.9 - 2026-11-05

- Update the runtime and current Angular 22 documentation to the published `@stackline/tslib@1.1.0`, based on upstream tslib 2.9.1.
- Preserve Angular 22 peer compatibility and historical documentation lines.

## 22.1.8 - 2026-11-04

- Refresh the current framework and compatible build/test dependencies.
- Validate normal installs, updates, and the maintained documentation with zero known npm audit vulnerabilities.
- Synchronize the current package documentation and release metadata.

All notable changes to `@stackline/angular-highcharts` are documented here.

## Unreleased

## 22.1.4 - 2026-09-28

- Adopt maintained Stackline aliases for tslib and the development documentation server, retaining import names and public Angular/Highcharts peer contracts.
- Validate the compiled tarball in the Angular 22 browser application before publication, then pin published documentation to the exact registry artifact.
- Publish the tested CI artifact with provenance and an immutable GitHub release.

## 22.1.3 - 2026-09-28

- Organize package documentation, preserve examples and compatibility guidance, and add verified Stackline community links.
- Add precise Stackline discovery metadata and standardize GitHub release tooling on Node 24.20.0 and npm 11.19.0.
- Fail closed on registry lookup errors and use the reviewed GitHub artifact workflow for public npm releases.
- Patch vulnerable development and documentation dependencies within their existing compatible ranges.


- Classified non-current documentation families as compatibility fixtures while
  keeping the maintained framework line buildable and audited.
- Classified the superseded Angular CLI and webpack examples as archived source
  fixtures; the Angular 22 browser contract remains the maintained example.
- Moved exact-version dependency records to `package.fixture.json`, repaired
  their validators, and added an offline catalog contract to keep historical
  metadata out of active dependency alerts.

## 22.1.2 - 2026-08-30

- Validate the Angular 22 package and live application with Highcharts 13.0.2.
- Extend the Highcharts peer ceiling to 13.0.2 without changing the Angular,
  wrapper, module, or TypeScript API.
- Require a clean production peer closure with no install warnings and zero
  known npm audit findings.

## 22.1.1 - 2026-08-19

- Validate the current package line with Angular 22.1.3, Angular CLI 22.1.5, ng-packagr 22.1.1, and Highcharts 13.0.1.
- Extend the tested Highcharts peer ceiling to 13.0.1 while preserving the existing Angular and wrapper APIs.
- Ignore `__proto__`, `prototype`, and `constructor` during recursive option merging to prevent prototype pollution from untrusted option objects.
- Replace the obsolete Karma/SystemJS test toolchain with deterministic Node tests, package checks, and a real-browser documentation contract.
- Document the Highcharts 13 module and rendering migration notes that can affect application-owned chart options.
- Add reproducible GitHub Actions builds and canonical release artifacts.

## 22.0.1 - 2026-06-20

- Update the Angular 22 validation patch line and preserve the Angular-versioned package family.
