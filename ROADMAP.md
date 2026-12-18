# Roadmap

Updated 2026-12-18. Codex Profiles is a small macOS menu-bar app for switching Codex accounts; 0.1.4 is the latest release, and main holds one unreleased compatibility fix.

## Now
- **Release 0.1.5 with the executable discovery fix.** 80b2c19 finds the Codex App Server in the updated `codex-cli/bin` bundle layout, but CHANGELOG.md still lists it under Unreleased and the app still reports 0.1.4. Done when `AppMetadata.version`, `Resources/Info.plist` and CHANGELOG.md say 0.1.5 and a v0.1.5 release exists. (80b2c19, CHANGELOG.md, CONTRIBUTING.md)
- **Decide draft PR #1.** The opt-in usage handoff has been a draft since 2026-10-30. Its description records a security blocker: a process running as the same user can redirect the Keychain policy. Merge it only after the policy is anchored to a stable store or the consent model is redesigned, and a fresh regression review passes. Otherwise close it. (#1)

## Later
- **Run the XCTest suite in CI.** CONTRIBUTING.md says `swift test` needs full Xcode, and PR #1 records that the full suite could not run locally. A macOS runner with Xcode would close that gap. Today `.github/` holds only issue templates. (CONTRIBUTING.md, #1)
- **Ship a signed and notarized download.** The README says there is no downloadable binary yet and that a signed, notarized release will come later. (README.md)

## Recently done
- Find the Codex executable after the app bundle update (80b2c19)
- Keep profile summaries on one line, 0.1.4 (2f84369)
- Show remaining usage capacity, 0.1.3 (6fba16e)
- Open the profiles panel at launch, 0.1.2 (3fdee48)
- Remove the generated app bundle after install, 0.1.1 (94a9f66)
