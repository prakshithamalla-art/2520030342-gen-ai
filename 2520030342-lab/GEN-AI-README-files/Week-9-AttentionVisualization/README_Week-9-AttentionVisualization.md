# Week 9 – BERT vs GPT-2 Attention Visualization

## Overview
This notebook extracts and visualizes attention weights from **BERT** and **GPT-2** using Hugging Face Transformers. It plots a heatmap for a selected attention head in the final transformer layer, allowing the attention patterns between tokens to be inspected.

## What the Notebook Does
1. Loads the BERT (`bert-base-uncased`) and GPT-2 (`gpt2`) tokenizer and model.
2. Accepts a sentence from the user.
3. Tokenizes the sentence separately for each model.
4. Runs each model with `output_attentions=True` to obtain attention tensors.
5. Selects the final layer (`LAYER_INDEX = -1`) and attention head (`HEAD_INDEX = 0`).
6. Prints each model's tokens and attention tensor shape.
7. Displays a Seaborn heatmap for BERT and another for GPT-2.
8. Prints brief classroom observations about the attention patterns.

In each heatmap, rows represent query tokens (the tokens doing the attending) and columns represent key tokens (the tokens being attended to).

## Requirements
- Python 3
- PyTorch
- Transformers
- Matplotlib
- Seaborn

Install dependencies with:

```bash
pip install torch transformers matplotlib seaborn
```

The first run may download the pretrained model files from Hugging Face, so an internet connection is required.

## How to Run
1. Save the notebook as `Week-9-AttentionVisualization.ipynb`.
2. Open it in Jupyter Notebook, JupyterLab, or Google Colab.
3. Install the required dependencies.
4. Run the code cells.
5. When prompted, enter a sentence. Press Enter to use the default sentence after defining `DEFAULT_SENTENCE` (see the note below).
6. Inspect the printed tokens, tensor shapes, and attention heatmaps.

## Important Code Note
The current notebook refers to `DEFAULT_SENTENCE` when the input is blank, but does not define that variable in the supplied code. To make the Enter/default option work, add this definition before `main()`:

```python
DEFAULT_SENTENCE = "The transformer model uses attention to understand language."
```

Alternatively, enter a non-empty sentence when prompted.

## Concepts Demonstrated
- Tokenization
- Transformer self-attention
- Query and key token relationships
- Attention heads and layers
- BERT's bidirectional attention
- GPT-2's causal (left-to-right) attention
- Attention-weight heatmap visualization

## Interpretation
BERT can use context from tokens on both sides of a position. GPT-2 uses causal attention, so a token can attend to earlier tokens and itself, but not future tokens. Each attention row is normalized across its permitted keys.

The notebook visualizes only one head (head 0) from the final layer; it does not compare every layer or head.
