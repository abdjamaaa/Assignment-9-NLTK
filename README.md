## NLTK Text Analysis Assignment (9)
# Purpose
- The project is written in Python using the Natural Language Toolkit (NLTK) to perform natural language processing on unstructured text. The goal is to analyze multiple texts to extract meaningful patterns and compare writing styles.

# Overview

- The project includes:
- Tokenization, stemming, and lemmatization of text
- Identification of the top 20 most common tokens
- Named Entity Recognition (NER) to count entities
- Trigram (n=3) analysis for pattern detection
- Comparison of three texts to determine subject
- Analysis of a fourth text to predict authorship
- Libraries Used
- Python
- NLTK
- Class Design

# The program uses a class called NLTKAssignment to organize the code.

- Attributes
- filename
- text
- clean_tokens
- Methods
- process_text() → tokenizes, removes stopwords, stems and lemmatizes text
- get_named_entities() → performs POS tagging and counts named entities
- get_ngrams(n=3) → generates and returns most common trigrams


# Results

- Results show that all three primary texts are versions of Romeo and Juliet, sharing common characters and themes such as love, fate, and tragedy.

- Trigram analysis and writing patterns indicate that the fourth text most closely matches the style of RJ_Martin.txt, suggesting it follows a political and dark fantasy writing style.

# Limitations
- Named entity recognition may not always be accurate
- Small dataset limits precision of analysis
- No advanced similarity or machine learning techniques used

# Conclusion
This project demonstrates how NLP techniques can be used to extract meaning from text and compare different writing styles to make analytical conclusions.
