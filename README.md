# Auto SongWriter — LSTM MIDI Music Generator

> Generate new piano-like MIDI from a small folder of MIDI files using a compact LSTM pipeline.


---

## Overview

**Auto Songwriter** is a minimal, end‑to‑end music generator. 

1. parse the files, 2) train / run a lightweight LSTM sequence model, and 3) write a new file `pred_output.mid` with the generated music.

The project focuses on simple setup and a clean data‑>model‑>MIDI loop so you can quickly iterate on datasets and hyperparameters.

---

## Quickstart

### 1) Install

```bash
# (optional) create a virtual environment
python3 -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate

# install common deps
pip install -U pip
pip install tensorflow numpy mido pretty_midi music21 tqdm
```

### 2) Prepare data

* Put a few stylistically consistent `.mid` or `.midi` files into a single folder, e.g. `data/bach/`.
* **Note:** Only files in the given folder are read (no recursive subfolders).

### 3) Generate music

```bash
python3 model.py path/to/directory_containing_midi_files
```

**Output:** `pred_output.mid` is saved in the working directory (or as configured). Open it in any DAW (e.g., GarageBand, Ableton) to listen.

---
