# Audio Feature Extraction Pipeline

Extracts a comprehensive set of 62 low and mid-level audio features from `.wav` files using the [Essentia](https://essentia.upf.edu)  open-source library.

## Overview

This notebook implements four parallel feature extraction chains 
applied to preprocessed audio samples (mono, 44.1 kHz, 16-bit, 5s, 
normalised):

| Chain | Method | Window | Frame | Hop |
|-------|--------|--------|-------|-----|
| Spectral peaks | Top 5 frequencies & amplitudes | Blackman-Harris 62 | 2048 | 1024 |
| Direct waveform | Global temporal & spectral stats | None | — | — |
| Envelope-based | Temporal profile features | None | — | — |
| MFCC + Pitch | 13 MFCC coefficients + pitch | Hann | 2048 | 512/128 |

## Features Extracted

62 features across three domains:
- **Temporal:** RMS, ZCR, Energy, TCToTotal, MaxToTotal, LogAttackTime, Dynamic Complexity, etc.
- **Spectral:** Spectral Centroid, Flux, HFC, Kurtosis, Rolloff, etc.
- **Perceptual:** Loudness, Pitch Salience, Pitch Confidence, Intensity
- **Spectrotemporal:** MFCC 1–13

## Requirements

```bash
pip install essentia pandas numpy matplotlib soundfile soundata
```

## Usage

```python
path = "/path/to/your/audio/folder"
final_df = extract_all_features(path)
final_df.to_csv("features.csv", index=False)
```

Audio files should follow the naming convention `name-label.wav` 
for automatic label extraction.

## Output

A CSV file with 62 feature columns + 1 label column per audio sample.

## Related

This pipeline is part of the 6KSFX dataset and feature-driven 
optimisation framework described in:

> Garcia, N. & Reiss, J. (2024). *6KSFX*. 
> CHIME 2024.
