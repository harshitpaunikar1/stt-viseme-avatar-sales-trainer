# STT + Viseme Avatar Sales Trainer

> **Domain:** Voice AI / Training

## Overview

A sales training platform where the user speaks, the system transcribes the response, evaluates tone and content, generates coaching feedback, and drives a lip-synced avatar using viseme events. It is suited to sales enablement, call-center coaching, language practice, and interview rehearsal where static LMS content is too passive to build real behavior.

## Approach

- Defined the trainer as a real-time conversation loop rather than a batch transcript analyzer so timing, interruption, and avatar feedback all matter.
- Mapped the media chain across STT, response evaluation, TTS, viseme streaming, and scorecard generation.
- Separated coaching logic from rendering logic so avatar surfaces can vary between Unity, WebGL, and browser-first deployments.
- Added consent, retention controls, accent bias testing, and coach access boundaries because voice systems create immediate trust risk.
- Positioned the product as per-seat training SaaS with LMS and CRM tie-ins rather than a pure media demo.

## Skills & Technologies

- Speech-to-Text
- Viseme Streaming
- Avatar Animation
- Azure Speech
- Whisper
- TTS Orchestration
- Coaching Analytics
- Real-Time UX
