# Sentence Transformers – Text Embeddings

## Overview
This notebook demonstrates how to generate numerical vector representations (embeddings) for sentences using the pre-trained `all-MiniLM-L6-v2` model from the Sentence Transformers library.

Sentence embeddings represent the meaning of text as numerical values. They can be used in tasks such as semantic search, clustering, and similarity comparison.

## What the Notebook Does
1. Imports `SentenceTransformer`.
2. Loads the pre-trained `all-MiniLM-L6-v2` model.
3. Defines five sample sentences related to machine learning, deep learning, programming, artificial intelligence, and computer science.
4. Encodes the sentences to generate embeddings.
5. Prints the number of sentences and the embedding matrix dimensions.
6. Prints each sentence and its complete embedding.
7. Prints the first five values of each embedding.

## Requirements
- Python 3
- `sentence-transformers`

Install the dependency with:

```bash
pip install sentence-transformers
```

The first run downloads the pre-trained model from Hugging Face, so an internet connection is required.

## How to Run
1. Open `SentenceTransformer.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Install `sentence-transformers` if it is not already installed.
3. Run the cell.
4. Wait for the model to load and generate the embeddings.
5. Review the embedding dimensions and printed vectors.

## Expected Output
The notebook displays the number of input sentences, the shape of the generated embeddings, the full embedding vector for each sentence, and the first five values from each embedding. Exact numerical values are produced by the selected pre-trained model.

## Concepts Demonstrated
- Pre-trained sentence embedding models
- Text-to-vector conversion
- Semantic representations
- Embedding dimensions
- Inspecting model-generated vectors

## Note
This notebook generates and displays embeddings only. It does not calculate similarity scores or perform semantic search.
