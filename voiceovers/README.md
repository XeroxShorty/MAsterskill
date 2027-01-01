# Voiceovers

Synthetic English voiceovers generated with our own Gemini TTS system (`en-US`, voice `Puck`, free tier). Each take ships as:

- `NNN-slug.mp3` — 48 kHz mono MP3, the file to use as `VOICE_FILE` / `assets/voice.mp3`
- `NNN-slug.wav` — original 24 kHz 16-bit mono WAV master
- `NNN-slug.txt` — exact spoken script

| Take | MP3 duration | Spoken words |
|---|---:|---:|
| `040-avalanche` | 39.77 s | 86 |
| `041-sukuna-finger` | 34.30 s | 86 |
| `042-rabies` | 33.18 s | 86 |
| `043-scabies` | 33.09 s | 84 |
| `044-rip-current` | 33.93 s | 88 |
| `045-mono` | 35.50 s | 87 |
| `046-quicksand` | 31.05 s | 86 |
| `047-spider-eggs` | 32.78 s | 86 |

Raw URLs for the production prompt's `VOICE_FILE` (exact repo path works too):

```
voiceovers/040-avalanche.mp3
voiceovers/041-sukuna-finger.mp3
voiceovers/042-rabies.mp3
voiceovers/043-scabies.mp3
voiceovers/044-rip-current.mp3
voiceovers/045-mono.mp3
voiceovers/046-quicksand.mp3
voiceovers/047-spider-eggs.mp3
```

Notes:
- One selected take per release; alternate takes remain local.
- Synthetic voice — use YouTube's altered/synthetic content disclosure when uploading.
- The earlier ElevenLabs MP3s were removed from the repository tree (they remain only in older git history).
