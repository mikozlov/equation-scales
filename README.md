# ⚖️ Equation Scales

An interactive trainer that explains how to solve linear equations using the
metaphor of a **balance scale**.

An equation is a balance between two pans. Whatever you do to one side you must
do to the other — the scale stays level and the value of `x` doesn't change.
The goal: strip away the extras until only `x = a number` remains.

## Features

- A visual balance: `x` blocks, `1` units, and negative "debt" `−1` pieces.
- Operations applied to both sides at once: `± n`, `± n·x`, `÷ n`, `× n`.
- Step-by-step solution log and a next-step hint.
- Exact fraction arithmetic (no rounding errors).
- Custom equations of the form `A·x + B = C·x + D`, plus ready-made examples.

## How to open

It's a single self-contained `index.html` — no dependencies.
Just open it in a browser or host it on GitHub Pages.

## Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```
