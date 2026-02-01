# Specification: Real-time Streaming

## Overview
Reduce perceived latency by typing partial transcription results as the user speaks. The system must handle 'correction' (backspacing) when the model updates its hypothesis.

## Requirements
- **Streaming:** Process audio chunks in real-time.
- **Append-Only:** Only type 'committed' segments (finished phrases).
- **No Backspaces:** Do not attempt to correct previously typed text. This ensures 100% stability with ydotool.
- **Architecture:** Transition from Batch (Finish -> Transcribe) to Stream (Speak -> Segment -> Type).
