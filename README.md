# EmojiGuard

EmojiGuard is a research prototype for detecting jailbreak prompts that use Unicode and emoji-based obfuscation to bypass LLM safety systems.

The project combines transformer-based text modeling with handcrafted obfuscation features to classify prompts as benign or malicious.

## What the Notebook Covers

- Loading and combining multiple jailbreak datasets
- Cleaning and balancing prompt data
- Extracting obfuscation-focused features
- Training a hybrid DistilBERT-based classifier
- Comparing against baseline detection methods
- Testing rule-based and ensemble approaches
- Reporting limitations and generalization issues honestly

## Datasets Referenced

- Mindgard
- jackhhao jailbreak dataset
- TrustAI Lab

## Model Ideas Used

- DistilBERT text encoding
- Engineered obfuscation features
- Rule-based threshold detector
- Hybrid rule + ML ensemble

## Files

- `emoji_guard.ipynb` - main research notebook
- `emoji_guard_report.pdf` - written report

## Important Note

This repo should be presented as a proof-of-concept research project, not as a production-ready safety product.

The notebook itself includes an honest limitations section and makes it clear that the model performs best on attack patterns similar to the data it was trained on.

## How to Run

Because the notebook was built around external datasets, you will need to:

1. Download or mount the required datasets
2. Update the dataset paths if running locally
3. Install the notebook dependencies
4. Run the notebook cells in order

## Summary

EmojiGuard is a strong portfolio project for AI safety research because it focuses on a concrete problem, combines NLP with feature engineering, and documents both the strengths and the limitations of the approach.
