# Voice-to-Art-Generator

> **New version: [VoiceRang](https://github.com/khurramrashidd/VoiceRang)**
> This project continues as **VoiceRang**, a Streamlit app by [Ibtidaa Tech](https://ibtidaatech.com) that runs
> on free AI only: voice input in any browser, English, Hindi and Hinglish, mood palettes, story mode,
> posters and share cards.
> **Try it: [voicerang.streamlit.app](https://voicerang.streamlit.app)** · Code: [github.com/khurramrashidd/VoiceRang](https://github.com/khurramrashidd/VoiceRang)

**Live demo of this first version:** https://voice-to-art-generator.onrender.com (free Render plan, so the first load can take about a minute)

## About this version

A Flask app. Speak in Chrome (browser speech recognition) or type an idea; Gemini detects the emotion and
expands it into an art prompt; Stability AI draws it, with Pollinations and a local Pillow picture as fallbacks.
Generated images are shown in a gallery.

This repository stays online for the demo above. New features go into VoiceRang.

## Run locally

```bat
pip install -r requirements.txt
python app.py
```

API keys are read from environment variables (see `.env.example`): `GEMINI_API_KEYS` and
`STABILITY_API_KEYS`, each a comma-separated list. Without keys the app still runs and falls back to
Pollinations or the local picture.
