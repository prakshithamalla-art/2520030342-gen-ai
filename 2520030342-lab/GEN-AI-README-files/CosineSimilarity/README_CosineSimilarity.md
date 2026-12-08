# Cosine Similarity – Document Matching

## Overview
This notebook demonstrates a simple document-matching workflow using TF-IDF vectorization and cosine similarity. It compares a user-entered search query against five predefined text documents and identifies the document with the highest cosine similarity score.

## What the Notebook Does
1. Imports `TfidfVectorizer` and `cosine_similarity` from Scikit-learn.
2. Defines five sample documents about Python, Java, machine learning, deep learning, and artificial intelligence.
3. Prompts the user to enter a search query.
4. Fits a TF-IDF vectorizer on the five documents and transforms them into numerical vectors.
5. Transforms the user's query using the same fitted vectorizer.
6. Calculates cosine similarity between the query vector and each document vector.
7. Prints each document with its similarity score, formatted to four decimal places.
8. Finds and prints the document with the highest similarity score.

## Requirements
- Python 3
- Scikit-learn

Install the dependency with:

```bash
pip install scikit-learn
```

## How to Run
1. Open `CosineSimilarity.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Install Scikit-learn if it is not already installed.
3. Run the notebook cell.
4. Enter a search query when prompted.
5. Review the similarity scores and the most relevant document.

## Expected Output
The notebook prints a cosine similarity score for each of the five documents, the text of each document, and the document with the highest similarity score.

Scores are between 0 and 1 for the non-negative TF-IDF vectors used here. A higher score indicates a closer match in vector direction. If the query contains no terms from the fitted vocabulary, all scores may be zero; in that case, `argmax` selects the first document.

## Concepts Demonstrated
- TF-IDF feature extraction
- Query and document vectorization
- Cosine similarity
- Ranking documents by similarity
- Basic information retrieval

## Note
The notebook uses a fixed collection of five sample documents. It does not load documents from external files or provide a persistent search index.
