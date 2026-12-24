# Speech Processing Basics

## 1. Purpose
Foundational concepts needed to understand speech signals, acoustic feature extraction, and AI-based speech analysis.

## 2. Key Definitions
- **Speech signal**: time-varying pressure wave produced by the human vocal tract.
- **Sampling**: measuring amplitude at discrete time points. Common rates: 8 kHz (telephone), 16 kHz (microphone), 24 kHz (TTS).
- **Nyquist frequency**: maximum measurable frequency = sample rate / 2.
- **Quantization**: converting continuous amplitudes to integers (8-bit or 16-bit).
- **Frame**: short, approximately stationary window of speech (commonly 25 ms).
- **Stride/shift**: distance between successive frames (commonly 10 ms).
- **Windowing**: Hamming window reduces spectral leakage at frame boundaries.
- **Spectrogram**: time-frequency-amplitude representation; x=time, y=frequency, darkness=amplitude.
- **Formant**: resonant frequency band amplified by vocal tract; F1/F2 strongly identify vowels.
- **Fundamental frequency (F0)**: vocal-fold vibration rate; perceived as pitch.
- **Intensity/loudness**: RMS amplitude in dB; human perception is logarithmic.
- **Mel scale**: perceptual pitch scale; more resolution at low frequencies.
- **Log Mel spectrum**: log energy in mel-spaced frequency bands; common ASR front-end.
- **MFCC**: 39-dim vector (12 cepstral + energy + deltas + double deltas) emphasizing vocal-tract filter.

## 3. Basic Speech Processing Pipeline
1. Record audio (microphone/telephone).
2. Convert analog to digital (sampling + quantization).
3. Preprocess: trim silence, normalize amplitude, maybe resample.
4. Voice activity detection (VAD) to remove non-speech.
5. Feature extraction: log Mel spectrogram or MFCC.
6. Model: CNN/RNN/Transformer/CTC/encoder-decoder.
7. Decode to text or classify.

## 4. Simple vs Technical Explanation
- Simple: Speech is a sound wave; computers slice it into tiny windows and measure which frequencies are present.
- Technical: Non-stationary signal is segmented into quasi-stationary frames; each frame is windowed and transformed via DFT/FFT into spectral features, optionally mel-scaled and log-compressed.

## 5. Relevance to Speech Disorder/Disfluency Research
- Dysarthria and articulation disorders alter formants, F0, timing, intensity, and spectral envelopes.
- Disfluencies (repetitions, prolongations, blocks) create irregular timing, pauses, and spectral discontinuities.
- Feature stability and normalization matter when comparing disordered vs typical speech.

## 6. Important Terminology
sampling rate, Nyquist, quantization, frame, stride, Hamming window, spectrogram, formant, F0, RMS, mel, MFCC, cepstrum, source-filter, stationary, VAD.

## 7. References
- Jurafsky & Martin, Speech and Language Processing, 3rd ed. draft, Ch. 15 (book pp. 328-356).
- Hugging Face Audio Course (https://huggingface.co/learn/audio-course/en/chapter0/introduction).
- Stanford CS224S (https://web.stanford.edu/class/cs224s/).