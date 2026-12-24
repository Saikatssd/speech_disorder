# Audio Transformers

## 1. HuBERT
- Self-supervised: masked prediction of induced acoustic units.
- Bootstrap units via k-means on MFCC (100 clusters), then refine with model features (500 clusters).
- Fine-tune with CTC for ASR.
- Advantages: leverages unlabeled speech; robust phonetic representations.

## 2. Whisper
- Encoder-decoder Transformer trained on 680k hours.
- Log mel input, convolutional subsampling, multitask (transcription/translation/VAD).
- Strong multilingual ASR; open weights, not training data/code.

## 3. TTS and Codecs
- Neural audio codecs (ENCODEC): encoder downsamples, vector quantization (RVQ), decoder reconstructs.
- VALL-E: conditional LM over audio tokens for zero-shot TTS.
- RVQ produces multiple codes per frame.

## 4. Relevance
- HuBERT embeddings useful for speech disorder/disfluency classification.
- Whisper for transcription of clinical/typical speech; domain adaptation needed.
- Codecs/TTS less central but relevant for data augmentation and speech generation.

## 5. References
- Jurafsky & Martin, Ch. 16-17.