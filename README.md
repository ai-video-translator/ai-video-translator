# AI Video Translator — Android + backend starter

This update adds an Android upload request for English-to-Hindi videos and a FastAPI backend scaffold.

## Android
The app lets the user select a video and upload it to `POST /jobs`. Before testing, replace `API_BASE_URL` in `MainActivity.kt` with your deployed HTTPS backend address.

## Backend
The backend extracts audio, transcribes English using faster-whisper and translates the transcript into Hindi using Argos Translate. It currently stops before Hindi speech synthesis and final video rendering; this is an honest partial pipeline, not a finished dubbed-video engine.

## Phone-only workflow
You can manage this repository from GitHub in Chrome on Android. For building APKs, GitHub Actions runs Gradle remotely. For the AI backend, you need a server/cloud runtime; a normal Android phone cannot reliably host the full AI pipeline. Free hosting is not guaranteed for long video jobs or model inference.

## Consent and safety
Only use voice cloning for a voice you own or have explicit permission to clone. Clearly disclose synthetic dubbing where appropriate. Model licences vary; verify them before redistribution or commercial use.
