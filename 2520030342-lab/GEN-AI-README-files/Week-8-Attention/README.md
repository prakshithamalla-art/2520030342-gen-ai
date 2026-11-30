# Week 8 – Scaled Dot-Product Attention and Multi-Head Attention

## Aim
To implement Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch.

## Description
This practical demonstrates two attention mechanisms used in Generative AI:

1. **Scaled Dot-Product Attention** – calculates attention scores using Query (Q), Key (K), and Value (V) tensors, scales the scores, applies softmax, and produces the attention output.
2. **Multi-Head Attention** – creates Query, Key, and Value projections, splits them into multiple attention heads, applies scaled dot-product attention to each head, combines the heads, and generates the final output.

## Files
- `main.py` – Python implementation of Scaled Dot-Product Attention and Multi-Head Attention.
- `requirements.txt` – Required Python dependency.

## Requirements
- Python 3
- PyTorch

## Installation
Install the required package:

```bash
python -m pip install -r requirements.txt
```

## Execution
Run the program:

```bash
python main.py
```

## Expected Output
The program displays:
- Query, Key, and Value tensor shapes.
- Scaled Dot-Product Attention weights and output.
- Multi-Head Attention input shape and number of heads.
- Multi-Head Attention weights shape and final output shape.

The numerical tensor values may vary between runs because the program uses randomly generated tensors.

## Conclusion
Scaled Dot-Product Attention and Multi-Head Attention were successfully implemented using PyTorch. The program calculated attention weights and outputs and demonstrated the use of multiple attention heads.
