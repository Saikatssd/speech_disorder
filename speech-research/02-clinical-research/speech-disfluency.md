# Speech Disfluency

## 1. Definition
Speech fluency is the flow, rhythm, and rate of speech. Disfluency is any interruption in that flow. Disfluencies occur in typical speech; clinically significant disfluency (e.g., stuttering) involves frequent, persistent, or severe disruptions with associated tension/avoidance and functional impact.

## 2. Types of Disfluencies
- **Sound/syllable repetitions**: repeated initial sounds/syllables.
- **Word repetitions**: repeated whole words.
- **Prolongations**: stretched sounds.
- **Blocks**: stoppage of airflow/voicing before/during a sound.
- **Interjections/fillers**: "um", "uh", "like".
- **Hesitations/pauses**: silent or filled pauses.
- **Revisions/restart**: changing wording mid-utterance.

## 3. Stuttering
- Developmental: most common; begins in childhood; often resolves; genetic/neurological factors.
- Neurogenic: after stroke/TBI/brain injury.
- Psychogenic: rare; after trauma.
- Core behaviors: repetitions, prolongations, blocks; secondary behaviors: facial tension, eye blinks, avoidance.
- Prevalence: ~1% persisting; higher in males; ~8% of children with SSDs also stutter.

## 4. Cluttering
- Rapid/irregular speech rate, disorganized language, excessive normal disfluencies, reduced intelligibility. Distinct from stuttering but may co-occur.

## 5. Typical vs Clinical Disfluency
- Typical: occasional repetitions/hesitations, no tension, no avoidance, age-appropriate.
- Clinical: frequent core behaviors, tension, secondary behaviors, avoidance, functional impairment, persistence.

## 6. Acoustic and Temporal Characteristics
- Repetitions: repeated acoustic segments, short inter-repetition intervals.
- Prolongations: extended vowel/consonant durations, stable F0.
- Blocks: silence/gaps, increased muscle tension, abnormal phonation onset.
- Rate variability, pause duration, speech rhythm irregularities.
- Prosodic changes: atypical stress, intonation.

## 7. Distinctions
- Disfluency ≠ articulation disorder (sound production errors).
- Disfluency ≠ phonological disorder (systematic sound patterns).
- Disfluency ≠ dysarthria (motor speech weakness/incoordination).
- Can co-occur with any of the above.

## 8. Computational Detection Approaches
- Transcription-based: detect repeated words/syllables in ASR output.
- Acoustic: detect repeated segments via similarity/self-similarity, duration anomalies, pause patterns.
- Classification models: CNN/RNN/Transformer on audio or features.
- Evaluation: frame/word-level detection, F1, precision/recall; need careful annotation.

## 9. Research Ethics
- Distinguish screening/analysis from diagnosis.
- Respect privacy/consent; account for language/dialect/age variability.
- Do not label normal variation as disorder.

## 10. References
- StatPearls: Stuttering (Stammering), NBK603738 (https://www.ncbi.nlm.nih.gov/books/NBK603738/).
- ASHA Practice Portal: Fluency Disorders (referenced in ASHA dysarthria page).
- NIDCD: Stuttering (https://www.nidcd.nih.gov/health/stuttering).