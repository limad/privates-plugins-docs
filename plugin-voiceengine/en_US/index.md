---
layout: default
title: Voice Engine — Voice and listening for the box (TTS, STT)
lang: en_US
pluginId: voiceengine
---

# Voice Engine

Voice Engine is the **voice** (text → speech) and **listening** (speech → text) engine of your Jeedom box.

Each equipment is a **profile**: a provider, a model and a voice. You can have several profiles (a soft voice for the
evening, a fast voice for alerts, a Voxtral listening profile…) and use them in your scenarios.

## Providers

| Provider | Voice | Listening | Key | Notes |
|---|---|---|---|---|
| **OpenAI-compatible** | yes | yes | depends on the server | 9router (**free** edge-tts and google-tts voices; listening `groq/whisper-large-v3-turbo` if Groq is connected in 9router, *Media Providers* → *Speech To Text*), ai_proxy (Mistral Voxtral voice and listening with ai_proxy's Mistral account), OpenAI (`gpt-4o-mini-tts`, tone instructions, shut down by OpenAI on January 6, 2027; listening `gpt-transcribe`), Groq (Whisper listening, free tier), OpenRouter (Fish Audio, Kokoro…; listening requires at least $0.50 of credit), local server (Kokoro-FastAPI, Speaches, Piper). "Load voices" lists the 9router Edge voices, the ai_proxy Marie voices, and the OpenAI or local server voices. |
| **ElevenLabs** | yes | yes (Scribe) | yes | Very natural voices. "Load voices" button. The key needs the "speech_to_text" permission for listening. "Clone" button (ElevenLabs paid plan). |
| **Mistral (Voxtral)** | yes | yes | yes | Voxtral TTS voice (hosted in Europe), Voxtral listening. Audio requires a paid Mistral subscription (otherwise "HTTP 402"). Streamed sound, "Clone" button. |
| **Gemini** | yes | yes | yes | 30 preset voices, free style ("warm", "whispered"…). Listening with Gemini models (`gemini-3.5-flash-lite` by default). Without a style, the voice is streamed (first sound in under a second). |
| **Cartesia (Sonic)** | yes | — | yes | The lowest latency. French voices (including Canadian, Belgian and African accents). "Clone" button. |
| **Google Translate** | yes | — | no | Free, no account, average quality. Handy as a fallback. |
| **Microsoft Edge** | yes | — | no | Free, no account: Microsoft's natural voices (Ava, Andrew, Denise, Henri…), through Bing Translator's read-aloud service (unofficial service, like Google Translate). Style field: speed (`+20%`, `-10%`). A long text is sent in pieces: the first one plays while the next ones arrive. |
| **Microsoft Azure Speech** | yes | yes | yes | Microsoft's official service, same voices as Edge (and their styles: `cheerful`, `sad`, `whispering`… depending on the voice). Create a **Speech** resource on portal.azure.com (free F0 tier: 500,000 speech characters and 5 h of listening per month), then enter its key and **region** (e.g. `westeurope`) in the plugin configuration. Streamed speech; listening up to one minute per message. |
| **Wyoming** | yes | yes | no | Voice server on your network, the one Home Assistant uses: Piper for speech (port 10200), Whisper for listening (port 10300). Nothing leaves the house. "Load voices" lists the voices installed on the server. |

Keys are entered **once** in the plugin configuration (one per provider). A profile can have its own key (the
equipment "API key" field). Keys never leave the box.

## Getting started

1. **Plugins → Plugin management → Voice Engine**: enable the plugin, enter the keys of the providers you use, save,
   then click "Test" next to each key.
2. **Plugins → Multimedia → Voice Engine → Add**: name the profile, choose the provider, the model and the voice (the
   "Load voices" button lists the voices of your account), then save. If AI Assistant's voice is already set up, the
   **From AI Assistant** tile creates the profiles that copy its settings (Voice tab): a profile that already does the
   same thing is not created again, and AI Assistant is not changed.
3. **Test**: listen to the profile directly in the browser, and try listening with a round trip (the sentence is spoken
   by a voice, then transcribed). The **Compare** section has several ticked profiles say the same sentence, one after
   another, with the time, size and quality of each sound.

## Commands

| Command | Role |
|---|---|
| **Say** | Speaks the message on the profile output (see below). |
| **Create file** | Makes the sound without playing it. "Last file" gives its path on the box, "Last URL" an address for another device. |
| **Play sound** | Plays an existing audio file (path in the Jeedom folder or in /tmp) or a URL (the accepted machines can be limited in the plugin configuration). On the box speaker, the URL's sound is downloaded first (25 MB max); an address that redirects elsewhere is refused: give the final address of the sound. |
| **Transcribe** | Transcribes an audio file (path in the message); the text goes to "Last transcript". |
| Last text spoken, Last file, Last URL | Result of the last sound. |
| Characters today | Characters synthesized today with this profile (sounds already in the cache do not count). |
| Last transcript | Text of the last listening. |
| Last call duration, Last error | Monitoring ("Last error" is empty when all is well). |

Voice commands only exist when "This profile speaks" is checked, listening commands when "This profile transcribes" is (a command used by a scenario, a view or a design is kept).

## "Say" output

- **None**: the sound is only made (file and URL).
- **Box speaker**: played by `ffplay`. Playbacks follow one another without overlapping. The sound card is chosen in
  the plugin configuration. **Sentence by sentence** (ticked by default): a long text starts playing as soon as its
  first sentence is ready, the next ones are made during playback.
- **Jeedom command**: the sound is sent to an action command of another plugin (Chromecast, Sonos, voice satellite,
  kiosk browser, **Announce** command of a homeDash screen…). The "Content sent" field accepts `#url#` (sound address), `#text#` (spoken text) and `#file#`
  (local path). **Streamed sound**: the command immediately receives an address whose sound arrives while it is being
  made (playback starts sooner); untick it if a player needs a complete file.
- **Speaker of another machine (SSH)**: the sound is copied to the machine (Raspberry Pi, PC…) then played by the
  profile's playback command (`mpg123 -q #file#` by default). Password or key login (with a key, the password field is its passphrase and is never sent to the machine); the machine's fingerprint is
  recorded on first connection, and a machine whose fingerprint changes is refused. Requires the **ssh2** PHP
  extension on the box (`php-ssh2` package); without it, this output returns a clear message.
- **AIA Voice device** (when the AI Assistant plugin is installed and a phone or tablet is paired in it): the text is
  announced by the chosen device, by all devices or by those of a room. The device reads it with its own voice (the
  one set in AI Assistant), not with the profile's voice. **Urgent**: read even in night mode. This output reads
  text: "Play sound" does not use it.

In a scenario, the **Title** field of "Say" or "Play sound" can pick another output than the profile's: `none`,
`local`, `cmd`, `ssh` or `aia`.

## AI rephrasing

**Rephrase with AI** box of a speech profile: before being spoken, the text is rewritten for speech by an ai_proxy
model ("21.5°C" becomes "twenty-one point five degrees", short sentences, no formatting). An optional **instruction**
changes the tone ("warm, informal", "very short"). The model is chosen in the plugin configuration
(`mistral-small-latest` by default). The same text is only rewritten once (kept 30 days); if ai_proxy does not answer,
the text is spoken as is.

## Cloned voices

**Clone** button next to the Voice field (ElevenLabs, Cartesia, Mistral): send a clean recording of one to a few
minutes, a single person, no music. The voice is created on the provider account and its id is put in the Voice
field: save the profile to use it. Only clone a voice whose owner agreed. Cloning may require a paid plan with the
provider.

## Links to sounds

Sounds are served through a **signed**, **time-limited URL** (one hour by default, seven days at most): a Chromecast or a satellite can
play it without a Jeedom account, but nobody can guess the address of another sound. The address given to devices is
the Jeedom internal access (configurable: external access).

## Outgoing connections

Besides the providers chosen in your profiles, Voice Engine connects to:
- **GitHub**, on install and update: download of the "iso" widget pack used by the commands;
- **Microsoft** (`speech.platform.bing.com`), only for "Load voices" on a 9router profile when 9router does not give its
  list of Edge voices.

## Jeedom TTS engine

Voice Engine can replace the Jeedom TTS engine (Pico, eSpeak): **Settings → System → Configuration → TTS engine →
Plugin Voice Engine**. Every plugin using the Jeedom speech synthesis then uses the **default voice profile** (plugin
configuration).

## Cap and fallback

- **Daily cap**: maximum number of characters per day and per profile (paid providers bill per character). Beyond it,
  the profile refuses to speak until the next day.
- **Fallback profile**: used if the provider fails (network, quota, cap). Example: ElevenLabs with Google Translate as
  a fallback. The info commands of the requested profile (last file, last URL, last transcript) then follow the
  fallback's sound or text; its "Last error" keeps the failure.
- **Length**: 5,000 characters at most per text; beyond that, the end is cut (noted in the log).

## Cache

Every sound is kept: the same sentence with the same voice is made (and billed) only once. The cache is limited in
size and age (plugin configuration) and cleaned every night. The "Empty" button deletes it entirely.

## Health

The **Health** window checks ffmpeg and ffplay, the cache, the Jeedom TTS engine, the default profiles and the keys,
and shows for each profile its characters of the day and its last error (updated live).

## Formats

Sounds are MP3. Other formats (WAV 16 kHz, FLAC 48 kHz, OGG) are produced by ffmpeg on demand (Test window, and later
other plugins). Without ffmpeg, a sound stays in the provider's format (WAV for Gemini).
