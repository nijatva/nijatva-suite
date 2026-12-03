# SECURITY-POLICY.md

Security and privacy rules for the Nijatva suite. Rules marked **MUST** are enforced in code review or CI; rules marked **MUST NOT** are grounds to reject a PR.

Verified against the repositories on **24 November 2026**.

---

## 1. Threat model

Who we defend against, in priority order:

| # | Adversary | What they want | What stops them |
|---|---|---|---|
| 1 | The app vendor's own future self | Adding "just one" analytics SDK to fix a crash | `no-gms-check` failing the build; no crash reporter to reach for |
| 2 | A network attacker | Content, metadata, or a malicious update | No network permission in most apps; index signer + sha256 check |
| 3 | A malicious app on the same device | Reading notes, photos, contacts | App-private storage, SAF, no shared world-readable dirs, encrypted prefs |
| 4 | Someone who gets the phone | The vault, the notes | In-app PIN + Keystore-bound key; no plaintext at rest in Vault |
| 5 | A supply-chain attacker | Injecting code through a dependency or a committed binary | Banned-group scan, no binaries in git, dependency review |
| 6 | The user's own curiosity about what we do | — | No telemetry to be curious about |

Explicitly **not** in the threat model: a rooted device with an unlocked bootloader, a state-level attacker with physical access, or Google itself. Say so in the store listing rather than implying otherwise.

---

## 2. Absolute rules

## 2.1 Third-party SDKs — the tiered rule

Replaces the flat "banned forever" list. Every app declares **one** mode in
`nijatva-suite/tools/index-policy.json`; the index and `njqa` enforce that mode.

| Mode | Meaning | Enforced how |
|---|---|---|
| **none** (default) | No Play Services, Firebase, Play Core, Tag Manager. Ads, analytics and Crashlytics are never allowed, in any mode. | `njqa` fails the APK; index refuses the entry |
| **optional** | The shipped APK is clean. A separate `gms` build flavour may use Play Services for a feature that has no offline equivalent. Both flavours are indexed and labelled. | `njqa --gms optional` checks the main APK only |
| **allowed** | The app uses Play Services by design. Its README, its index entry and its store listing must say so in the first paragraph. | `njqa --gms allowed` skips the GMS scan, still scans ads/analytics |

### Always banned, every mode

`com.google.android.ads`, `com.google.ads.mediation`, `com.google.android.tagmanager`,
`com.crashlytics`, `com.amplitude`, `com.facebook.ads`, and anything that reports usage
to a third party. Ads and analytics are the one line that does not move.

### Choosing a mode

```
Feature needs Play Services?
  ├── no  → mode "none"      (this is the suite's identity; keep it)
  └── yes → is there an offline or self-hosted equivalent?
             ├── yes → use it, stay "none"
             └── no  → mode "optional" with a gms flavour, or "allowed" if the
                       whole app depends on it. Never silently: the README says it.
```

### Known cases

| Need | Offline-first answer | If GMS is unavoidable |
|---|---|---|
| Push notifications | UnifiedPush / ntfy / foreground WebSocket | FCM in the `gms` flavour |
| Maps | MapLibre / osmdroid + OSM tiles | Google Maps SDK, mode `allowed` |
| Location | `LocationManager` | FusedLocationProvider in `gms` flavour |
| On-device ML | bundled TFLite / whisper.cpp / Vosk | Play-variant ML Kit, `gms` flavour |
| Crash reporting | `core:logging` + local export | never — Crashlytics stays banned |
| In-app updates | own index | never — Play Core stays banned in `none` |
| Cast | — | Cast SDK, mode `allowed` |

### What this costs

- two builds, two index entries and double CI time for every `optional` app;
- a second signing path if the flavours ship as separate APKs;
- the word "no GMS" can no longer be a suite-wide claim. It becomes a per-app claim,
  and the index carries the truth.

### 2.2 Binaries and secrets

- **MUST NOT** commit `.aar`, `.apk`, `.jar`, `.jks`, `.keystore`, or any keystore-adjacent file.
  Check: `git ls-files | grep -Ei '\.(aar|apk|jar|jks|keystore)$'` — must print nothing.
- **MUST NOT** hardcode a keystore path password, key password, API key or token in a build file. *(Current violation: `nijatva-photo-editor/app/build.gradle.kts:24,26` contains `storePassword = "nijatva"` and `keyPassword = "nijatva"`. Fix in Phase 0.1 task 1.)*
- **MUST NOT** put a keystore in GitHub Actions artifacts, caches or logs. Restore it from `KEYSTORE_BASE64` and delete the file in a `finally` step.
- **MUST** keep one keystore for the whole suite, backed up in two offline locations, with its SHA-256 fingerprint recorded in `RELEASE-POLICY.md` and in the index generator.

