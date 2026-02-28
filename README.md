# Linguistically Informed NLP Analysis of Code Switched Data

## Project Overview

This project implements a comprehensive pipeline for analyzing code-switched and low-resource language data using:
- **Universal Dependencies** framework for linguistic annotation
- **Stanza & spaCy** for POS tagging, dependency parsing, and morphological analysis
- **Transformer models** for contextual embeddings and sequence labeling
- **Error analysis** framework for comparing linguistic vs embedding approaches

## Features

1. **Structured Annotation Pipeline**
   - Universal Dependencies-based annotation
   - Multi-language support (English-Spanish code-switching)
   - Token-level language identification

2. **Linguistic Analysis**
   - POS tagging with UPOS tags
   - Dependency parsing with UD relations
   - Morphological feature extraction
   - Code-switching point detection

3. **Model Comparison**
   - Rule-based linguistic features
   - Transformer-based contextual embeddings
   - Performance evaluation and error analysis

4. **Visualization & Reporting**
   - POS distribution charts
   - Dependency relation analysis
   - Confusion matrices
   - Summary statistics export

## Installation

```bash
# Install dependencies
pip install -r requirements.txt

# Download spaCy models
python -m spacy download en_core_web_sm
python -m spacy download es_core_news_sm

# Stanza models will be downloaded automatically in the notebook
```

## Usage

1. Launch Jupyter Notebook:
```bash
jupyter notebook code_switching_nlp_analysis.ipynb
```

2. Run cells sequentially - each cell contains:
   - Explanation of the step
   - Executable code
   - Output visualization/analysis

## Notebook Structure

1. **Environment Setup** - Install and import dependencies
2. **Data Creation** - Sample code-switched sentences
3. **Language Identification** - Token-level language detection
4. **UD Annotation** - Stanza pipeline for linguistic features
5. **Code-Switch Analysis** - Pattern extraction and visualization
6. **Morphosyntactic Analysis** - POS and dependency patterns
7. **Transformer Models** - BERT embeddings extraction
8. **Feature Engineering** - Linguistic feature extraction
9. **Error Analysis** - Performance evaluation
10. **Comparative Study** - Features vs embeddings
11. **Summary & Export** - Results and statistics

## Output Files

- `code_switched_analysis.csv` - Full linguistic annotation
- `error_analysis.csv` - Misclassification details
- `summary_statistics.json` - Aggregate metrics

## Key Insights

- Demonstrates reproducible experiments for low-resource NLP
- Compares linguistic features with contextual embeddings
- Provides framework for morphosyntactic error analysis
- Suitable for research and educational purposes

## Requirements

- Python 3.8+
- 4GB+ RAM (for transformer models)
- Internet connection (for model downloads)

## Citation

If you use this project, please cite the relevant papers for:
- Universal Dependencies: https://universaldependencies.org/
- Stanza: https://stanfordnlp.github.io/stanza/
- spaCy: https://spacy.io/
- Transformers: https://huggingface.co/transformers/
