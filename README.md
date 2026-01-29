Evaluating Large Language Models on Culturally Grounded Philosophical Reasoning
Overview

This repository contains code for evaluating large language models (LLMs) on multiple-choice questions derived from an English translation of the Bhagavad Gita. The study examines how model architecture, retrieval strategy, and decoding parameters influence accuracy and generalizability in culturally and philosophically grounded reasoning tasks.

The implementation follows a retrieval-augmented generation (RAG) pipeline and supports controlled factorial experimentation across models and decoding configurations.

Dependencies

The notebook installs and uses the following core libraries:

transformers

huggingface_hub

langchain-community

langchain-huggingface

accelerate

bitsandbytes

torch

scikit-learn

pymupdf (PyMuPDF)

These dependencies enable model loading, PDF parsing, retrieval, similarity computation, and inference.
Models Evaluated

Two instruction-tuned, open-weight LLMs are evaluated under identical experimental conditions:

LLaMA-2-7B-Chat (meta-llama/Llama-2-7b-chat-hf)

GPT-3.5-Turbo-style model (jondurbin/airoboros-gpt-3.5-turbo-100k-7b)

Both models operate at comparable parameter scales (7B) to minimize confounding effects due to model size.
