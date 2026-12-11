# Gig Cue

Offline iPhone gig companion for live musicians: glance setlists and key/tempo cues folded, then follow a stage-friendly set flow without accounts or cloud. **Status: the native app, show and song editing, local storage, restart-safe stage flow, accessible controls, backup/restore, text export, store artwork, and release workflow are implemented.**

## Why and for whom

Solo performers and small bands need reliable, legible cues between songs while hands are occupied. Streaming charts, rehearsals and song libraries solve other jobs; this app keeps a performer-owned show order and short cues close at hand. It does not display copyrighted lyrics or licensed scores by default.

## Intended workflow

1. Create a show and manually enter songs, optional key/tempo, and one-line personal cues. Reorder songs and mark an optional break.
2. In performance mode, see the current song, next song and large next/back controls. A deliberate confirmation prevents accidental skips; the displayed position persists through app restarts.
3. After the show, export the ordered setlist as a local JSON backup or plain-text handout using the iOS share sheet. Restores preview changes before replacing data.

**MVP target:** locally saved shows, reorderable song cards, break markers, stage-dimmed high-contrast performance mode, durable progress, JSON backup/restore preview, text export. Unknown key/tempo displays as unknown rather than a guessed value. No automatic tempo detection, backing-track playback, microphone listening, streaming integrations, remote band sync, lyrics scraping, AI, or cloud account.

## Platform and layout

Native Swift (SwiftUI/UIKit) for iPhone, iOS 26+ SDK, Xcode 26.0.1 (17A400), Swift 6. Bundle identifier `com.infinityball.gigcue`; `TARGETED_DEVICE_FAMILY = 1` in every app build configuration, and the pinned Apple CI lane verifies built `UIDeviceFamily == [1]`. Native iPad support is disabled; iPhone compatibility mode on an iPad is not native support. Android and native iPad release work are out of scope. No Flutter, React Native, Expo, Kotlin Multiplatform, .NET MAUI, Unity.

Current build is a standard single-screen iPhone app, not a foldable implementation. Future iPhone Duo design target: full song/order detail on one screen, persistent high-contrast next-song controls on the other. A single `GigWorkspaceLayout` composition seam will accept future platform-provided display topology when APIs mature; no unavailable fold SDK APIs or iPad layout are MVP dependencies. Native iPad support requires explicit user opt-in.

## Data, privacy and access

Device-local shows and progress (Foundation Codable JSON with atomic writes in Application Support), zero network calls and no analytics. A user-initiated Files/share-sheet export is the only outward flow; exported cues can include personal notes, so preview destinations and avoid silent uploads. No permissions needed by default: no location, microphone, camera, contacts, HealthKit or notifications. Optional screen-awake behavior is user-visible and scoped to performance mode; stage-dim control never silently overrides system accessibility preferences. Dynamic Type, VoiceOver labels, large hit targets, reduced motion and high contrast are release gates.

## Milestones

All seven tracked implementation issues have been addressed in merged PRs #8–#14. The store artwork is in `AppStore/icon.png` and the Xcode asset catalog; the release workflow is in `.github/workflows/release.yml`. The remaining release gate is external App Store Connect setup and a real signed upload, which this code-only closeout intentionally does not attempt. `AppStore/description.txt` describes implemented app behavior and is not evidence that the app has shipped.

## Development

Open `GigCue.xcodeproj` with Xcode 26.0.1 (17A400) and run the shared `GigCue` iPhone simulator scheme. Run `swift test --package-path Packages/GigCueKit` for the pure package and `python3 -m unittest discover -s Scripts/tests` for CI helpers. `Scripts/ci.sh <commit-sha>` performs pinned native validation on macOS; the exact-head Apple CI lane builds the app and runs simulator UI tests. Linux syntax/package checks alone do not prove an iOS build. See [bootstrap evidence](docs/bootstrap-evidence.md) for verification tiers. Keep PRs in isolated worktrees; never commit to shared main from an executor.

## Distribution

`.github/workflows/release.yml` implements the `v*` tag/manual-dispatch flow: pinned macOS/Xcode validation, signed IPA archive/export, optional TestFlight upload and processing check, then GitHub release only after a processed build. Actual signing, upload, processing, and release have not been verified. The last recorded account check (2026-11-05) found that the App Store Connect app record was missing and the account's Program License Agreement had not been accepted; no deployment was attempted for this closeout.