### 2.3 Data handling

| Rule | Detail |
|---|---|
| Local by default | All user data lives in app-private storage or a user-chosen SAF folder |
| No telemetry | No analytics, no crash upload, no "anonymous usage". The default log is local and exported only by the user |
| No accounts | No sign-in, no server-side identity, no device registration |
| No sync | Transfer between devices is user-initiated, direct, and never through a server |
| Encryption at rest | Sensitive stores (Vault, WorkSpace, encrypted prefs) use AES-GCM with a key in `AndroidKeyStore`, `setUserAuthenticationRequired(true)` where a lock exists |
| Screenshots | Vault and any screen showing a secret sets `FLAG_SECURE` |
| Clipboard | Sensitive fields clear the clipboard on exit and mark `EXTRA_IS_SENSITIVE` |
| EXIF | Stripped on share by Gallery and Photo Editor |

### 2.4 Permissions

Minimum, and justified in the store listing per app.

| App class | Allowed | Never |
|---|---|---|
| Calculator, Clock, Notes, QR, PDF, Device Info, Expenses, Tasks, Keyboard | Storage via SAF only | INTERNET, location, contacts |
| Gallery, Photos, Camera, Music, Video | `READ_MEDIA_*`, `CAMERA` | `MANAGE_EXTERNAL_STORAGE`, location |
| Dialer, Contacts, Messages | `READ_CONTACTS`, `CALL_PHONE`, `READ_SMS`/`SEND_SMS` **only as default handler** | INTERNET |
| Browser | INTERNET, `POST_NOTIFICATIONS` (optional) | location by default, `READ_CONTACTS` |
| Vault, WorkSpace | `USE_BIOMETRIC`, `QUERY_ALL_PACKAGES` (WorkSpace) | INTERNET |

Every app's on-screen privacy banner states its own permission truth. A banner that lies is worse than no banner.

---

## 3. Per-app audit checklist

Run before an app is indexed. Each line is a yes/no a stranger can verify.

1. `git ls-files` shows no binary and no keystore.
2. `no-gms-check` runs in the app's CI and passes.
3. `AndroidManifest.xml` requests no permission outside the table in §2.4.
4. No `INTERNET` permission unless the app's role requires it.
5. `targetSdk >= 34`, `minSdk` documented.
6. Release build is minified and signed with the suite key; `applicationIdSuffix` is absent from release.
7. `android:debuggable` is not set in release; `android:allowBackup` is a deliberate choice, not a default.
8. `exported` is set explicitly on every component that declares an intent filter.
9. No hardcoded secret, URL with a token, or password in source.
10. Log statements in release do not print user content or paths.
11. Storage access goes through SAF; a revoked grant shows an empty state, not a crash.
12. Every third-party dependency has a licence compatible with Apache-2.0 and is listed in the app's `NOTICE`.
13. Store listing states permissions, minSdk, size and what the app does **not** do.
14. `sha256` in the index matches the published APK, and the signer fingerprint matches the suite key.

An app that fails any line is not indexed, however good it looks.

---

## 4. Vulnerability and incident response

| Situation | Action |
|---|---|
| A banned SDK appears in a dependency | CI fails. Do not "temporarily" allow-list it; find another library or drop the feature |
| A dependency publishes a CVE | Patch within 7 days for a released app; re-release and re-index |
| A secret is committed | Rotate it immediately, purge history, re-release if it was a signing credential. A password in a public repo counts as leaked |
| The signing key is suspected compromised | Stop releases, publish an advisory, ship a migration path (new package id or a signed migration build), revoke the old fingerprint from the index |
| A user reports data loss | Local logs + `core:backup` export; no server-side recovery exists, and the listing says so |

---

## 5. Honesty rules (these are security rules too)

- Do not claim a feature the platform cannot deliver — see `MASTER-ARCHITECTURE.md` §6. A privacy dashboard that shows only requested permissions must be called that.
- Do not describe debug-signed APKs as releases.
- Do not describe a repo as an app. Repo ≠ release ≠ indexed.
- Do not state a number (apps, downloads, users) that the repositories do not support.
- Do not promise dates. Timelines are floors.

---

## 6. What this policy deliberately does not do

- It does not use an "encrypted" library we cannot audit or that is deprecated.
- It does not add a crash reporter, even self-hosted, until `core:logging` exists and is the default.
- It does not defend against a rooted device; the listing says so.
- It does not store anything in the cloud, so there is no cloud breach to respond to.

---

*Owner: Vasudev. Changes to §2 need an explicit decision, not a PR comment.*
