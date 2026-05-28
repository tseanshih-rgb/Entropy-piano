# Entropy Piano

A speculative virtual instrument built in Pure Data (Pd) for the course **DT2213 Musical Communication and Music Technology** at KTH Royal Institute of Technology.

> *"You can play your computer keyboard as a piano, but you might never get what you want."*

---

## Concept

Entropy Piano explores the idea of **irreversible transformation through interaction**. Every keypress permanently alters the instrument's sonic state — pitch drift accumulates, distortion layers build, and timbre thickens. There is no reset, no undo. The instrument degrades (or evolves) with use, embodying the thermodynamic principle of entropy: a system that only moves toward greater disorder.

The design intentionally subverts the expectation of a controllable instrument. It is both playable and unruly — a commentary on control, agency, and the passage of time in musical performance.

---

## How to Play

### Setup
1. Open `Entropy_Piano.pd` in Pure Data.
2. Enable audio (DSP on).
3. Use your computer keyboard to play.

### Key Mapping

The keys map to one octave from C4 to C5:

| Key | Note |
|-----|------|
| `a` | C4  |
| `w` | C#4 |
| `s` | D4  |
| `e` | D#4 |
| `d` | E4  |
| `f` | F4  |
| `t` | F#4 |
| `g` | G4  |
| `y` | G#4 |
| `h` | A4  |
| `u` | A#4 |
| `j` | B4  |
| `k` | C5  |

Press any other key (not in the list above) to reset all counters.

Sound stops when the key is released.

---

## How It Works

### Pitch Entropy
Each key has its own press counter (using `cyclone/counter`). When a key is pressed, a random number between 1 and the current counter value is generated, and that amount is *added* to the previous pitch of that voice. The pitch can only drift upward — it never returns to the original note. The more a key is pressed, the wider the possible pitch deviation becomes.

### Distortion Entropy
Each keypress also randomly adds 1–5 to a distortion accumulator. This value controls how many harmonics are mixed into the oscillator signal via FM synthesis. The distortion level, like the pitch, only ever increases.

### Timbre Depth
A secondary oscillator layer (440 Hz carrier, scaled by the counter) adds depth to the timbre, following the same counter logic to introduce evolving complexity over time.

### Signal Chain
```
keyboard input → key selector (sel)
                    ↓
         per-key counter + random offset
                    ↓
              accumulated pitch (MIDI)
                    ↓
           mtof → osc~ → amplitude envelope
                    ↓
          FM distortion layer (*~ scaled)
                    ↓
              clip~ → dac~
```

---

## Design Notes

This instrument was designed as part of an assignment to build an intentionally **"bad" or "useless" virtual instrument**, exploring how mapping strategies can subvert conventional playability. Key constraints that were accepted by design:

- **No memory of the original pitch** — each voice drifts from wherever it last landed.
- **No volume control** — loudness is fixed.
- **Asymmetric chaos** — keys pressed more frequently destabilize faster than others.
- **Simplicity of implementation** — behaviors are kept deliberately minimal to let the chaotic output emerge from a simple ruleset rather than complex synthesis.

The patch draws inspiration from Johannes Kreidler's keyboard-based Pd work and acknowledges references to the Pd community forum for counter-based pitch accumulation techniques.

---

## Files

| File | Description |
|------|-------------|
| `Entropy_Piano.pd` | Main Pure Data patch |
| `README.md` | This file |

---


