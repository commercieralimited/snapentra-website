# Acceptance tests
- Clean install offline; import, OCR, search, tag, share and delete work without network.
- Test selected photos, revoked URI, corrupt/huge images, duplicate files, rotation, low storage, process death and interrupted import.
- Search Unicode, punctuation, empty query, multiple terms, no matches; confirm index updates after edit/delete.
- Test 1,000+ images, memory, scrolling, battery and cancellation; record measured results.
- Backup round trip, corrupted ZIP, path traversal, duplicate restore, storage shortage; no partial restore.
- Verify original gallery files remain unchanged. Verify uninstall/reinstall and backup exclusions.
- Test API 26 through current supported Android, 16 KB page-size emulator, tablet, dark theme, font scaling and TalkBack.
- Test notification denial, reboot, timezone changes, reminders and cancellation.
- Test consent accept/reject/withdraw, no network, test ads, missing IDs, analytics DebugView and network audit; no screenshot data transmitted.
- Run Gradle assembleDebug, test, lint, connectedAndroidTest and bundleRelease for configured variants; record actual commands/results. Inspect merged manifest and dependencies. Fix critical issues before release. No signing secrets in repo.
- Owner sign-off: brand clearance, final privacy policy, Data safety, AdMob IDs, Firebase config, store assets, signing, internal testing and production approval.


## Localization update — 15 December 2026
Test English default, supported/unsupported device locale, explicit choice persistence, System default, Android 13+ system language settings, process death, rotation and offline switching. Test all shipped locales, missing strings, plurals, RTL, mixed scripts, long labels, accessibility, dates/numbers and independent OCR selection. Audit no location permissions or custom locale telemetry. Record translation review and locale coverage; block unsupported claims.
