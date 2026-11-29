# Anvil 1.15.2 (beta) — for Windows

The same instrument, with a way back to the site. Anvil is a live synth and groovebox:
acid, wavetable, FM, string, drum, granular and sampler engines behind a step sequencer,
song arranger, a seven-slot FX rack and a tuning studio.

## What changed in 1.15.2

- **Site links in the title bar.** MODDYS (moddys.net) and DOWNLOADS
  (moddys.net/moddys-downloads.html) now sit beside the utility keys, so the
  full-window instrument is no longer a dead end. They are ordinary links, keyboard
  reachable, and they never touch the audio engine.
- **Version label** reads v1.15.2 in the status bar.

Everything else is 1.15.1: the PERFORM velocity engine (vel.curve shapes played
velocity, vel.sens moves the filter with key response) and the boot drain fix.

## Verification on these bytes

- app build `d1a4d843` (index.html 6,153,338 B,
  sha256 d1a4d8432a69a118bffcef866e4d39474b7e46ad1b511fdce367e0c8046c5f0e)
- rigs green: smoke 81/0, a11y 37/0, cockpit 21/0, fit 49/0
- the rest of the 1.15.1 battery ran on the previous app build (ccaff458); the delta is
  additive markup and CSS plus the version string
- installer: Anvil-1.15.2-Setup.exe 100,937,784 B,
  sha256 7394b91fd746a9c6f972f5fd9c65b140e4babbfb832020725cf97b59e80bc8e0

## Install

Download the .exe (or the .zip from moddys.net, which unpacks to the same exe), run it —
it installs for your user only, no admin prompt. SmartScreen will warn because the build is
not code-signed: More info → Run anyway. Your projects, sessions, takes, packs and settings
live in %APPDATA%\Anvil and survive upgrades and uninstalls.
