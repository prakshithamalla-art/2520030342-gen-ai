# Week 10 – BERT vs GPT-2 vs FLAN-T5 Transformer Comparison

## Overview
This notebook compares three pretrained transformer models with different architectures:

- **BERT** – encoder-only
- **GPT-2** – decoder-only
- **FLAN-T5** – encoder-decoder

It runs three text tasks to illustrate how the models differ in their intended capabilities: filling in a missing word, continuing a sentence, and summarizing a paragraph.

## What the Notebook Does

### 1. Model Loading
- Loads BERT using the `fill-mask` pipeline and `bert-base-uncased`.
- Loads GPT-2 using the `text-generation` pipeline and `gpt2`.
- Loads the tokenizer and sequence-to-sequence model for `google/flan-t5-small`.

### 2. Task A – Fill in the Missing Word
Uses the prompt “The student studied hard for the [MASK].”
- BERT predicts candidate words for the `[MASK]` token and displays the top five with their scores.
- GPT-2 continues a prefix ending in “the”.
- FLAN-T5 receives an instruction asking it to fill in the blank.

### 3. Task B – Continue the Sentence
Uses the beginning “Artificial Intelligence is transforming education because”.
- BERT's output explains that standard BERT is not designed for open-ended text generation.
- GPT-2 generates a continuation.
- FLAN-T5 is instructed to continue the sentence.

### 4. Task C – Summarization
Uses a short paragraph about how AI supports teachers and students.
- BERT's output explains that standard BERT is not a text-generation summarizer.
- GPT-2 is prompted to produce a summary.
- FLAN-T5 is prompted to summarize the paragraph.

The notebook prints the generated outputs and ends with an experiment-completed message.

## Requirements
- Python 3
- Transformers
- SentencePiece
- PyTorch (used by the Transformers models)

Install the notebook's listed packages with:

```bash
pip install transformers sentencepiece
```

If PyTorch is not already installed in the environment, install a compatible build by following the official PyTorch installation instructions.

The first run downloads pretrained model files from Hugging Face and may take some time. An internet connection is required.

## How to Run
1. Open `Week_10_TransformerComparison.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Run the installation cell.
3. Run the model-loading and experiment cell.
4. Wait for all three models to load.
5. Review the outputs for Tasks A, B, and C.

## Concepts Demonstrated
- Encoder-only, decoder-only, and encoder-decoder architectures
- Masked language modeling
- Autoregressive text generation
- Instruction-following text generation
- Sentence continuation
- Text summarization
- Comparing model behavior across tasks

## Notes and Limitations
- The notebook uses small pretrained model checkpoints and fixed example prompts.
- GPT-2 generation settings differ between tasks: Task A uses deterministic generation, while Task B uses sampling.
- GPT-2 is a general text-generation model; its prompted summary is not guaranteed to be a faithful or concise summary.
- BERT is shown as a masked-language model and is not used as an open-ended text generator or summarization model in this notebook.
- Generated outputs can vary by library version and model execution settings.
