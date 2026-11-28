# AI English Buddy

A locally stored, installable English conversation companion built with vanilla JavaScript. No account or API key is included. Works from a static HTTPS host or localhost. The app offers a dashboard, conversation with OpenAI-compatible providers, browser speech recognition, browser and custom TTS, sequential mixed-language audio, an IndexedDB audio cache, transcript comparison practice, vocabulary review, a persistent daily checklist, local progress, export/import, and an offline app shell.

## Start

Run `python3 -m http.server 8000 --directory english-buddy` from the parent directory, then open http://localhost:8000. Do not open index.html as a file: modules, IndexedDB, service worker and microphone permissions require a secure origin. Deploy all files to an HTTPS static host; paths are relative and work in a GitHub Pages project subdirectory. The offline shell is cached after the first successful online visit. Browser data may be evicted; export periodically.

### Android

Deploy to HTTPS, open the URL in Android Chrome, grant microphone permissions, and choose **Install app** or **Add to Home screen** in Chrome's menu. Availability depends on Chrome/device settings. Browser speech recognition can depend on a network service. Install English (US) and Persian voices in the device's speech settings if available. Browser language support cannot be reliably pre-detected; errors are shown when the browser reports them.

## AI setup

In Settings add an AI provider: supply a provider name, HTTPS base URL (for example the provider's documented `/v1` base), model, optional API key, and the chat endpoint path, normally `/chat/completions`. Set it as default. Obtain credentials and the model name from your chosen provider's official dashboard and documentation; check availability, pricing, regional restrictions, CORS support and terms yourself. A provider must support OpenAI-compatible non-streaming `POST /chat/completions` with `choices[0].message.content` and should return JSON as instructed. Test models calls `GET /models`; some providers disable that endpoint even if chat works. The application does not bundle or claim access to any service. A browser CORS error requires a provider-supported browser endpoint or a separately operated secure proxy.

API keys in this personal-use frontend are visible to someone with access to its browser storage. Never use privileged/shared keys, never put keys in source code or publish an export containing secrets. Exports deliberately omit credentials. HTTPS is required except localhost. AI requests send the user-editable learning memory and the latest 12 messages to the chosen provider. Avoid putting sensitive information in the profile or conversations. Inspect provider privacy terms before use.

## Speech contracts

* Browser Web Speech recognition uses `en-US` and `fa-IR`, shows interim transcripts when supported, and requires review before sending. Recognition is not Google Cloud Speech-to-Text and may not be available in all regions or browsers.
* Custom STT is an HTTPS endpoint accepting `multipart/form-data`: `file` (recorded audio) and `language` (`en-US` or `fa-IR`); it returns JSON `{ "text": "..." }`. Optional bearer key. The endpoint must accept browser CORS. Google Cloud's native interface is **not** directly compatible with this contract; a separately hosted adapter is needed. Recordings remain in memory only and are discarded after transcription; no user audio is written to IndexedDB.
* Browser TTS requires an installed matching language voice. Custom TTS accepts JSON `{text, language, voice, rate}` via POST and returns an `audio/*` body, optionally authenticated with a bearer key and CORS. It caches successful generated blobs by SHA-256 of text and configuration, and evicts old/least-recently-used files based on settings. The browser TTS voice selector only enumerates device voices; custom voice identifiers are not currently configurable separately.

## Limitations and testing status

This is a functional foundation, **not the complete production system requested**. In particular, the pronunciation studio compares recognized words and cannot judge phonemes, pronunciation, intonation, stress or fluency. No specialized assessment provider is integrated. There is no automatic CEFR assessment, adaptive speed, AI-generated memory summaries or personalized plan generation, streaming, provider-specific response mapping, automated retry/backoff, playback progress/skip, session timer, Google Cloud-specific adapter, audio feature assessment, or backend. Plans are local fixed-proportion checklists. Memory is user-edited. Vocabulary review uses a simplified SM-2-inspired algorithm. A browser may not provide an American or Persian voice. Offline AI/cloud STT cannot function, while saved data, the shell and previously cached custom TTS audio are available subject to storage and playback limitations. Requests are not queued automatically; failed message text remains in the draft. A failing AI request also leaves its original message in history; resending may create a duplicate transcript. Do not use as a scientific assessment tool.

In the build environment, static serving and JavaScript syntax can be checked without credentials. Real AI, cloud speech, Android microphone, installation, and cross-language voices require user hardware and configured provider accounts and have not been verified. Audio playback and OS storage behavior vary between devices.

## Privacy and data

Settings, transcripts, vocabulary, activity, plan checklists, approximate transcript comparisons and generated audio blobs live in IndexedDB. The unsent draft is in localStorage. User recordings are temporary in memory only. Clear cache, conversations, credentials or all data in Settings. Exports contain learning data and provider configurations with keys removed, but may include private transcripts. Import merges data and can overwrite matching IDs; export first. Treat backups as sensitive.

## GapGPT audio integration

Settings → GapGPT audio API: enter your GapGPT API key; default transcription model `whisper-1`, speech model `gpt-4o-mini-tts`, voice `alloy`. Select GapGPT API for STT and each TTS language under Speech providers, then save both sections. Defaults apply on fresh installs; existing installations must change their selections explicitly. GapGPT's public OpenAI model documentation lists these two audio models and states OpenAI-compatible request structure: https://gapgpt.ir/platform-v2/docs/models/openai . Transcription sends a recorded temporary clip using `POST /v1/audio/transcriptions` with model and language; synthesis uses `POST /v1/audio/speech` with model, input, voice and speed. Live endpoint behavior, model/voice availability and CORS have not been tested without credentials. Browser CORS may prevent direct access, in which case a separately configured secure backend/proxy is required. GapGPT audio processing transmits recordings to its service. The app does not permanently store raw recordings. Whisper transcription cannot evaluate accent or phoneme accuracy.

To use GapGPT for the tutor as well, add a provider with base URL `https://api.gapgpt.ir/v1`, your API key, chat endpoint `/chat/completions`, and a chat model available in your GapGPT account. Audio and chat keys are entered separately. Never send your key through chat.
