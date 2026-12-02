# Be More 🤖

A small desk robot companion running on an **Orange Pi CM4**. It listens, thinks, talks back and shows an
animated face on a 3.5" screen.

Forked from [brenpoly/be-more-agent](https://github.com/brenpoly/be-more-agent) (built for Raspberry Pi 5) and
being ported to the Orange Pi CM4. **Status: work in progress — hardware gathered, OS installed, enclosure v1 designed, porting not started.**

## Current state

- ✅ All main components on hand (list below)
- ✅ Orange Pi Debian 12 (bookworm) **server** image `1.0.6`, kernel 5.10.160, flashed to eMMC
- ⏳ Heatsink/fan to buy
- ⏳ Display, audio, camera bring-up on the Orange Pi
- ⏳ Port `agent.py` from Raspberry Pi to Orange Pi
- ⏳ Hybrid brain: small local model + bigger cloud model on Hugging Face
- ⏳ Face animations for 480×320
- 🟡 3D-printed enclosure: parametric v1 designed (OpenSCAD), parts still to measure before printing

## Hardware

| Part | Notes |
|------|-------|
| Orange Pi CM4 (RK3566) on carrier board V1.3.1 | 4 GB RAM, 32 GB eMMC, base board 85 × 56 mm, Wi-Fi only |
| MPI3508 3.5" HDMI LCD | 480×320 |
| Pi-style camera module + UC-475 dual-camera adapter | compatibility to verify |
| USB audio dongle + clip-on lavalier mic + speaker | |
| HDMI cable, FFC ribbon cables, power supply, microSD | |
| Heatsink + 30 mm fan | to buy |
| 2× 18650 cells + UPS board | to buy, lives in the base |

## How it works (planned)

```
always listening: wake word "Hey BMO" (custom openWakeWord model) → speech-to-text (whisper.cpp)
  → small local model: routes requests, controls face & screen
      ↳ bigger model on Hugging Face for real answers
  → text-to-speech (Piper, BMO voice) → animated face on the LCD
```

## Enclosure (v1)

A cute rounded teal head (`#5FC4B4`) with the screen as its face, tilted back ~10° on a heavier base (`#3E9E8F`).

- **Head** ~112 × 93 × 63 mm: front shell + back shell, rear fan exhaust, side intakes
- **Top**: camera pod (lens angled down to look level) and mic pinholes, away from fan and speaker
- **Chin**: speaker grille with a swappable insert for Ø28–40 mm speakers
- **Base** ~116 × 80 × 48 mm: 2× 18650 + UPS board, USB-C charging on the back
- No buttons, no Ethernet opening; fits a 180 × 180 mm print bed

Open items: measure screen stack and LCD power, board port heights, speaker, UPS board; make the base slimmer;
test-print the bezel before the full print.

## Differences from upstream

- Orange Pi CM4 instead of Raspberry Pi 5 (no `rpicam-still`, server OS with no desktop, 4 GB RAM)
- 480×320 HDMI screen
- Hybrid local + cloud brain instead of fully local Ollama models
- Always-on wake word, no push-to-talk; battery powered, Wi-Fi only

## Credits

Original project and voice model by [brenpoly](https://github.com/brenpoly/be-more-agent). MIT License.
