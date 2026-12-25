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
- Most stuttering detection treats labels independently or as exclusive classes, though dysfluencies co-occur; multi-label, cross-corpus/multi-language detection is underexplored (Bayerl et al., 2023; Wagner et al., 2024).
- Most detection is utterance/clip-level; time-accurate segmentation (frame/region boundaries) is still emerging (StutterCut, YOLO-Stutter).
- Task conflicts in multi-task stuttering detection (e.g., shared vs task-specific representations) limit performance (Liu et al., 2025).
- Limited work directly separates typical vs atypical (pathological) disfluencies (Kommagouni et al., 2025).
- Multimodal fusion of acoustic and linguistic cues (plus retrieval augmentation) is promising but not standard (StuD).
- Code-mixed disfluent speech is scarce; synthetic corpora exist but Whisper-style ASR fails on code-mixed speech (BEHE-CMDisfl, Mitra et al., 2026).
- Clinical-quality annotations (expert clinicians, multimodal cues, severity/tension) are expensive and rare (Valente et al., 2025; FluencyBank clinical annotations).
- ASR systems show large fluent-vs-stuttered performance gaps and hallucinate on sound repetitions (Sridhar & Wu, 2025); fairness/bias against discontinuous speech is underreported.
- End-user (people who stutter, SLP) needs are not systematically aligned with research priorities (Toyin et al., 2025).
- Zero-shot, training-free approaches (e.g., WFST decoding over WavLM) are promising for clinical transcription but mostly unvalidated outside aphasia/English (Guo et al., 2025).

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
- Treat stuttering as multi-label with co-occurring events; evaluate cross-corpus/multi-language transfer (as in Bayerl et al., 2023; Liu et al., 2025).
- Move beyond utterance-level classification toward segmentation/region-wise detection (StutterCut, YOLO-Stutter, Dysfluent-WFST).
- Fuse acoustic embeddings with ASR-derived linguistic features; consider retrieval augmentation and fusion strategies (StuD).
- Use parameter-efficient adaptation / domain adaptation for code-mixed and disordered speech instead of relying on zero-shot ASR.
- Reuse existing clinical annotation schemes and extend them rather than creating new label taxonomies.
- Include end-user (PWS/SLP) evaluation and accessibility-focused error analysis (e.g., hallucination on repetitions).

## 3. Recommendations
- Start with detection/classification on available English datasets.
- Keep scope as analysis/screening with human expert review.
- Document dataset licensing and consent.
- Plan cross-validation by speaker to avoid leakage.
- Include privacy/fairness evaluation when using clinical data.
- Report both detection F1 and ASR metrics (WER/DI-WER) where relevant.
- Evaluate on child/pediatric data if targeting early intervention.
- Use standardized intelligibility protocols for pathological speech tasks.
