# Speech Research Knowledge Base

## SEP-28k Stuttering Detection Project

The M.Tech project evaluates whether pretrained speech representations improve clip-level stuttering detection over MFCC-based models on held-out podcast episodes. The core events are prolongation, block, sound repetition, and word repetition. Interjection is tracked separately.

### Project motto

Fair, leakage-free disfluency detection: given a podcast speech clip, determine whether core stuttering is present and which event types occur — using episode-grouped splits, vote-thresholded labels, and controlled comparisons between MFCC baselines (SVM/LSTM) and pretrained speech representations (e.g., frozen wav2vec 2.0).

### Scope and boundaries

**In scope:**
- Take a ~3-second SEP-28k podcast clip, run a model (MFCC baseline or Transformer/wav2vec 2.0), and predict whether stuttering is present (binary).
- Classify which core event types occurred (prolongation, block, sound repetition, word repetition) as a multilabel task; interjection is tracked separately. Optional single-label multiclass is a secondary subset.
- Use episode-grouped splits (`Show + EpId`) to prevent leakage, and vote-thresholded labels to build transparent targets.

**Out of scope (from SEP-28k alone):**
- This project cannot reliably diagnose or map broader speech disorders (e.g., dysarthria, apraxia, articulation/phonological disorders). SEP-28k annotators were trained labelers, not clinicians; labels cover disfluency events, not clinical diagnosis or differential mapping.
- Cross-disorder generalization / domain transfer (e.g., testing whether fluency representations transfer to TORGO/UA-Speech dysarthria or clinical severity scales) is future work, not part of the SEP-28k weight experiments.
- Note the limits of annotator agreement in SEP-28k, especially on blocks and prolongations, when interpreting results.

### Classification tasks

| Task | Prediction | Labeling and evaluation |
| --- | --- | --- |
| Binary detection | Presence or absence of a core stuttering event | A positive clip has at least two votes for any core event and fewer than two votes for `NoStutteredWords`. A negative clip has at least two votes for `NoStutteredWords` and fewer than two votes for every core event. Exclude majority conflicts, clips without a qualifying label, and clips with at least two votes for any of `Unsure`, `PoorAudioQuality`, `DifficultToUnderstand`, `Music`, or `NoSpeech`. Report accuracy, precision, recall, F1, ROC-AUC, and a confusion matrix. |
| Multilabel event detection | Four independent predictions, one per core event | Use at least two votes to mark each event present. A clip can contain multiple events, such as a block and a sound repetition. For neural models, use four output logits with binary cross-entropy and apply sigmoid to obtain probabilities. Report per-event precision, recall, and F1, plus macro F1, micro F1, Hamming loss, and per-event confusion matrices. |
| Multiclass event classification (optional) | Exactly one of the four core events | Use a subset with exactly one core event meeting the vote threshold, subject to the documented quality and conflict rules. Record how many clips are excluded by this restriction. For neural models, use four logits with categorical cross-entropy and apply softmax to obtain probabilities. Report per-class precision, recall, and F1, macro F1, and a confusion matrix. |

Keep the original annotator vote counts and document which clips each task includes. Report multilabel and multiclass results separately because their prediction targets and eligible clips differ.

### Fair model comparison

1. Build a manifest of verified audio clips and record download and extraction failures. Save reproducible train, validation, and test assignments grouped by `Show + EpId`. Keep clips from any confirmed duplicate recordings in the same split.
2. Start with binary detection and compare MFCC + SVM, MFCC + LSTM, and a frozen wav2vec 2.0 encoder with a trainable classifier. Use the same eligible clips and saved split assignments for all three models.
3. Fit learned preprocessing on training data. Use validation data for hyperparameter selection, early stopping where applicable, and decision thresholds. Evaluate the selected models on the held-out test set with the same binary metrics.
4. After the binary comparison, run the multilabel experiment using the saved episode assignments. If the optional multiclass experiment is run, reuse those assignments and report its subset size and class support.

