# Lip sync from the words, not the loudness

**Status:** proposal, 2026-12-22. Nothing in the Oracle's code has changed yet.
**Why:** the same method was built and tested on another talking character of ours (a photo-based, bearded man). The founder's
verdict on its lips: "90% there", and "much better than it is now" for the Oracle.

## The idea in one line

Today the Oracle's mouth guesses a shape from the sound. We already know the words being said. So take the sounds from the
**words**, and use the audio only to find out **when** each one happens.

## What the Oracle does today

`oracle-audio.worklet.ts` measures nine frequencies per audio block, sorts the result into a mouth class, and
`OracleAvatar3D.tsx` drives the morph targets from that class.

| Finding | Where | Effect |
|---|---|---|
| Loudness and spectrum cannot tell M from N, or F from S | `classify()` in the worklet | lips miss the sounds people lip-read |
| The catch-all class `C` maps to `viseme_aa` | `ORACLE_TO_OVR` | any unclear sound opens the jaw |
| The main path never emits `I`, `O`, `U` or `S` (only the analyser fallback in `PCMPlayer.ts` emits `I`, `O`, `S`) | `classify()` | OH, OO and S have no class of their own in normal use |
| TH, CH, N and R morphs exist but no class reaches them | `OVR_NAMES` against `ORACLE_TO_OVR` | 4 of the 15 shapes in `hero3.glb` are never driven |
| `viseme_PP` is added whenever `openness < 0.55` | "Lip closedness driver" | half-closed lips on most sounds, instead of a full close on M, B, P |
| A 128-sample block at 24 kHz is about 5 ms | `process()` | too short to read a low voice; the class flickers |
| The mouth follows the sound with a smoothing delay | `lerpState`, then a second lerp in `useFrame` | lips arrive late; real lips arrive early |

`outputAudioTranscription` is already on in `useGeminiSession.ts`, and `OracleConversation.tsx` already collects
`serverContent.outputTranscription.text`. The words are there. The mouth just never sees them.

## The method

1. **Words to phonemes.** A small word list plus letter-to-sound rules gives ARPAbet phonemes with stress ("faucet" = `F AO S IH T`).
   Try numbers both ways they can be read and keep the reading that fits the audio better.
2. **Sound to features.** Every 10 ms: a few cepstral values, energy, and their change over time.
3. **Forced alignment.** A left-to-right hidden Markov model, three states per phoneme, one Gaussian per state, solved with Viterbi.
   It answers "when is this M?", never "what was said?". That is why it can be tiny and run in the browser.
   Pauses are free after a full stop, cheap at a comma, and expensive inside a phrase.
4. **Phonemes to mouth keys.** Each phoneme has a shape, a size and a **hold** (how firmly it resists its neighbours).
5. **One smooth curve, slightly early.** The mouth runs 45 ms ahead of the audio. Do not switch or cross-fade between shapes: that looked
   choppy to the founder. Average where the sounds want the mouth over a short bell around "now" (about 34 ms for the jaw, 38 ms for lip
   corners and pucker, 26 ms for the tongue). The bell is centred, so it adds no delay, but it needs about 0.12 s of look-ahead.
   Then lay the closures on top, easing in over 130 ms and out over 160 ms.
