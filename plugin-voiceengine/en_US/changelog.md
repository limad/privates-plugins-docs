---
layout: default
title: Voice Engine — Changelog
lang: en_US
pluginId: voiceengine
---

# Voice Engine changelog

## Version in development

### 03/12/2026

- **New**: **Microsoft Edge** provider, free and with no account: Microsoft's natural voices (Ava, Andrew, Denise,
  Henri…) without installing 9router. A long text starts playing before it is entirely ready.
- **New**: **Microsoft Azure Speech** provider, Microsoft's official service (free tier): the same voices, voice styles
  (cheerful, sad, whispering…), speech and listening.
- **New**: the **Test** window compares several profiles: the same sentence goes through each ticked profile, with
  the time, size, sound quality (kHz, kbit/s, length) and a player for each; the single test also shows the quality.
  Closing the window stops the comparison.
- **Improvement**: with 9router, a long streamed answer starts sooner (about 0.6 s instead of 1 s on a phone).
- **Fix**: with 9router, a text containing "&", "<" or ">" is no longer refused by the voice.
- **Fixes (operational audit)**: in a scenario, the **Title** field of "Say" and "Play sound" is back (output
  choice, as the documentation says); when the fallback profile speaks, the "Last URL", "Last file" and "Last
  transcript" commands of the requested profile follow; a refused key or an unreachable server in streamed playback
  goes to the fallback at once; output failures (Jeedom command, SSH, box speaker, AIA Voice) and an empty text show
  in "Last error"; a deleted profile is no longer kept as default or fallback profile; a comparison ("<18 °C") is
  no longer swallowed by the voice; the AIA Voice output is no longer lost on save when AI Assistant is disabled; the
  "Other server" preset no longer unticks the voice.
- **Reliability**: two simultaneous requests for the same text pay for the sound once; a cut sound (Wyoming server
  stopped midway) or an empty one is no longer kept in the cache; a missing or busy sound card is reported and no
  longer blocks playback on the box; SSH machine switched off: failure in 5 s; cache also purged during the day when
  it exceeds its size; changing the voice of the default profile clears the Jeedom TTS engine cache.
- **Health**: cache size exceeded, ssh2 extension, ai_proxy, 9Router, AI Assistant, missing required key, default or
  fallback profile not found; "Refresh" also updates the profiles.
- **Fixes**: "Turn off the subtitling" is no longer erased from listening; with the ai_proxy or 9router preset and an
  address typed in the profile, the plugin being stopped no longer prevents using that address.
- **Security and reliability**: the plugin's OpenAI key is never sent unencrypted; a received sound can no longer
  make the box read another file; sound conversion capped in length and size; Google voice capped in time and size;
  a server that streams something other than MP3 goes through the whole sound; SSH output: a blocked playback no
  longer waits forever.

### 02/12/2026

- **Fix**: a long streamed voice from ai_proxy (or another OpenAI-compatible server) shows its real length: a phone
  or a speaker could display a few seconds for a 24 s answer.
