# Hardware validation record — release candidate

Use one completed copy per board type and hardware revision. Store evidence under
`documentation/Releases/vX.Y.Z/evidence/` or link an immutable, access-controlled
record in the approval JSON. Do not mark tests passed based on compilation alone.

## Candidate and bench setup

| Field | Value |
| --- | --- |
| Candidate version / identifier | TBD |
| GitHub candidate run ID and attempt | TBD |
| Source commit SHA | TBD |
| ZIP SHA-256 (verified) | TBD |
| Firmware target and board model | TBD |
| Board revision / unique lab identifier | TBD |
| Power supply and voltage | TBD |
| Oscilloscope / DMM model and calibration status | TBD |
| Test operator and UTC test date | TBD |
| Approved electrical limits and specification reference | TBD |

Record the exact firmware image flashed and flashing method (including flash
offsets, if applicable). Verify it matches the release candidate archive.

## Bench safety prerequisites

- [ ] Work on an isolated, non-clinical test bench; do not connect to a patient.
- [ ] Confirm correct USB/power supply and a common measurement ground.
- [ ] Check wiring and GPIO mapping before enabling any output.
- [ ] Identify the actual permitted output voltage/current ranges from the board
      and output-interface design before measuring or connecting external loads.
- [ ] Use suitable input protection and loading for measurement instruments.
- [ ] Check the outputs are disabled on boot before attaching sensitive loads.

Do not substitute nominal DAC resolution for calibrated output-voltage accuracy.
Unspecified accuracy and tolerance are **TBD**, not automatically a PASS.

## Test record

For each applicable test record **PASS**, **FAIL**, **BLOCKED**, or **N/A** (with
reason). Attach screenshots, instrument captures, logs, test settings and limits.
Repeat measurement checks at representative low, mid and high settings.

| ID | Test | Expected / acceptance reference | Observed result & evidence | Status |
| --- | --- | --- | --- | --- |
| HW-01 | Flash candidate and record firmware ID | Candidate artifact and manifest agree | TBD | BLOCKED |
| HW-02 | Cold boot and restart | No unintended enabled outputs or boot errors | TBD | BLOCKED |
| HW-03 | Output disabled at boot and after disabling each channel | Measured safe/inactive output per design | TBD | BLOCKED |
| HW-04 | Channel 1 waveform generation | Configured shape present at identified GPIO | TBD | BLOCKED |
| HW-05 | Channel 2 waveform generation | Configured shape present at identified GPIO | TBD | BLOCKED |
| HW-06 | Channel independence under simultaneous operation | Editing one channel does not change the other | TBD | BLOCKED |
| HW-07 | Supported waveforms and DC mode | Output matches documented waveform behavior | TBD | BLOCKED |
| HW-08 | Low/mid/high frequency measurements | Compare measured versus requested values to agreed tolerance | TBD | BLOCKED |
| HW-09 | Low/mid/high amplitude and offset measurements | Compare measured versus requested values to agreed tolerance | TBD | BLOCKED |
| HW-10 | Web UI commands, status and displayed firmware version | UI/API reflect actual device state and root VERSION | TBD | BLOCKED |
| HW-11 | Wi-Fi setup, reconnect, loss and recovery | Recover according to documented behavior | TBD | BLOCKED |
| HW-12 | Settings persistence, reboot and startup-safe output state | Settings persist as designed; outputs remain safe on reboot | TBD | BLOCKED |
| HW-13 | Scope ADC / PWM capture where supported | Real inputs produce expected measurement display | TBD | BLOCKED |
| HW-14 | Heartbeat behavior where supported | Actual output matches documented design | TBD | BLOCKED |
| HW-15 | Fault handling and boundary cases | No unsafe output on invalid settings / reset / lost connection | TBD | BLOCKED |
| HW-16 | Electrical limits and temperature under representative load | Within documented device and output-interface limits | TBD | BLOCKED |

## Defects and deviations

| Issue / test ID | Severity | Observation | GitHub issue URL | Re-test result |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

## Decision and sign-off

Hardware validation: **PENDING**

Unresolved release blockers: TBD

Tester / test date: TBD

Reviewer / review date: TBD

Evidence location: TBD

**Do not change `APPROVAL.json` to `passed` or `approved` without the
completed measurements, applicable acceptance criteria and authorized review.**
