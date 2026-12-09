# Product

<!-- impeccable:product-schema 1 -->

## Platform

adaptive

One product with two interfaces over the same Rust engine and project files:

- **Desktop editor** (macOS, Windows, Linux): a Slint window (`src/crates/concat/ui/`), keyboard-driven, with its own design language across all three desktop systems.
- **Android app** (phones and tablets): Kotlin + Jetpack Compose (`android-native/`), editing through the same JSON API as the desktop and following Android conventions.

## Users

Primary: **short-form creators** cutting vertical clips for TikTok, Reels and Shorts. They work fast, on a laptop or a phone, and need captions, effects and a clean export without friction.

Also served (per the README): YouTube creators, tutorials and screen recordings, podcast clips, memes. Scripts and AI agents also drive the editor through the MCP server and JSON-RPC API, but they are not the audience for interface design.

## Product Purpose

Concat is a free, open-source, cross-platform video editor. It covers what most edits need: auto-captions, voice isolation, text-to-speech and voice cloning, background removal, animations and keyframes, effects and titles, multi-track cutting, and export up to 4K 60. Success means a creator gets from footage to a finished, unwatermarked video without paying, signing up or uploading anything.

## Positioning

Free, open source and 100% local. There is no watermark, no account, no subscription and no upload. The AI models (captions, voices, cutout) download once from Settings and run offline after that, so footage never leaves the user's disk. This is the binding position: future work must not add anything that contradicts it, such as sign-in walls, upsells, cloud processing or tracking.

## Operating Context

- Creators import their own footage, cut on a multi-track timeline, add captions, titles, effects and audio, then export on their own computer's encoder.
- Desktop editing is keyboard-heavy; every shortcut except the window's own can be rebound in Settings > Shortcuts (`docs/KEYBOARD_SHORTCUTS.md`). Phones have no shortcut page.
- Optional AI models are downloaded from Settings, and features that depend on them work only once they are installed.
- Same project files on every platform.
- Beta software: it works, and it still has rough edges.

## Capabilities and Constraints

- Features, as listed in the README: auto-captions, voice isolation, TTS and voice cloning (desktop), background removal, chroma key and masks, In/Out/Loop animations, 100+ effects, filters and transitions, 25 sound effects, keyframes with a curve editor, speed ramps, freeze and reverse, Enhance and Stabilize, a magnetic timeline, multi-timeline projects, titles and shapes, voiceover and voice cleanup, and H.264/HEVC/AV1 export up to 4K 60 with 10-bit colour.
- Proxies keep 4K scrubbing smooth. The preview keeps drawing when the GPU fails.
- Interface text lives in `src/crates/concat/locales/` (27 languages). Run `python3 scripts/locales.py` after changing any visible string; CI checks it.
- Desktop UI is Slint; Android UI is Compose. The engine is one Cargo workspace under `src/`.

## Brand Commitments

- The name **Concat** and its logo variants (`assets/`, `assets/brand/`) are trademarks of the upstream author (`TRADEMARK.md`). This repository is a fork: a modified build distributed to others needs its own name and icon.
- Voice, taken from the README and docs: plain, direct, short sentences, and no hype ("Install it, drop in footage, cut.").

## Evidence on Hand

- Editor screenshot: `assets/editor.png`. Logos and banners: `assets/brand/`.
- Download counts, stars and trend badges are live links in the README. No testimonials, case studies or user metrics are in the repository; do not invent any.

## Product Principles

1. **Local and free, with no catch.** Nothing the user makes is held back, gated or uploaded.
2. **Short-form speed first.** The path from footage to a captioned vertical clip should be the fastest one in the app.
3. **What you see is what exports.** Every cut lands on the frame, the same in the preview and the export.
4. **One product on every platform.** Same projects and same capabilities, each interface native to its platform's habits.
5. **Scriptable by design.** Everything the interface does, the API can do too.

## Accessibility & Inclusion

- 27 interface languages, including right-to-left (Arabic, Hebrew, Persian, Urdu); layouts must mirror correctly.
- Title presets cover non-Latin scripts (Arabic, Chinese, Hindi, Thai and more) and colour emoji.
- Rebindable keyboard shortcuts on desktop. No formal accessibility standard is set.
