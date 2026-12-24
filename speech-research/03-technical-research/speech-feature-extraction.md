# Speech Feature Extraction

## 1. Log Mel Spectrum
- Input: digitized waveform.
- Window into frames (25 ms, 10 ms stride).
- Apply Hamming window.
- FFT → magnitude spectrum.
- Mel filter bank (e.g., 80 or 128 filters) → mel spectrum.
- Log → log mel channels.
- Normalize (zero mean, -1..1).
- Used by Whisper, wav2vec2/HuBERT front-ends (or raw audio).

## 2. MFCC
- 39-dim: 12 cepstral + energy + 12 delta + delta energy + 12 double-delta + double-delta energy.
- Cepstrum separates source (F0) and filter (vocal tract); lower cepstral coeffs represent filter.
- Uncorrelated coefficients; useful for phone detection.
- Historically used; modern systems often use log mel or raw audio + CNN.

## 3. Other Features
- F0/pitch track, intensity, formants (F1-F3), duration, speaking rate, pause statistics.
- Embeddings from self-supervised models (HuBERT, wav2vec2).

## 4. Relevance to Disorder/Disfluency
- Formant trajectories capture articulatory precision.
- Timing/pause features capture disfluency.
- Speaking rate and prosody features capture dysarthria/cluttering.
- Self-supervised embeddings capture robust phonetic representations.

## 5. References
- Jurafsky & Martin, Ch. 15 (pp. 347-356).