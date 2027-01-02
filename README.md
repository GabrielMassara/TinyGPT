# TinyGPT

Building a GPT language model from scratch using PyTorch, exploring Transformer architecture, pretraining, and fine-tuning.

Each step is a notebook in `experiments/`, with numbered versions showing how it evolved.

## Progress

- [x] **Text data** (`text-data`): tokenization, BPE, and sliding window data sampling
- [x] **Attention** (`attention-mechanism`): self-attention, causal attention, and multi-head attention
- [x] **GPT model** (`GPT-Model`): layer normalization, GELU feed forward, Transformer block, and text generation, using the GPT-2 124M configuration
- [ ] **Pretraining** (`Pretraining_On_Unlabeled_Data`): in progress; the model runs but is not trained yet, so its output is still random
- [ ] **Fine-tuning**

## Requirements

Python, Jupyter, `torch`, and `tiktoken`.
