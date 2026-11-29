# FunctionGeneratorESP32 v0.0.10 RC1 — operator functional test report

**Status:** User-reported functional verification; **not** signed hardware
qualification or an approved stable release.

| Field | Evidence |
| --- | --- |
| Tested board | Classic ESP32 DevKit |
| Device-reported firmware version | 0.0.10 |
| Candidate | `v0.0.10-rc.1` |
| GitHub Actions run | `46059138102` |
| Candidate source SHA | `2dd7d3fa2bdd833874f5fc276140d6cda9bb74ad` |
| Test report date | 2026-11-29 |
| Tester | Fork maintainer (name/sign-off pending) |
| Flash method | Three files from the verified GitHub RC1 archive, using esptool |
| Package SHA-256 | Previously verified; exact digest not inserted into this record |
| Instrument identifiers/calibration | Not reported |
| Test measurements/acceptance thresholds | Not supplied |

## Operator-reported results

The operator reported successfully flashing the GitHub-generated RC1
package to a connected classic ESP32 and subsequently confirmed that the
device was working well.

In a separate earlier test of locally compiled firmware version 0.0.10, the
operator reported checking: boot, disabled outputs on startup, both
channels, waveform shapes, frequency, amplitude, browser controls and
settings persistence. **Those local-build checks are not automatically
transferred to this RC1** without a clear retest record.

## Evidence verified independently of the hardware test

- GitHub Actions RC1 build succeeded.
- The archive's ZIP integrity and external SHA-256 passed.
- All 29 internal SHA256SUMS.txt entries passed (operator terminal output).

These facts show package integrity, not measurement accuracy.

## Outstanding test evidence and release-blocking gaps

- [ ] Identify the exact instrument used and provide measured waveform,
      frequency, amplitude and electrical limits against agreed tolerances.
- [ ] Record actual board/model revision, tester sign-off and flashing log.
- [ ] Test ADC/PWM capture or justify each N/A where unsupported.
- [ ] Retest any required capabilities for a **new license-complete
      release candidate** (RC1 currently has no authorized license).
- [ ] Confirm third-party licensing permissions and required notices.
- [ ] Obtain authorized independent approval of the exact final candidate.

**Release validation decision: PENDING.** Do not mark hardware validation or
`APPROVAL.json` as passed solely from this statement.

See issue #47 and `documentation/Development/HARDWARE_VALIDATION_RECORD.md`.
