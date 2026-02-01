# Specification: Real-time Streaming

## Overview
Reduce perceived latency by typing partial transcription results as the user speaks. The system must handle 'correction' (backspacing) when the model updates its hypothesis.

## Requirements
- **Streaming:** The Daemon must process audio chunks (VAD) or stream from the mic directly.
- **Feedback:** Type words immediately.
- **Correction:** If the model changes 'The cat' to 'The car', the typer must backspace 'cat' and type 'car'.
- **Architecture:** Move from 'Record -> Send -> Transcribe' to 'Stream -> Transcribe -> Stream Events'.
