# Stickman: Swing — Concepts & Engineering Overview

**Stickman: Swing** is a small, one-tap rope-swinging game for Android. The stickman swings on a rope from an overhead hook, lets go, and tries to land on the next platform. Miss and he falls.

This repository is a **concepts-only showcase**. It describes the design and engineering ideas behind the game. **The source code is private** and is not published here.

---

## The game

- Swing on a rope, let go at the right moment, and land on the next platform.
- Land in the middle of a platform for a **Perfect**, which builds a combo multiplier.
- The level is endless and always goes **downhill**: every platform is lower than the one before.
- Two control schemes: **tap** (tap to grab, tap again to let go) and **hold** (hold to grab, lift your finger to let go). The player picks one, and the choice is saved.
- A mouse works like a finger on desktop, which is useful for development.

## Engine and platform

- **Godot 4.7.2** (standard build), written in **GDScript**.
- **Android** target: minimum SDK 24, target SDK 36. The release uses edge-to-edge display with immersive mode off, so the system bars' safe areas are known to the layout.
- Portrait orientation, with a stretch mode that keeps taller phones framed the same way vertically and lets wider tablets grow horizontally instead of cropping the top HUD.
- Distribution goes through **Google Play Console** testing tracks (internal, alpha, beta, production), using Play App Signing with a separate upload key.

## Gameplay systems and techniques

### Rope and swing physics
- The swing is a **pendulum** model: angular acceleration depends on gravity, rope length and the sine of the rope angle, with light damping.
- Damping is applied as a power of the frame time, so the swing behaves the same at any frame rate.
- Releasing the rope turns the swing speed into a launch velocity along the tangent, with **no boost**, so it behaves like a real pendulum. After that the flight is ordinary projectile motion.
- In the air the stickman keeps turning and tucks his legs, and a dotted trail shows the arc. Once he lets go he is committed: he can't grab the rope again in mid-air.
- **Landing rules** are forgiving in small, deliberate ways: a short "coyote time" and a small edge tolerance. Hitting the side of a platform below its top is a fall.
- The physics runs at a fixed 60 ticks per second.

### Procedural, always-winnable levels
- Platforms and hooks are generated **endlessly** from a **seed**. Any run can be reproduced by fixing the seed, which helps with debugging.
- Every new platform is lower than the last, with a random drop that can be shallow or steep.
- **Difficulty ramps** over the first stretch of a run: platforms get narrower, gaps get wider, drops get deeper, and the release window gets tighter.
- **Jump validation:** before placing a hook, the generator "pretend-plays" the jump with the same swing and flight math and the same landing rules the player uses. It tries several hook positions and keeps one that gives a big enough window of good release moments. If none works, it reduces the drop (still going down). As a result, every generated jump can be landed, and in testing it can also be overshot by letting go late. Sharing the landing logic between the generator and the player keeps the two in agreement.

### Camera and presentation
- The camera frames the action so the stickman stands near the left edge when ready to swing, with his platform around the middle of the screen. It glides smoothly to the next platform, sideways and down.
- **Only two platforms are visible at a time.** Later platforms are generated ahead but stay hidden, and the next one fades in after a landing.

### Scoring and progression
- A normal landing scores +1. A Perfect scores +2 times the combo multiplier. Each Perfect in a row raises the multiplier (up to a cap), and a normal landing resets it.
- **Rank tiers** (Bronze through Diamond) are based on best score, with a badge and a "next tier" goal.
- A **daily challenge** builds one shared level per UTC day from a date-derived seed, with its own per-day best.
- **Unlockable skins and parallax backgrounds**, earned by best score, chosen on a Skins & Backgrounds screen with a live preview. Unlock rules are data-driven.
- **Google Play Games leaderboards** sit behind a facade with a stub backend. The real plugin isn't bundled yet, so scores wait in an **offline queue** stored on the device and are sent when a real backend is available.

### Feel ("juice"), audio and haptics
- Squash and stretch on landing, dust puffs, camera shake on Perfect, brief slow motion on near misses and edge landings, flailing on a fall, and animated labels and cards.
- Sound effects and a looping music track, all **generated procedurally** by a synthesis script. The Perfect chime rises in pitch with the combo.
- Haptic patterns for grab, land, Perfect and fall, with a saved on/off setting.
- All the game's art is **drawn in code** (polygons and lines), with no third-party images or fonts. That includes cel-shaded hair, auras and lightning for the skins, and the parallax background themes.

### Android UI and safe areas
- The HUD, pause overlay, privacy controls and a reserved bottom banner strip are laid out around the **display safe-area insets** (status bar, navigation bar, cutouts), including on tablets.

## Architecture (high level)

- **Godot autoload singletons** handle cross-cutting services: configuration and tunables, saved data, audio, haptics, Play Games and ads.
- The core gameplay is split into focused pieces: player physics, level generation, jump validation, game flow and camera, and UI screens.
- **Small pure-logic helpers** cover combos, ranks, the daily seed, unlocks and the score queue, which makes them easy to test in isolation.
- **All tunables live in one configuration place**, including a single difficulty function that maps progress to platform, gap, drop and release-window sizes.
- **Backend abstractions:** ads and Play Games each talk to a backend interface. Tests swap in fake backends, and the real Android plugin is used when it's present.
- Saves are local only, in Godot's user data folder.

