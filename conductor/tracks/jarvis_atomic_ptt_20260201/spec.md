# Specification: Atomic PTT

## Overview
Solve the 'Focus Stealing' risk of streaming text by switching to a 'Batch + Paste' model. This ensures text appears instantly as a single block, allowing immediate context switching.

## Requirements
- **Output:** Use `wl-copy` (Wayland) to stage text.
- **Insertion:** Use `ydotool key Ctrl+Shift+V` (Terminal) or `Ctrl+V` (GUI).
- **Speed:** Switch model to `distil-whisper/distil-small.en` (or similar) for <200ms inference.
- **Safety:** Restore previous clipboard content after pasting (optional but nice).
