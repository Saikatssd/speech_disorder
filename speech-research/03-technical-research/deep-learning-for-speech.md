# Deep Learning for Speech

## 1. CNNs
- Kernels slide over time (1D) extracting local features (formant transitions, bursts).
- Strides subsample sequence; channels integrate mel bands.
- Used as front-ends in Whisper, HuBERT.

## 2. RNNs/LSTMs
- RNNs process sequences with hidden state memory; training via BPTT.
- LSTMs use gates (forget/input/output) and cell state to handle long dependencies and vanishing gradients.
- Bidirectional RNNs use left+right context; useful for labeling.
- Encoder-decoder maps variable-length input to output.

## 3. Attention
- Dynamic weighted average of encoder states; solves bottleneck.
- Dot-product or bilinear scoring; softmax weights.

## 4. Architectures for Speech
- Sequence labeling (phoneme tagging), sequence classification (disorder detection), language modeling, encoder-decoder (ASR/TTS).

## 5. Relevance
- CNNs for local acoustic patterns; LSTMs/Transformers for temporal context; attention for aligning audio and text.
- Important for disfluency detection (temporal patterns) and dysarthria classification.

## 6. References
- Jurafsky & Martin, Ch. 14 (pp. 302-327).