# Release governance decisions and outstanding approvals

This document describes the controls intended for the FunctionGeneratorESP32
fork. It does **not** grant a license or constitute firmware qualification.

## Change management

- Changes to `main` should be proposed through pull requests.
- Each PR carries exactly one `version:major`, `version:minor`,
  `version:patch` or `version:none` label.
- `CI Gate` and the version impact validation check must be successful before
  merging, with reviewer approval when an independent reviewer is available.
- Do not use administrator bypass for routine changes.

### Existing automation exception — not yet resolved

`.github/workflows/bump-version.yml` currently commits VERSION and CHANGELOG
directly to `main` after a merged PR. Enforcing pull-request-only changes
without first migrating this mechanism may break versioning.

**Recommended target architecture:** issue/PR -> CI Gate -> merge -> automated
version-and-changelog PR -> CI Gate -> review/merge. The automation must remain
idempotent and must not trigger infinite version-PR loops. A dedicated GitHub
App token (or other explicitly authorized credential) may be needed so PRs
created by automation run expected CI and are permitted by repository settings.

Until this is implemented and tested, do not assert that strict protection
is enabled. If a temporary bypass is authorized, restrict it to the versioning
bot and document the scope and risk; never grant a general bypass to all users.

### Configure and verify in GitHub

1. Settings -> Rules -> Rulesets (or Settings -> Branches).
2. Target branch: `main`.
3. Require pull requests; require successful `CI Gate` and version-impact
   validation; require review when available.
4. Protect against force pushes and deletion of `main`.
5. Before enabling rules that forbid direct bot pushes, demonstrate a passing
   version-and-changelog PR workflow or confirm a tightly scoped exception.
6. Verify an ordinary firmware PR and a `version:none` documentation PR can
   complete without bypass or stuck checks.

## Licensing decision — blocking

At the time of drafting, the fork has an **empty** root `LICENSE`. The related
Jack-y-0 and PubInv repositories also have no root LICENSE that clearly
licenses the inherited source. A GitHub repository being public or forkable
is **not** itself a grant of redistribution rights.

The responsible copyright holder(s) or authorized project maintainers must:

1. Identify the contributors and provenance of inherited third-party code,
   including any vendored dependencies and notices.
2. Confirm in writing whether the project can be distributed and under what
   license terms (including SPDX identifier, attribution and notices).
3. Approve the actual complete LICENSE and any required NOTICE content by PR.
4. Regenerate a **new release candidate** containing the approved licensing
   files and verify its checksums.

Do not borrow Krake's AGPL license, invent permission, or label the existing
unlicensed v0.0.10-rc.1 archive as an approved public release.

## Release authority and qualifications

- The `production-release` environment should have authorized reviewer(s),
  prevention of self-approval where supported, and `main` branch restrictions.
- Hardware test evidence is required per supported board/firmware target.
- Quantitative test acceptance criteria must be approved before measurements.
- The `APPROVAL.json` record remains pending until hardware validation,
  documentation review, licensing and authorized approval actually pass.
- The Official Release workflow may tag the approved source and create a
  **draft** release; publishing that draft remains a separate decision.
- Do not test the positive official-release path using fabricated approval
  or test evidence. Negative-path regression tests can run in CI.

## Status and evidence

- CI, candidate packaging and checksums: validated previously.
- Strict main branch protection: NOT VERIFIED / NOT CONFIGURED HERE.
- Authorized license: NOT CONFIRMED.
- Hardware qualification: PENDING.
- Approved production release: NONE.

Track evidence and decisions in issue #47.
