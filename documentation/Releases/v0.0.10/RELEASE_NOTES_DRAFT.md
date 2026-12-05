# FunctionGeneratorESP32 v0.0.10 — Release notes (draft)

> **NOT PUBLISHED — release preparation only.** This document is not an
> approved, licensed, hardware-qualified release announcement. Do not publish
> a stable GitHub Release until issue #47 is satisfied and an approved,
> license-containing candidate is independently verified.

## Overview

FunctionGeneratorESP32 provides a web-controlled function generator for the
classic ESP32 DevKit, with two individually configurable DAC outputs and a
browser-based waveform preview. The repository also includes a multichannel
oscilloscope interface and standalone/ADC example build targets.

The web interface is embedded in the device firmware and uses the **same
firmware version**, rather than an independent webpage version.

## Functionality represented in the repository

- Two independently configurable output channels with enable/disable controls.
- Embedded browser UI for waveform controls, waveform previews and device state.
- Scope interfaces for analog and digital signal capture where supported by
  the selected firmware target and connected hardware.
- Startup behavior designed to keep generator outputs disabled until enabled.
- Build targets for classic ESP32 and ESP32-S2 firmware sketches, plus the
  `web-esp32dev` PlatformIO target.

Supported behavior and board-specific limitations are documented in
`firmware/functiongenerator_web/README.md`. These are descriptive
capabilities, **not a claim that this candidate passed hardware qualification**.

## Build and release engineering

The repository now includes:

- A single root `VERSION` synchronized with embedded firmware identifiers.
- Semantic-version impact labels and automated changelog updates.
- Python, Node.js and compilation checks in GitHub Actions.
- Repeatable release candidate builds, build reports, a manifest and SHA-256
  integrity verification.
- Release-verifier regression tests and checks for approval, licensing,
  source-commit provenance and package integrity.
- A draft-only official-release workflow after authorization.

These repository and workflow improvements are documented by PRs
[#44](https://github.com/nk25719/FunctionGeneratorESP32/pull/44),
[#45](https://github.com/nk25719/FunctionGeneratorESP32/pull/45),
[#46](https://github.com/nk25719/FunctionGeneratorESP32/pull/46) and
[#48](https://github.com/nk25719/FunctionGeneratorESP32/pull/48).
They should not be mistaken for a dated list of firmware features newly
introduced specifically in v0.0.10.

## Candidate history and verification

Initial candidate `v0.0.10-rc.1` was built from source commit
`2dd7d3fa2bdd833874f5fc276140d6cda9bb74ad` in GitHub Actions run
[46059138102](https://github.com/nk25719/FunctionGeneratorESP32/actions/runs/46059138102).

That archive passed ZIP integrity, external SHA-256 and all 29 internal
checksum checks (bench/operator terminal evidence previously supplied).

**This initial candidate cannot yet be promoted:** it does not include an
approved distribution license. After licensing is resolved, generate a fresh
candidate from the approved source and associate all hardware results with
that *specific* candidate.

## Required for stable publication

- [ ] Confirm copyright-holder permissions, publish authorized `LICENSE`
      and required attribution/notices.
- [ ] Build a fresh candidate that contains those licensing files.
- [ ] Record tested board and firmware target, measurement instruments,
      actual expected/measured values and deviations.
- [ ] Verify startup-off, both channels, frequency/amplitude behavior,
      Wi-Fi/web controls, persistence, electrical limits and applicable
      capture/fault paths.
- [ ] Complete independent documentation/license review and authorized
      release approval, linked to exact source commit, run ID, ZIP hash and
      evidence in `APPROVAL.json`.
- [ ] Review the generated tag and draft GitHub Release before manual
      publication.

## Intended use and limitations

Prototype and engineering-laboratory use only. Do not connect directly to a
patient or use as a clinical medical device without the relevant independent
engineering, safety, regulatory and clinical validation.

For the current release-readiness checklist and decision record, see
[issue #47](https://github.com/nk25719/FunctionGeneratorESP32/issues/47).
