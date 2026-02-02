# Implementation Plan: UV Migration

## Phase 1: Research & Prototype
- [x] Task: Install `uv` and initialize project (Created .venv)
- [x] Task: Create `pyproject.toml` with separate dependency groups (Merged into main)
- [x] Task: Test `evdev` access from within a user-owned venv (Verified import)

## Phase 2: Migration
- [x] Task: Update Systemd services to point to `.venv/bin/python` 1cc1b5f
- [x] Task: Update scripts to remove hardcoded Conda paths 1cc1b5f
- [x] Task: Verify end-to-end functionality (Confirmed 'Testing UV') 1cc1b5f
