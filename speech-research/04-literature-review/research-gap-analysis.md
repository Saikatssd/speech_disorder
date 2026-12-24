# Research Gap Analysis

## 1. Observed Gaps
- Limited publicly available, well-annotated disfluency datasets across languages/dialects.
- Most stuttering datasets are English and podcast/read speech; clinical spontaneous speech scarce.
- Dysarthria datasets small, speaker-limited, often English.
- Few datasets jointly annotate fluency, articulation, and phonological patterns.
- ASR models underperform on disordered speech; domain adaptation needed.
- Evaluation metrics for disfluency detection inconsistent (event vs frame vs word).
- Clinical validity and SLP involvement in AI studies often limited.
- Ethical/privacy considerations underreported.
- Cross-lingual/low-resource stuttering detection remains underexplored; zero-shot transfer only partially validated.
- Pediatric speech and the distinction between typical developmental disfluency and pathological stuttering are understudied.
- Standardized, reproducible benchmarks for pathological speech intelligibility are lacking.
- Privacy and fairness (age/gender) of AI models on clinical speech data are underreported.
- Catastrophic forgetting when adapting ASR models to disfluent speech is rarely addressed.
- Multilingual disfluency correction (not just detection) remains largely unsolved.
- Audio-language model reasoning on disfluent child speech degrades with disfluency and speaker interference.

## 2. Opportunities
- Build screening/analysis tools rather than diagnostic claims.
- Use self-supervised embeddings + lightweight classifiers.
- Combine acoustic features with ASR-derived linguistic features.
- Develop multilingual/dialect-aware models.
- Create robust evaluation protocols with SLP experts.
- Use self-attention weights (SAWF) for language-transferable detection.
- Apply continual learning to integrate disfluency markers without forgetting.
- Augment training data with artificial disfluency generation (LARD).
- Use standardized intelligibility benchmarks (PathBench) for comparability.
- Adopt differential privacy for clinical speech data protection.
- Develop parameter-efficient models (e.g., Whisper encoder freezing) for deployment.
- Explore graph-based pediatric models and ALMs for child speech reasoning.

## 3. Recommendations
- Start with detection/classification on available English datasets.
- Keep scope as analysis/screening with human expert review.
- Document dataset licensing and consent.
- Plan cross-validation by speaker to avoid leakage.
- Include privacy/fairness evaluation when using clinical data.
- Report both detection F1 and ASR metrics (WER/DI-WER) where relevant.
- Evaluate on child/pediatric data if targeting early intervention.
- Use standardized intelligibility protocols for pathological speech tasks.
