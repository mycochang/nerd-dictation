# Implementation Plan: Atomic PTT

## Phase 1: Speed (The Brain)
- [x] Task: Install `distil-whisper` model weights (via daemon load) 1cc1b5f
- [x] Task: Update `jarvis_daemon.py` to load Distil model 1cc1b5f

## Phase 2: Output (The Hands)
- [x] Task: Create \`scripts/paste_input.py\` (with Dual Selection Fix) 1cc1b5f
- [x] Task: Detect active window class (Universal solution: using Shift+Insert for all windows) 1cc1b5f
- [x] Task: Update PTT Handler to use Paster 1cc1b5f
