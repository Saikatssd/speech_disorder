# Technical Approaches

## Approach A: Disfluency Detection (Audio Classification/Sequence Labeling)
- Features: log mel spectrogram or HuBERT embeddings.
- Model: CNN + BiLSTM/Transformer; or fine-tune HuBERT with token classification.
- Labels: event spans (repetition, prolongation, block).
- Postprocessing: merge predictions, thresholding.

## Approach B: Dysarthria Detection
- Features: MFCC/log mel + prosodic features (rate, pauses, F0 variability).
- Model: CNN/RNN classifier or embedding + SVM/MLP.
- Validation: speaker-independent splits.

## Approach C: Mispronunciation Detection
- ASR/forced alignment to get phoneme boundaries.
- Compare recognized vs target phonemes; acoustic scoring.
- Use wav2vec2/HuBERT for robust phoneme recognition.

## General Best Practices
- Speaker-independent train/test splits.
- Handle class imbalance.
- Report precision/recall/F1, not accuracy only.
- Include ablations (features, models).
## Approach D: Cross-Lingual Zero-Shot Stuttering Detection
- Features: self-attention weights of temporal acoustic vector sequence (SAWF) from wav2vec 2.0.
- Model: attention-based wav2vec 2.0 classifier.
- Evaluation: zero-shot transfer across languages; compare to monolingual F1.

## Approach E: Continual Learning for Disfluency-Aware ASR
- Introduce explicit disfluency tokens into pretrained ASR.
- Use CL (regularization/replay/architectural) to mitigate catastrophic forgetting.
- Monitor trade-off between marker learning and ASR performance.

## Approach F: Artificial Disfluency Generation (LARD)
- Generate repairs/disfluencies (repetitions, replacements, restarts) from fluent text.
- Use contextual embeddings for realistic generation.
- Augment training data for detection in low-resource settings.

## Approach G: Privacy-Preserving Pathological Speech Analysis
- Train with differential privacy (DP-SGD).
- Evaluate accuracy reduction, fairness (age/gender), and resistance to gradient inversion.

## Approach H: Pediatric Disfluency Detection
- Heterogeneous graph combining word nodes and frame nodes (CaPIN).
- Multiscale acoustic fusion; distinguish typical vs pathological disfluencies.

## Approach I: Pathological Speech Intelligibility Assessment
- Use standardized protocols (matched content/extended/full) across public datasets.
- Compare reference-free, reference-text, and reference-audio methods.
- Consider DArtP (Dual-ASR Articulatory Precision) for reference-free scoring.

## Approach J: Parameter-Efficient Stuttering Classification
- Fine-tune Whisper encoder with layer-freezing strategies.
- Reduce trainable parameters and training time while maintaining F1.

## Approach K: Multilingual Disfluency Correction with LLMs
- Sequence tagger marks disfluent tokens; instruction-tuned LLM rewrites into fluent text.
- Add contrastive objective to penalize reproducing disfluent tokens.

## Approach L: Audio-Language Model Reasoning on Child Speech
- Child-focused semantic summarization and speech entailment from raw audio.
- Preserve clinically relevant disfluencies; avoid adult-speech leakage.

## Approach M: Objective Temporal Pause Metrics (ATAS)
- Detect pauses/vocal events; compute speech rate, pause count/duration, variability.
- Correlate with % syllables stuttered; classify AWS vs AWNS.
