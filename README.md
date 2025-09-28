# TextSummarizer_HuggingFace
A text summarization project using Hugging Face’s Pegasus model, fine-tuned on dialogue summarization datasets. The model generates concise and meaningful summaries from long conversations or text passages.
Features

Uses Pegasus (google/pegasus-cnn_dailymail) for abstractive summarization

Fine-tuned on Light Batch Summarize Dialogue dataset

Evaluated with ROUGE metrics

Saves and reloads custom-trained summarization model

Provides sample predictions on test data

Tech Stack

Python

Transformers (Hugging Face)

Datasets

Evaluate (ROUGE)

PyTorch

NLTK

Setup

Clone the repo:

git clone https://github.com/apex-eros/TextSummarizer_HuggingFace.git
cd TextSummarizer_HuggingFace


Install dependencies:

pip install -r requirements.txt


Run training & evaluation:

jupyter notebook Text_Summarizer_HuggingFace.ipynb

Usage

Train the Pegasus model on dialogue summarization data

Evaluate performance using ROUGE-1, ROUGE-2, ROUGE-L

Load saved model & generate summaries:
