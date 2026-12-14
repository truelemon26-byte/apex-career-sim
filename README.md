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

`1.5.2FIX.exe` from this session is 405 MB, over GitHub's 100 MB file limit, so it is not in this repo.
It does not contain the wardrobe loader or the refined mesh. The next installer must be built from
`grok/apex-sim-coach-FIX` on apex-sim-coach.
