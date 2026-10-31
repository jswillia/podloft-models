# Podloft — curated model manifest

The featured-model list for the Podloft iOS app, fetched over-the-air at app
launch so new frontier models appear without an App Store release.

- `models-b10.json` — the manifest for **build 10 and later** (v3 since
  2026-10-31). Edit this one.
- `models.json` — frozen at v2 for builds up to 9. Don't edit it: the current
  models need adapter behavior those builds lack (Claude thinking control,
  Gemini Pro's must-think mode), and offered there they would cut scripts short.
- Bump `version` (integer) on every change or installed apps will ignore it;
  `updatedAt` is informational. The app ships a bundled copy as the offline
  fallback and version floor; a fetched manifest only applies when its
  `version` is strictly higher.
- The first entry per provider is that provider's default, and the model the
  app's key check calls. Check it works for a brand-new key: Google refuses
  older models to new accounts ("no longer available to new users").
- Schema: see `ModelDescriptor` in the app's `Providers/ModelRegistry.swift`.
  Field notes: `writingDepth`/`speed`/`costTier` are 0–5 picker meters;
  `inputUSDPerMTok`/`outputUSDPerMTok` drive the in-app cost ledger — keep
  them matched to https://openrouter.ai/api/v1/models. Keep
  `isThinkingModel: true` on OpenRouter entries that reason, or they spend
  the reply's budget thinking.
- When an entry needs code an installed build lacks, start a new file the same
  way (`models-bNN.json`) and point that build at it.

Beyond this list, the app also shows each provider's own live model list
(with the user's key), so a brand-new model is pickable before it lands here.

Contains model names and pricing only.
