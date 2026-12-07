# Wilson — Voice

Voice is the primary interface. The design goal is simple: **local ears, fast
answers, and no fake success**.

The primary path is on-device. Cloud models receive text, not raw audio. A system
`SpeechRecognizer` fallback may use the platform provider; it is not the main path.

---

## 1. Pipeline

```mermaid
flowchart LR
    Mic[AudioRecord] --> Arbiter[Mic arbiter]
    Arbiter --> Wake[Wake word]
    Wake --> STT[Vosk streaming STT]
    STT --> Norm[Transcript normalizer]
    Norm --> Fast[Fast path]
    Norm --> Agent[Agent]
    Agent --> TTS[System TTS]
    TTS --> Echo[Echo gate / AEC]
    Echo --> Arbiter
```

---

## 2. Modes and microphone ownership

Android does not like two owners of the microphone. Wilson uses one foreground
service and an arbiter:

```text
CALL > ENROLL > DICTATION > WAKE
```

- **WAKE**: always-on listening for the wake word.
- **DICTATION**: capture a command after wake.
- **ENROLL**: record a voice profile.
- **CALL**: bot voice call; wake is disabled, audio focus and AEC are set.

This avoids the “SpeechRecognizer goes silent while another AudioRecord is open”
failure that breaks many Android assistants.

---

## 3. Wake word

- The wake word is configurable; variants for the Russian pronunciation are built in.
- The current implementation is **STT-based matching**, not a dedicated acoustic KWS.
- Follow-up window: after an answer, the user can continue without repeating the
  wake word.
- Wake state expires if the user stays silent.

**Next:** acoustic wake word, VAD and false-wake measurements per hour.

---

## 4. Speech recognition

- **Vosk small-ru**, streaming, on-device.
- Partial hypotheses are aggregated into a stable command.
- A normalizer cleans filler words and punctuation.
- The language is Russian-first; English is supported at the command level.

**Limits:** WER, far-field performance and latency are not yet measured in a
reproducible benchmark. That is a roadmap item, not a claim.

---

## 5. Text-to-speech

- System TTS (Russian voice) is the default.
- Replies are shortened for speech, not read as long markdown.
- Stop words interrupt speech.
- A follow-up window opens after the answer.

**Next:** optional offline TTS (Piper/ONNX) and a cloud voice mode.

---

## 6. Barge-in and echo

- **Barge-in**: the user can interrupt the assistant; TTS stops quickly.
- **Echo gate**: the assistant’s own speech is subtracted from what the microphone
  hears; stop words are not subtracted.
- **AEC**: during TTS, the microphone switches to `VOICE_COMMUNICATION` with hardware
  acoustic echo cancellation.
- A single AudioRecord loop means there is no second microphone owner.

The combination is tested; real-room tuning is ongoing.

---

## 7. Speaker identification

- Vosk speaker embeddings are stored locally.
- Cosine similarity identifies a known speaker.
- It is **identification, not authentication**; a far-field voice is not a password.
- The result can gate a confirmation flow; it must not silently grant dangerous
  permissions.

**Next:** stronger embeddings, anti-spoof gate, per-person roles.

---

## 8. Voice calls with bots

- Start from the bot menu (device mode).
- The bot’s speech is played through TTS; the user’s speech is transcribed locally.
- Call states: starting, listening, speaking, reconnecting, interrupted, failed,
  ended.
- A transcript row appears in the chat; the call can be muted, interrupted or ended.

**Current gap:** a call requested by text needs a pending-confirmation path. The bot
menu works; the tool path is next.

---

## 9. Grok Voice plan

Grok Voice is a **planned, opt-in cloud mode**, not a replacement for local wake:

- WebSocket: `wss://api.x.ai/v1/realtime` (OpenAI Realtime-compatible);
- model: `grok-voice-3.0` / `grok-voice-latest` (verify current alias);
- pricing: about $0.08 per minute of audio;
- languages: 20+ claimed, Russian listed; **verify in the eval**;
- ephemeral tokens for client apps, not a long-lived API key in the APK;
- fallback: local Vosk + system TTS when the network is unavailable.

The integration must be explicit: a toggle, a visible cloud indicator and a local
fallback. Otherwise Wilson loses its main advantage.

---

## 10. Metrics to measure

| Metric | Why |
|---|---|
| False wakes per hour | Always-on usability |
| WER (RU/EN, far-field) | Command quality |
| End-of-speech → first audio (p50/p95) | Conversation feel |
| Barge-in stop time | Interruptibility |
| Battery per hour | Wall-panel viability |
| Call success rate | Bot calls |

These numbers are not published yet. They are part of the next phase.

---

## 11. Current limits

- Wake is STT-based, not acoustic KWS.
- VAD and endpointing are still heuristic.
- Speaker ID is identification, not authentication.
- Voice calls are beta; the text-tool path needs confirmation.
- Grok Voice is not integrated.
