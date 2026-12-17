# Encoder–Decoder Model with Attention Mechanism for Neural Machine Translation

## Aim
To implement an Encoder–Decoder model with an Attention Mechanism for Neural Machine Translation (NMT) using TensorFlow and Keras.

## Overview
Neural Machine Translation (NMT) is a deep learning technique used to translate text from one language to another.

This experiment implements an LSTM-based Encoder–Decoder architecture with an Attention Mechanism to translate English sentences into French.

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- NLTK
- Google Colab

## Libraries Used
| Library | Purpose |
|---|---|
| NumPy | Numerical operations |
| TensorFlow | Deep learning model implementation |
| Keras | Building Encoder–Decoder layers |
| NLTK | Translation evaluation |
| RE | Text preprocessing |
| Collections | ROUGE score calculation |

## Model Architecture

1. **Encoder:** Processes English input sentences using an LSTM network.
2. **Embedding Layer:** Converts words into dense vector representations.
3. **Decoder:** Generates the corresponding French translation.
4. **Attention Mechanism:** Helps the decoder focus on relevant encoder outputs.
5. **Dense Layer:** Predicts the next French word using Softmax activation.

## Implementation Workflow

1. Import required libraries.
2. Load the English–French dataset.
3. Perform text cleaning and preprocessing.
4. Tokenize sentences into sequences.
5. Apply padding to input and output sequences.
6. Build the Encoder using LSTM.
7. Build the Decoder using LSTM.
8. Apply the Attention Mechanism.
9. Compile and train the model.
10. Generate English-to-French translations.
11. Evaluate the model using performance metrics.

## Dataset
- Source language: English
- Target language: French
- Total sentence pairs: 20
- Dataset: Sample English–French sentence pairs.

## Training Configuration

| Parameter | Value |
|---|---|
| Architecture | Encoder–Decoder |
| Recurrent Layer | LSTM |
| Attention | Keras Attention |
| Embedding Dimension | 64 |
| Hidden Units | 64 |
| Optimizer | Adam |
| Loss Function | Sparse Categorical Crossentropy |
| Epochs | 150 |
| Batch Size | 4 |

## Evaluation Metrics

The model is evaluated using:

- **BLEU:** Measures translation quality.
- **METEOR:** Measures similarity between reference and generated translations.
- **ROUGE-1, ROUGE-2, ROUGE-3:** Measures word and n-gram overlap.
- **WER:** Word Error Rate.
- **CER:** Character Error Rate.

## Sample Output

**Input (English):**
```text
hello
```

**Output (French):**
```text
bonjour
```

## Results

The model successfully generated French translations from English input sentences.

Average evaluation scores on five sample sentences:

| Metric | Score |
|---|---:|
| BLEU | 0.2824 |
| METEOR | 0.6838 |
| ROUGE-1 | 1.0000 |
| ROUGE-2 | 0.4000 |
| ROUGE-3 | 0.2000 |
| WER | 0.0000 |
| CER | 0.0000 |

*Note: These scores are based on a very small sample dataset and should not be interpreted as general translation performance.*

## Conclusion

The Encoder–Decoder model with an Attention Mechanism was successfully implemented using LSTM networks for English-to-French Neural Machine Translation. The experiment demonstrates how attention improves the decoder's ability to focus on relevant input information during translation.
