---
name: mobile-play-release
description: Standards for Android/Flutter mobile app release pipelines that upload to Google Play testing tracks (internal, closed/alpha, open/beta). Use when adding or changing mobile release workflows, Play Store uploads, tag releases, staging auto-updates, or release automation for Daymark, Tradeflow, Chat, and any new mobile app.
version: "1.0"
last_updated: "2027-01-01"
---

# Mobile Play Release Tracks

Every mobile app we ship publishes each release to **all three Google Play
testing tracks** so testers on any track receive updates automatically:

| Play track | Console name | Play API id |
|---|---|---|
| Internal testing | Internal testing | `internal` |
| Closed testing | Closed testing | `alpha` |
| Open testing | Open testing | `beta` |

Production is a separate, explicit promotion step after testing.

## Required release behavior

- **Tag-driven apps** (Daymark, Tradeflow): every app release tag uploads the
  signed AAB to `internal,alpha,beta`.
- **Main/staging apps** (Chat): every successful staging build uploads the
  signed AAB to `internal,alpha,beta`. The production workflow promotes the
  tested internal build to production; it does not replace the testing uploads.
- **Manual workflow runs**: default to `internal,alpha,beta`. Allow an explicit
  comma-separated override only when someone intentionally targets a specific
  track or production.
- **Never** hardcode only `track: internal` for a release pipeline.
- **Never** auto-publish tags directly to production unless explicitly requested;
  promote from the internal release after testing.

## `upload-google-play` action

Use the `tracks` input, not the deprecated singular `track` input:

```yaml
- uses: r0adkll/upload-google-play@<pinned-sha-or-v1>
  with:
    serviceAccountJsonPlainText: ${{ secrets.GOOGLE_PLAY_SERVICE_ACCOUNT }}
    packageName: org.stawi.example
    releaseFiles: build/app/outputs/bundle/release/app-release.aab
    tracks: internal,alpha,beta
    status: completed
    whatsNewDirectory: whatsnew
```

Notes:

- The action checks that every named track exists in Play Console and fails if
  one is missing. Create the closed (`alpha`) and open (`beta`) testing tracks
  in Play Console before the first automated multi-track release.
- **Draft apps:** a brand-new Play app in draft state rejects `completed`
  releases on `alpha`, `beta` and `production` with `Only releases with status
  draft may be created on draft app`; `internal` still accepts `completed`.
  Complete the Play Console app-content checklist and publish a testing
  release to leave draft state. A pipeline should still keep the internal
  upload live and warn/skip the blocked tracks instead of failing every build
  (see Chat's staging workflow).
- Pin the action by commit SHA where the repository already does so; use the
  same version across updates in that repository.
- Every upload needs a strictly increasing Android `versionCode`, unique across
  all tracks. Re-runs need a distinct code or must reuse an existing edit.
- Keep release notes (`whatsNewDirectory`) wired for every track so testing
  releases show the same notes as production.

## Existing app pipelines

- Daymark: `stawilabs/daymark/.github/workflows/release.yml`
  (`tracks: internal,alpha,beta` on `v*.*.*` tags).
- Tradeflow: `stawi-org/service-tradeflow/.github/workflows/android-release.yml`
  (`tracks: internal,alpha,beta` by default on tag pushes and manual runs).
- Chat: `stawilabs/chat/.github/workflows/staging.yml` uploads internal, then
  copies the same release to `alpha` and `beta` on main pushes (with a warning
  while the Play app is still in draft state).

When adding a new mobile app or release workflow, follow this pattern from the
start. If a repository has a staging pipeline, put the multi-track testing
upload there; if it only has tag releases, put it in the tag release workflow.