```mermaid
flowchart LR
    Input[Touch / mouse input] --> Game[Game flow, screens, camera]
    Game --> Player[Player physics: swing, flight, landing]
    Game --> Level[Seeded level generator]
    Level --> Jump[Jump validation: pretend-play]
    Jump -. shared landing rules .- Player
    Game --> Services[Autoload services: config, save, audio, haptics]
    Game --> Ads[Ads facade]
    Ads --> Backends[Real plugin / fake / no-op backends]
    Game --> PGS[Play Games facade]
    PGS --> Queue[Offline score queue]
```

## Testing

- **Headless Godot tests** run from the command line with no display. They cover:
  - an **endurance bot** that plays many platforms across several seeds in the real game, to prove every generated jump can really be landed
  - the game loop: controls, landings, overshoot, game over, restart, camera framing and the "two platforms visible" rule
  - save persistence across restarts
  - Phase 2 systems: combo math, daily seed stability, rank thresholds, unlocks, the offline queue and the Play Games facade with a fake backend
  - pause and ads: pause/resume, returning to the menu without counting a death, consent gating, the interstitial cadence, and no idle pop-up ads
  - safe-area layout with mocked insets, and the export preset's SDK targets
- **Play upload unit tests** (Python) cover the upload tool without touching the Play or S3 network: argument parsing, track selection, staging verification, refusing duplicate version codes, cleaning up Play edits on failure, dry-run behaviour, and making sure credentials are never echoed.

## Release pipeline

The release flow is **staging first**, with a manual step before anything reaches Google Play:

```mermaid
flowchart LR
    V[Version source of truth] --> R[Release script]
    R --> B[Signed release APK + AAB]
    B --> S[Private staging build storage]
    S --> T[Manual device verification]
    T --> P[Play upload tool]
    P --> I[Play testing track]
```

- **Versioning:** one version file holds the version name and the Android version code. The release script bumps the version code, syncs it into the export presets, and adds a changelog entry.
- **Builds:** the release script produces a signed release **APK** (arm64, for sideload testing) and an **AAB** (Play's app bundle format, with multiple ABIs). Signing credentials come from a file kept **outside the repository**. The release keystore settings are injected into the export configuration only during the build and scrubbed afterwards, including on exit.
- **Staging:** builds can be uploaded to a **private S3 bucket** together with a small metadata file that records version, timestamp and hashes. A download page lists a build only once its metadata exists. The owner verifies the build on a device before any Play upload.
- **Play upload automation:** a separate, manual command uploads the AAB through the **Google Play Developer API**. The service-account credentials are read from an **environment variable** only, are never passed on the command line, and are redacted from errors and tracebacks. Before uploading, the tool checks that the local AAB matches the staging copy by size and hash. It has **verify-only** and **dry-run** modes. It refuses to upload a version code that's already on any Play track, and it deletes its Play edit on failure or dry-run so nothing is published by accident.
- There is no hosted CI workflow in the project. Releases are scripted and run from a build machine.

## Monetization (AdMob, test IDs only)

- Google Mobile Ads (AdMob) is integrated through the Poing Studios Godot AdMob plugin, with Google's **User Messaging Platform (UMP)** for consent.
- The game is wired **only to Google's official test ad IDs**, and the code refuses to request ads unless every configured ID is an official test ID. No production ad units are configured.
- Prepared placements: one bottom banner in a reserved strip that stays clear of the controls, and one interstitial at game over after every fourth death in a session. Interstitials never appear mid-swing, on resume, or after idle time.
- **Consent gating:** ads are requested only after the consent update, and only when consent is not required or has been obtained. If consent fails, the game stays playable and shows no ads. A "Privacy options" entry appears when UMP requires one.

## Privacy and security practices

- **Local-only game data:** scores, settings, daily bests and the offline queue stay on the device. The game itself has no accounts or cloud profiles.
- **Secrets stay out of the repo:** the signing keystore, its credentials file, service-account JSON and cloud settings live outside the repository or in environment variables. Ignore rules exclude keystores, credential env files, `google-services` files and service-account JSON.
- **Secret scanning:** before publication, the project was checked with a secret scanner (gitleaks) across its working tree and history, plus pattern searches for keys, credentials, personal contact details and infrastructure names. Any public release of the code would use a fresh history, so nothing from older commits could leak.
- **Least privilege for uploads:** the staging upload uses an upload-only cloud identity, and the Play upload tool refuses to run against anything other than the staging target.
- Target audience and child-directed settings are explicitly marked as needing owner confirmation rather than assumed.

---

## Source availability

The source code for Stickman: Swing is **private**. This page shares only the concepts and techniques applied in the project.

---

© 2026 Austin Still. All rights reserved.
