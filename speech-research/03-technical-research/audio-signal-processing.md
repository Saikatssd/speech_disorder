# Audio Signal Processing

## 1. Purpose
Practical audio processing concepts for building speech analysis prototypes.

## 2. Key Concepts
- **Waveform**: amplitude vs time.
- **Sampling/quantization**: digital representation (8/16 kHz, 8/16-bit).
- **Channels**: mono/stereo; for ASR typically mono.
- **File formats**: WAV, AIFF, MP3; headers and compression (mu-law).
- **Framing/windowing**: 25 ms frames, 10 ms stride, Hamming window.
- **DFT/FFT**: frequency analysis; spectrum.
- **Spectrogram**: time-frequency view.
- **Filter bank**: mel-spaced triangular filters.
- **Log compression**: perceptual amplitude scaling.
- **Normalization**: zero mean, unit range; consistent train/test rates.
- **VAD**: remove non-speech segments.

## 3. Relevance
- Disordered speech may have lower SNR, variable loudness; preprocessing affects features.
- Must preserve temporal cues for disfluency detection; avoid over-smoothing.

## 4. References
- Jurafsky & Martin, Ch. 15.