## Clinical References
- ASHA: Fluency Disorders — https://www.asha.org/practice-portal/clinical-topics/fluency-disorders/
- ASHA: Dysarthria in Adults — https://www.asha.org/practice-portal/clinical-topics/dysarthria-in-adults/
- ASHA: Articulation and Phonology — https://www.asha.org/practice-portal/clinical-topics/articulation-and-phonology
- NIDCD: Stuttering — https://www.nidcd.nih.gov/health/stuttering
- NCBI Bookshelf: Stuttering (StatPearls), NBK603738 — https://www.ncbi.nlm.nih.gov/books/NBK603738/

## Technical References
- Stanford CS224S: Spoken Language Processing — https://web.stanford.edu/class/cs224s/index.html
- Hugging Face Audio Course — https://huggingface.co/learn/audio-course/en/chapter0/introduction

## Textbook
- Jurafsky, D. & Martin, J.H. Speech and Language Processing, 3rd ed. draft — local PDF (646 pp): 04-literature-review/papers/Jurafsky_and_Martin_book.pdf

## GitHub Repositories
- DysfluentNet — https://github.com/mm0718-srmist/dysfluentnet
- SEP-28k dataset (Apple AIML) — https://github.com/apple-aiml-research/ml-stuttering-events-dataset
- SEP-28k-Extended (TH Nürnberg) — https://github.com/th-nuernberg/ml-stuttering-events-dataset-extended

## Datasets
- FluencyBank corpora (TalkBank) — https://talkbank.org/fluency/access/index.html
- KSoF (Kassel State of Fluency) — https://zenodo.org/records/6801844
- AS-70 Mandarin stuttered speech — https://stammertalk.github.io/interspeech2024-page/
- TORGO dysarthria database — https://www.cs.toronto.edu/~complingweb/data/TORGO/torgo.html
- UA-Speech dysarthric corpus — https://speechtechnology.web.illinois.edu/uaspeech/
- Research papers (local PDFs) — 04-literature-review/papers/ (27 PDFs)

## Prioritized Topics
Priority 1: speech disfluency, stuttering, dysarthria, articulation/phonological disorders, phonetics, speech production, acoustic features, basic speech processing.
Priority 2: MFCC, mel spectrogram, ASR, audio preprocessing, speech classification, CNN/LSTM/Transformer.
Priority 3: HuBERT/self-supervised learning, audio foundation models, fine-tuning, evaluation, advanced detection.

## Ebook Index (Jurafsky & Martin)
- Ch. 14 RNNs/LSTMs: book pp. 302-327 (PDF 310-335).
- Ch. 15 Phonetics/Feature Extraction: book pp. 328-356 (PDF 336-364).
- Ch. 16 ASR: book pp. 357-382 (PDF 365-390).
- Ch. 17 TTS: book pp. 383-396 (PDF 391-404).

## Speech Disfluency (Initial Explanation)
Speech disfluency is any interruption in speech flow (repetitions, prolongations, blocks, hesitations, fillers, revisions). Typical disfluency is common; clinical stuttering involves persistent, frequent disruptions with tension/avoidance and functional impact. Disfluency is distinct from articulation, phonological, and motor speech disorders, though it can co-occur.

## 3-5 Day Accelerated Study Roadmap
Day 1: Phonetics, speech production, disfluency, stuttering, dysarthria.
Day 2: Articulation/phonological disorders, acoustic features, spectrograms, MFCC, log mel.
Day 3: ASR fundamentals, CTC, WER, feature extraction pipelines.
Day 4: Deep learning architectures (CNN, RNN, LSTM, attention, Transformers), HuBERT.
Day 5: Datasets, research gaps, evaluation, ethics, project direction selection.

## Papers to Study First
- HuBERT (Hsu et al., 2021).
- Whisper (Radford et al., 2023).
- SEP-28k dataset paper (Lea et al., 2021).
- TORGO/UA-Speech dysarthria datasets.
- Mispronunciation detection literature (Li et al., 2017; wav2vec2-based).