- **Improvement**: on the profile page, Groq and OpenRouter say a key is required ("None" in red instead of "not
  needed").
- **Fixes**: daily limit reached during a streamed voice: the error is no longer recorded twice; rephrasing with AI
  refuses an abnormally long answer.

### 01/12/2026

- **Fixes**: two players opening the same streamed voice at once no longer make it (and count it) twice; choosing the
  ai_proxy preset no longer blocks saving the profile; a Groq profile (listening only) no longer thinks it can speak;
  "Turn on the subtitles" or "Bye bye" are no longer erased from listening; a badly encoded transcript is no longer
  lost; the 5,000-character limit also applies to sentence-by-sentence "Say" on the box.
- **Security**: the ai_proxy, 9router or OpenAI key is no longer sent to another address typed in the profile; a
  streamed voice from an OpenAI-compatible server is capped in size and time, with no retry after a refusal; a stream
  is cut as soon as a response is invalid; a sound copied over SSH is readable by the remote account only.

### 29/11/2026

- **Change**: the plugin's technical id becomes `voiceengine` (no "_", a Jeedom Market rule). Profiles, commands and
  settings from an earlier version are carried over automatically; only scenarios or scripts that called the plugin
  by its old name need updating.
- **Improvement**: new icon.
- **Security**: "Play sound" on the box speaker now downloads the sound first and refuses addresses that redirect
  elsewhere (they bypassed the allowed addresses list); with an SSH key, the passphrase is never sent to the remote
  machine; error messages are always shown as plain text.
- **Fixes**: a streamed voice switches to the fallback profile when the daily limit is reached (instead of an
  error), and a second player gets that sound too; badly encoded text is no longer mixed up with another in the
  cache; a WAV recording with a wrong header no longer blocks Wyoming listening; a server that sends endlessly is cut
  off; "Play sound" keeps the real format of m4a, opus, webm and aac files.
- **Improvement**: listening better ignores words made up on a noise or silence ("you", "Спасибо.", text in
  another alphabet than the expected language): a chime before a question no longer ends up in the dictated message.
- **Improvement**: the 9router preset also offers listening (`groq/whisper-large-v3-turbo`): 9router relays it to
  Groq, which must be connected in the 9router dashboard (*Media Providers* → *Speech To Text*).
- **Improvement**: streamed voice from an OpenAI-compatible profile (9router, Edge…) starts faster on a long text:
  first sound in 0.3–0.45 s instead of 2.4 s for 1,500 characters (text sent in groups of sentences).

### 28/11/2026

- **New features**: new **Wyoming** provider (Piper, Whisper… on your network, no cloud); much faster **Gemini** voice
  (first sound in under a second, whole sound in 1.5 s instead of 6 s); streamed sound for Mistral too; **Rephrase with
  AI** box (text rewritten for speech by ai_proxy); **Clone** button to create a voice from a recording (ElevenLabs,
  Cartesia, Mistral).
- **Improvement**: tables and bullet points are read aloud better.
- **New feature**: new **AIA Voice device** output: "Say" has the text announced by a phone or tablet paired in AI
  Assistant. AI Assistant can also use Voice Engine profiles for its voice and listening.
- **Security**: the spoken text and error messages can no longer contain HTML (it was displayed as is in widgets);
  sound links valid for seven days at most; "Play sound" can be limited to some machines (plugin configuration); the
  diagnostic sent to the forum no longer contains the box address.
- **Fixes**: emptying the cache no longer cuts a sound being streamed; the daily character limit is respected even
  when several voices are made at the same time; a voice server that answers endlessly no longer blocks the box.
- **New feature**: **From AI Assistant** tile to create, in one click, the voice and listening profiles that copy AI
  Assistant's settings.

### 27/11/2026

- **New features**: "Load voices" also works for 9router (Edge voices), ai_proxy (Marie voices) and OpenAI; choice
  of the box sound card; **sentence by sentence** playback on the box (a long text starts sooner); **streamed sound**
  to another plugin (Chromecast, Sonos…); new **speaker of another machine (SSH)** output; **listening with Gemini**.
- **Fixes**: cleaner end of short sounds on the box; clear message when a provider has run out of credit (instead of
  "key refused"); OpenAI listening moved to the model that replaces those shut down in February 2027.
- **New features and fixes**: "Import from AI Assistant" button in the configuration, which copies the provider keys
  (keys already entered are kept); the ai_proxy preset now finds the ai_proxy address and key on its own, and can now speak as well as listen
  (Mistral voices, with an up-to-date ai_proxy).
- **Fix**: the 9router preset now takes the key from the 9Router plugin on its own; without it, recent 9router
  versions refused to speak.

## 0.1.0 (2026-11-26)

- **First version**: one equipment per voice or listening profile, with the provider of your choice: 9router and
  ai_proxy (on the box), OpenAI, Groq, OpenRouter, ElevenLabs, Mistral Voxtral, Gemini, Cartesia or Google Translate (free).
- **Commands for your scenarios**: Say, Create file, Play sound, Transcribe.
- **Where the sound goes**: box speaker, or another plugin that plays a link (Chromecast, Sonos, voice satellite…).
  Links to sounds are protected and valid for one hour.
- **Lower costs**: the same sentence with the same voice is made (and billed) only once; daily character cap;
  fallback profile when a provider does not answer.
- **Voice of all Jeedom**: the plugin can replace the Jeedom TTS engine.
- **Test** (listen to a voice, try listening) and **Health** windows.
- Interface translated into English.
