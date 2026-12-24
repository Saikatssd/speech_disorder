# Automatic Speech Recognition

## 1. Task
Map acoustic waveforms to text (graphemes/words). Difficulty varies by vocabulary, speaker (read vs conversational), channel/noise, accent/dialect.

## 2. Corpora
LibriSpeech, Switchboard, CALLHOME, CHiME, AMI, CORAAL, Common Voice, FLEURS, AISHELL.

## 3. Architectures
- **Encoder-decoder with attention (AED/LAS)**: encoder compresses audio; decoder generates text autoregressively with cross-attention. Used by Whisper, OWSM.
- **Self-supervised + CTC**: HuBERT/wav2vec2 pretrained with masked objectives, fine-tuned with CTC for ASR.
- **RNN-T**: streaming-capable; combines CTC acoustic model with predictor LM.
- **Hybrid HMM/GMM**: legacy.

## 4. CTC
- Outputs one label per frame; collapses repeats and blanks.
- Strong independence assumption; needs external LM.
- Enables streaming.

## 5. Evaluation
- **WER** = (insertions+substitutions+deletions)/reference words.
- Text normalization before scoring.
- Significance: MAPSSWE/McNemar.
- Typical WER: read speech ~1-3%; conversational 5-11%; difficult tasks up to 25%.

## 6. Relevance
- ASR transcripts can support disfluency detection (repetitions).
- ASR errors may be higher for disordered speech; domain adaptation needed.
- Forced alignment enables phoneme-level analysis.

## 7. References
- Jurafsky & Martin, Ch. 16 (pp. 357-382).