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

## 2026-12-18: v2, rock-stage studio restyle
**Change:** visual only. Added a stage-lighting background (inline SVG lighting rig, swaying beams, amp stacks, film grain), a rack-unit display with screws, a 41-segment LED meter (2.5 cents a segment), a live waveform scope, and a 3+3 headstock whose tuning pegs are the string buttons. The lights turn green when you're in tune. Fonts: Bebas Neue and Inter.
**Detection logic unchanged.** The YIN function was re-run through the same synthetic test (worst error 0.10 cents this run vs 0.07 in v1; the difference is the random test noise). *Basis: synthetic only.*
**Visual check:** headless Chrome screenshot at 390×844 with simulated A2 −12¢ and D3 +1¢. No console errors. Google Fonts didn't load in the test sandbox, so the screenshot shows fallback fonts.
**Lesson logged:** check access and permissions before planning steps outside the chat. Hit twice in v1 (repo creation, Pages API).
**Performance risk to verify:** the beam animation, blur filter and scope redraw at about 22 fps could load older phones. They are switched off under reduced motion.
