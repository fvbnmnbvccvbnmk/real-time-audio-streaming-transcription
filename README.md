# Real-Time Audio Streaming & Transcription

This project demonstrates a low-latency real-time audio streaming system.

## Features
- Live microphone audio capture
- Circular audio visualizer using Web Audio API
- Real-time streaming using WebSockets
- Live speech-to-text transcription (browser-based demo)
- Backend designed for Gemini Speech-to-Text integration

## Tech Stack
- HTML, CSS, JavaScript
- Web Audio API, Canvas
- Spring Boot
- WebSockets

## Note on Gemini API
For this assignment, browser-based speech recognition is used for demonstration.
The backend is architected to integrate Gemini Speech-to-Text API in production by forwarding audio chunks and streaming partial transcriptions.

## How to Run
1. Start backend:
