# Digit Sketchpad Website

An interactive browser app that recognizes handwritten digits (0–9).

## What's included
- `index.html` — responsive drawing canvas and probability dashboard.
- `assets/model.json` — trained MLP weights used for predictions.
- `TRAINING_NOTES.md` — details about the supplied CSV and model.

## Run the website (recommended)
1. Extract the ZIP file.
2. Open the extracted `digit-sketchpad-website` folder in VS Code.
3. Make sure Python is installed.
4. Open the VS Code terminal: **Terminal → New Terminal**.
5. Run:
   ```bash
   python -m http.server 8000
   ```
   On some Windows systems, use `py -m http.server 8000`.
6. Open your browser and visit `http://localhost:8000`.
7. Draw a digit with your mouse, trackpad, or touchscreen. The ten class probabilities update as you draw.

Do not open `index.html` by double-clicking it: the browser may block loading the model file. Use the local server above.

## Model details
The app runs inference in the browser with a one-hidden-layer MLP:
`784 input pixels → 128 ReLU units → 10 output classes → softmax probabilities`.

No server, API key, or internet connection is required after the page and model files are available locally. Google Fonts are optional; the page uses fallback fonts if offline.
