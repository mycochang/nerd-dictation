# Implementation Plan: Atomic PTT

## Phase 1: Speed (The Brain)
- [ ] Task: Install `distil-whisper` model weights
- [ ] Task: Update `jarvis_daemon.py` to load Distil model

## Phase 2: Output (The Hands)
- [ ] Task: Create `scripts/paste_input.py` to replace `type_input.py`
- [ ] Task: Detect active window class (Terminal vs Browser) for correct Paste shortcut
- [ ] Task: Update PTT Handler to use Paster