6. **Fall back softly.** If a stretch has no text yet, read the shape from the sound (sum the model's scores over groups of phonemes),
   then cross-fade to the words over 70 ms when they arrive.

### The rules that made the visible difference

- **M, B, P always shut fully**, for at least 50 ms. Never scale them by loudness, never average them with a neighbour.
- **F, V always put the lip on the teeth**, for at least 45 ms.
- Widen those closures by taking time from the softer sounds beside them.
- T, D, N, K, G barely shape the lips: hold 0.5, so the vowel next to them wins.
- Before OO, W and OH the lips round early, during the consonant.
- A closing sound shuts the mouth but keeps the rounding and the tongue around it ("few", "you buy"). Treating it as one whole pose erases the OO.
- The jaw has a natural top speed. Shut to wide open in one or two frames is what reads as choppy.
- Two-part vowels travel: AY, EY, OW, AW and OY each have a start shape and an end shape.
- Vowel size follows stress, length and loudness. Weak syllables hardly move.
- Nod on stressed vowels, blink near phrase starts. Moving the head off loudness alone looks mechanical.

## Mapping to the Oracle's 15 morphs

The Oracle's head has a richer mouth than the test character, so go straight from phoneme to morph. Skip the letter classes: our letters,
Rhubarb's letters and `visemeDetector.ts` all mean different things (Rhubarb `A` is **closed**, here `A` is **open**).

| Phonemes | Morph | Hold |
|---|---|---|
| M B P | `viseme_PP` | 3, must be seen |
| F V | `viseme_FF` | 3, must be seen |
| W UW | `viseme_ou` | 2.5 |
| L | `viseme_DD`, tongue-tip if one is added | 2.2 |
| TH DH | `viseme_TH` | 1.2 to 1.6 |
| CH JH SH ZH | `viseme_CH` | 1.6 |
| S Z | `viseme_SS` | 1.4 |
| AA AE AH | `viseme_aa` | 1 |
| EH | `viseme_E` | 1 |
| IH IY | `viseme_ih` | 1 |
| AO UH | `viseme_oh` | 1 |
| R ER | `viseme_RR` | 0.8 to 1 |
| Y | `viseme_ih` | 0.7 |
| T D | `viseme_DD` | 0.6 |
| N NG | `viseme_nn` | 0.5 |
| K G | `viseme_kk` | 0.5 |
| HH | none, take the next vowel | 0.2 |
| AY / EY / OW / AW / OY | `aa` to `ih` / `E` to `ih` / `oh` to `ou` / `aa` to `ou` / `oh` to `ih` | 1 |
| pause | `viseme_sil` | 0.8 |

When a closure is active, drive every open-jaw morph to **0** as well. In `hero3.glb` the `viseme_PP` morph moves very little
(`3js-avatar-refactor.md`: 0.00246 against 0.02170 for `aa`), so it cannot pull an open jaw shut by itself.

## Where it plugs in

1. **Clock.** `PCMPlayer.feed()` posts PCM into the worklet's ring buffer, so arrival time says nothing about when a sound is heard.
   Have the worklet count the real samples it dequeues (not the zero-fill) and post that count with its `viseme` message.
   That count is the voice clock. The legacy fallback path schedules its own buffers and needs its own start times.
2. **Audio tap.** In `PCMPlayer.feed()`, hand the same samples to the aligner, on the main thread or a Worker. Not in the audio thread.
3. **Text tap.** In `OracleConversation.tsx`, pass each `outputTranscription.text` chunk to the aligner as it arrives.
   **Strip the hidden `ORACLE_SCORE` / `SEEKER_IRL` blocks first**, or the aligner will look for words nobody hears.
4. **Resets.** On `interrupted`, on `PCMPlayer.stop()` and on page suspend: drop everything and close the mouth. On `turnComplete`: finish the line.
5. **Avatar.** `OracleAvatar3D.tsx` reads a weight per morph instead of one class. Remove the "Lip closedness driver" and the
   `CO_ARTIC` extras on this path, since the blend already covers both. Keep the frame smoothing very light, or it will undo the 45 ms lead.
6. **Keep the current detector** as the last fallback behind a flag, so the two can be compared side by side.

The lore narration is the easiest first test: fixed audio, and its script is already in `useLoreSequence.ts`.

## What was measured on the test character

| Check | Result |
|---|---|
| Lip-read sounds (M B P F V W OO L) that reached their shape, 20 s clip in the Oracle's own lore narration | 24 of 24 |
| Same check, two new voices with a different script | 22 of 24 and 23 of 24; every M, B, P, F and V landed |
| Simulated live stream, text arriving with its audio | 97% of frames led by words, 23 of 24 |
| Simulated, text 0.4 s behind its audio | 94%, 22 of 24 |
| Simulated, no text at all | 16 of 24, from the sound alone |
| Simulated, text after the word was already heard | 3 to 6 of 24 |
| Size | about 43 KB gzipped, no packages |

**Read this honestly:** the live-stream rows are simulations. Only the text timing below comes from a real call. "Reached its shape" is measured from the pose data, for at
least one frame. Spanish timing has not been tested. Nothing has been tried on the Oracle's 3D head.

## Text timing, measured on a real live call

One live call with the test character, reported 2026-12-22:

- Captions arrive **with** their sound, not ahead of it.
- Once a reply is running, about 1.0 to 1.4 s of audio is buffered, so the words are known well before they are heard.
- The first words have almost nothing in hand (0 to about 0.1 s).

So **hold playback 0.3 to 0.4 s at the start of each reply**. Without that, the first words are mouthed from the sound alone.
Log the same number on the Oracle's own call before trusting it here: it is one call, on another character.

## Done means

- [ ] Every M, B, P in the lore narration closes the lips for at least one drawn frame, and every F, V shows lip on teeth
- [ ] Text lead time logged on a real Oracle call, and the first words of a reply are mouthed from the words
- [ ] Barge-in closes the mouth at once and the next reply starts clean
- [ ] No hidden score text reaches the aligner
- [ ] Frame rate on a real phone is no worse than before
- [ ] The founder compares old and new side by side and picks

## Source

The working engine is TypeScript with 21 passing unit tests and lives in our private workspace. It is not copied here because
this repository is public. Ask for it there when this work starts.
