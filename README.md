# Assignment 1: Language Modeling and Tokenization

## Overview
This assignment covers fundamental NLP techniques including tokenization, word embeddings, and neural language models.

## Contents

### Notebooks
- **language_modeling.ipynb** - Main notebook containing all three tasks

### Task Files

#### 1. Word Piece Tokenization
- **word_piece_tokenization.py** - Implementation of Word Piece tokenization algorithm
- **word_piece_tokenization/** - Supporting data and samples
  - `sample_vocabulary.txt` - Sample vocabulary for testing
  - `sample_test.json` - Sample test data

**Purpose**: Implement the WordPiece tokenization algorithm used in models like BERT. This involves building a vocabulary from text and splitting words into subword units.

#### 2. Word2Vec CBOW
- **word2vec_cbow.py** - Continuous Bag of Words word embedding implementation
- **word2vec_cbow.pth** - Trained Word2Vec CBOW model weights

**Purpose**: Implement the Word2Vec CBOW (Continuous Bag of Words) model for learning dense word embeddings.

#### 3. Neural Language Model
- **language_model_neural.py** - Neural language model implementation
- **neural_LM1.pth, neural_LM2.pth, neural_LM3.pth** - Trained model weights for three LM variants
- **language_model_neural/** - Supporting data
  - `sample_test.txt` - Sample test data

**Purpose**: Build neural language models to predict the next token in a sequence.

### Data Files
- **corpus.txt** - Training corpus for the models
- **vocabulary_43.txt** - Vocabulary with 6000 words
- **tokenized_43.json** - Tokenized version of the corpus
- **LM1_predictions.txt, LM2_predictions.txt, LM3_predictions.txt** - Model predictions for different LM variants

## Running the Code
Execute the notebooks or run individual Python scripts as needed for each task.
