# Guitar tuner

A browser guitar tuner. It listens to the microphone, works out which string you plucked, and shows how many cents sharp or flat you are.

**Live:** https://jardakrecek.github.io/guitar-tuner/

## Features
- Detects the string automatically. You can also tap a string to lock onto it.
- Shows the note, the frequency, the cents offset and a needle on a ±50-cent scale.
- Tells you whether to tighten (flat) or loosen (sharp).
- Gives a string a green dot once it holds within ±3 cents for 0.5 s.
- Six tunings (Standard, Drop D, Eb, Open G, DADGAD, Open D) and an adjustable A4 reference (415–466 Hz).
- Runs entirely on your device, with no build step and no dependencies.

## Look
A rock-stage studio unit: stage-light background, rack display with LED meter and waveform scope, and a 3+3 headstock with peg buttons. The lights go green when you're in tune.

## How it works
- Web Audio `getUserMedia`, with echo cancellation, noise suppression and AGC turned off.
- A 55 Hz high-pass filter, then a 4096-sample analysis window, checked about every 45 ms.
- **YIN** pitch detection (cumulative mean normalised difference, threshold 0.12) with parabolic interpolation.
- A median of the last 5 readings to steady the needle.
- The target is the closest string in the chosen tuning within 400 cents. Beyond that it falls back to the nearest chromatic note.

Microphone access needs a secure context (HTTPS or localhost).
