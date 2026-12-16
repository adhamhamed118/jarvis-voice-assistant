# Jarvis: a local voice assistant for Windows

Jarvis is a desktop voice assistant I built for my own PC. You say its name, it answers out loud, and it runs commands on the machine. Speech recognition, the language model and the voice all run locally: no account, no API key, no cloud, and it works offline once it is installed.

[Watch the 39 second demo](demo.mp4)

## What it does

Talk to it and it can:

- open and close programs, open a website, or run a web search
- control media playback and the system volume, including muting
- take a screenshot
- type text into whatever window is in front
- tell you the time and the date
- lock, sleep, shut down or restart the PC, with a minute to cancel
- keep notes, read them back, and set reminders ("remind me in 10 minutes to drink water")

It understands Egyptian Arabic and English and replies in English in short spoken sentences. If it does not understand something it says so instead of making something up.

## The interface

![Jarvis in panel view](screenshot-panel.png)

The assistant is a circle, not a window. It has four shapes: an overlay that leaves only the disc on the desktop with the spoken line under it, a panel with instrument readings, a glass sphere with traces, and a wall of blocks around the disc. Each shape has a full state and a circle-only state, and every shape remembers its own state when you come back to it.

Three themes (sculpt, luxe, tactical) and one colour picker that recolours everything at once: six presets, or any hue you drag to.

![Colour picker](screenshot-colour.png)

![Circle only](screenshot-circle.png)

Keys while the shape has focus: V cycles the shape, C collapses it to the disc, T cycles the theme, E cycles the emblem, K opens the colour picker, 1 to 6 pick a preset colour, the arrows shift the hue, right click quits, double click pauses listening. The choice is saved per Windows user.

A small glyph beside the disc follows the state: a smile when idle, sound waves while listening, dots while thinking, a speech bubble while speaking, and a heart when a reply carries an endearment.

## How it works

| Part | What it uses |
|---|---|
| Wake word | openWakeWord ("hey jarvis") plus a fast transcription check for the Arabic "يا جارفيس" |
| Speech to text | faster-whisper: small for commands, tiny for the wake check, Arabic and English |
| Language model | qwen2.5 14B instruct (4-bit) through Ollama, swappable in the config |
| Voice | Kokoro-82M (Apache-2.0), voice af_heart. edge-tts and an offline Piper Arabic voice as fallbacks, optional XTTS-v2 voice cloning |
| Interface | Python and PySide6, drawn in code |
| Optional extras | camera presence and hand gesture control |

## What it needs

- Windows 10 or 11, a microphone, and about 16 GB of free disk
- No GPU needed. It runs on the CPU; a GPU only makes the language model faster
- Internet during setup only

## Honest notes

- It is a local model, not a film AI. General knowledge answers are reasonable, not expert.
- It does not speak Arabic out loud by default: it understands Arabic and answers in English.
- The wake word is reliable at normal speaking distance with a decent microphone, not across a room.
- Voice cloning is optional, and the result is not a copy of any film character or real person.

## Availability

This is my own project, not a client deployment. The source is not public: I sell it and adapt it to other machines. If you want it, or a version tuned to your setup:

- WhatsApp: +20 100 954 1936
- Portfolio: https://adham-hamed.pages.dev/
