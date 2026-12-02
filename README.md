# Be More 🤖

A small desk robot companion running on an **Orange Pi CM4**. It listens, thinks, talks back and shows an
animated face on a 3.5" screen.

Forked from [brenpoly/be-more-agent](https://github.com/brenpoly/be-more-agent) (built for Raspberry Pi 5) and
being ported to the Orange Pi CM4. **Status: work in progress — hardware gathered, OS installed, porting not started.**

## Current state

- ✅ All main components on hand (list below)
- ✅ Orange Pi Debian 12 (bookworm) **server** image `1.0.6`, kernel 5.10.160, flashed to eMMC
- ⏳ Heatsink/fan to buy
- ⏳ Display, audio, camera bring-up on the Orange Pi
- ⏳ Port `agent.py` from Raspberry Pi to Orange Pi
- ⏳ Hybrid brain: small local model + bigger cloud model on Hugging Face
- ⏳ Face animations for 480×320
- ⏳ 3D-printed enclosure

## Hardware

| Part | Notes |
|------|-------|
| Orange Pi CM4 (RK3566) on carrier board V1.3.1 | 4 GB RAM, 32 GB eMMC, Wi-Fi |
| MPI3508 3.5" HDMI LCD | 480×320 |
| Pi-style camera module + UC-475 dual-camera adapter | compatibility to verify |
| USB audio dongle + clip-on lavalier mic + speaker | |
| HDMI cable, FFC ribbon cables, power supply, microSD | |
| Heatsink + fan | to buy |

## How it works (planned)

```
wake word (openWakeWord) → speech-to-text (whisper.cpp)
  → small local model: routes requests, controls face & screen
      ↳ bigger model on Hugging Face for real answers
  → text-to-speech (Piper, BMO voice) → animated face on the LCD
```

## Differences from upstream

- Orange Pi CM4 instead of Raspberry Pi 5 (no `rpicam-still`, server OS with no desktop, 4 GB RAM)
- 480×320 HDMI screen
- Hybrid local + cloud brain instead of fully local Ollama models

## Credits

Original project and voice model by [brenpoly](https://github.com/brenpoly/be-more-agent). MIT License.
