# Audit and study log: guitar tuner

## Skill exercised
Delegating a small real-time signal-processing build to an AI, then checking its output with evidence. **Afterwards you should be able to:** explain how YIN pitch detection works, why octave errors happen on low strings, and how to test a DSP claim independently.

## 2026-12-18: v1
**Decisions**
- Claude artifacts were ruled out because the sandbox blocks the microphone (checked against the artifact capability list; no mic capability exists). Hosted on GitHub Pages for HTTPS instead.
- YIN was chosen over plain autocorrelation or FFT peak picking because it holds up better against octave errors when the fundamental is weak (low E).
- DSP chain: 55 Hz high-pass, 4096-sample window, median of 5 readings.

**Verification so far**
- Synthetic test on the 6 standard pitches × 5 detunings × 3 harmonic profiles, including a weak fundamental: worst error 0.07 cents. *Basis: synthetic signals only.*
- Not yet verified: real microphone, real guitar, background noise, iPhone Safari behaviour.

**Open checks (owner: Jarda)**
- [ ] A 440 Hz reference tone shows A4 at about 0¢
- [ ] Each open string detected correctly, especially low E
- [ ] Works on iPhone Safari over Pages

**Prediction (made before testing):** _to fill in_
