# Podloft — curated model manifest

The featured-model list for the Podloft iOS app, fetched over-the-air at app
launch so new frontier models appear without an App Store release.

- `models.json` — the manifest. Bump `version` (integer) on every change or
  installed apps will ignore it; `updatedAt` is informational.
- The app ships a bundled copy as the offline fallback and version floor; a
  fetched manifest only applies when its `version` is strictly higher.
- Schema: see `ModelDescriptor` in the app's `Providers/ModelRegistry.swift`.
  Field notes: `writingDepth`/`speed`/`costTier` are 0–5 picker meters;
  `inputUSDPerMTok`/`outputUSDPerMTok` drive the in-app cost ledger — keep
  them matched to https://openrouter.ai/api/v1/models.

Maintained by Jeff + Geordi. Contains model names and pricing only.
