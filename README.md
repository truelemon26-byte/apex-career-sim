# Apex Career Sim

Clean handover of the work done on Apex Sim Coach in this session.
The live code stays on `truelemon26-byte/apex-sim-coach`, branch `grok/apex-sim-coach-FIX`.
This repo is the source pack: models, wardrobe tool, screenshots, and notes.

## What is here

| Path | What |
|---|---|
| `3D-Models/` | High-quality suit, glove and boot GLBs. Source of truth for clothing. |
| `3D-Models/refined/` | Boot extended up the ankle, armpit crease eased. |
| `wardrobe-app/` | Drag-drop fitter. Approve, reject, Send to wardrobe, 3D viewer. |
| `screenshots/` | Driver and clothing shots from this session. |
| `docs/HANDOVER.md` | What was fixed, what is not in the old installer, what to build next. |
| `docs/CHAT-NOTES.md` | Decisions from the session, in order. |

## Clothing rule

One clean driver mesh. Each piece is its own GLB on the same Mixamo skeleton.
The app hides `Slot_suit`, `Slot_gloves` or `Slot_boots` and attaches the piece by bone name.
Do not shrinkwrap a torn shell onto a new body.

Bone names in some source files end in `_1` (`mixamorigHips_1`). Strip that before binding.

## Installer

The latest installer is [Apex Career Sim 1.5.40](https://github.com/truelemon26-byte/apex-career-sim/releases/download/v1.5.40/Apex-Career-Sim-1.5.40.exe).

It is about 670 MB, because it bundles the ten full-detail collectible figures for the new Collectibles Room. GitHub blocks files over 100 MB inside the repo, so it is a release asset on this repository, not a committed file. Older installers stay on the [releases page](https://github.com/truelemon26-byte/apex-career-sim/releases). The app code is `truelemon26-byte/apex-sim-coach`, branch `master`.
