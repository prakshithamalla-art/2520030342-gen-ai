# TF-IDF Document Vectorization

## Overview
This notebook demonstrates how to convert a small collection of text documents into numerical vectors using **TF-IDF (Term Frequency–Inverse Document Frequency)** with Scikit-learn.

TF-IDF gives higher importance to terms that are frequent in a document but less common across the full collection. The resulting vectors can be used in text analysis and information-retrieval tasks.

## What the Notebook Does
1. Imports `TfidfVectorizer` from `sklearn.feature_extraction.text`.
2. Defines five sample documents about machine learning, deep learning, artificial intelligence, Python, and neural networks.
3. Creates a TF-IDF vectorizer.
4. Fits the vectorizer to the documents and transforms them into a TF-IDF matrix.
5. Prints the vocabulary learned from the documents.
6. Displays the complete TF-IDF matrix and each document's vector.

## Requirements
- Python 3
- NumPy
- scikit-learn

Install the packages with:

```bash
pip install numpy scikit-learn
```

The notebook's first cell also lists `sentence-transformers`, `rank-bm25`, and `faiss-cpu`; these are not used by the TF-IDF code currently present in the notebook.

## How to Run
1. Open `tf_idf.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Run the installation cell if the required packages are not installed.
3. Run the remaining cells from top to bottom.
4. Review the printed vocabulary, TF-IDF matrix, and per-document vectors.

## Expected Output
The notebook prints:
- The vocabulary (unique terms selected by the vectorizer).
- A numerical TF-IDF matrix, with one row per document and one column per vocabulary term.
- The TF-IDF vector for each sample document.

Exact values and vocabulary ordering are determined by Scikit-learn's vectorizer.

## Concepts Demonstrated
- Text preprocessing and feature extraction
- Term frequency and inverse document frequency
- Sparse document-term matrices
- Representing text as numerical features

## Note
This is a small demonstration using hard-coded sample documents. It does not currently accept user input, compare documents, or perform document ranking.
