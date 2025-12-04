# Complaint_clustering
Public Complaint Topic Clustering for E-Governance Dashboards
This project takes raw public complaints, cleans the text, converts them into embeddings, reduces dimensionality, performs clustering, extracts topic keywords, and saves all outputs for dashboard use

The pipeline uses state-of-the-art NLP + clustering techniques:

Sentence-BERT embeddings

UMAP for dimensionality reduction

HDBSCAN (primary clustering) + KMeans (backup clustering)

Synthetic data generator for testing

KeyBERT-style keyword extraction
