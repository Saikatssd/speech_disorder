# Evaluation Methodology

## Metrics
- Classification: accuracy, precision, recall, F1, AUC; report per-class.
- Detection: event-level F1 with tolerance windows; frame-level F1.
- ASR: WER/CER.
- Intelligibility: correlation with human ratings, RMSE.

## Validation
- Speaker-independent splits (no speaker overlap).
- Cross-validation across datasets if possible.
- Statistical significance testing.

## Human Evaluation
- SLP review for clinical relevance.
- MOS/CMOS for TTS not applicable here.

## Ethics
- Avoid diagnostic claims; report screening/analysis performance.
- Document demographic coverage and limitations.
## Additional Metrics (from new resources)
- ASR utility: entity recall, filler/disfluency recall (beyond WER).
- Disfluency-inclusive WER (DI-WER) for transcription of stuttered speech.
- Cross-lingual zero-shot: F1 relative to monolingual performance.
- Pediatric: weighted accuracy, per-class F1 (typical vs core disfluency).
- Intelligibility: correlation with human ratings (Pearson/Spearman), RMSE; protocol-dependent (matched/extended/full).
- Temporal pause metrics: correlation with % syllables stuttered; classification accuracy (AWS vs AWNS).
- Privacy: accuracy reduction under DP; resistance to gradient inversion; fairness disparities (age/gender).
- ALM reasoning: LLM-judge agreement and reference-based metrics; degradation with disfluency/speaker interference.
