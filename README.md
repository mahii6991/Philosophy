# Philosophical Guide - AI Wisdom System

An AI-powered philosophical guide that provides wisdom from the Bhagavad Gita, Stoicism, and Eastern philosophy. Features RAG (Retrieval-Augmented Generation) for grounded responses and real-time streaming conversations.

## Quick Start (RAG System - Recommended)

```bash
# Step 1: Build the vector database (one-time)
cd "/Users/mahii_si_raj/Desktop/Philosophical Text"
python scripts/build_vector_db.py

# Step 2: Start the RAG chat
python scripts/rag_chat.py
```

That's it! No training required - the system uses your philosophical data directly.

## Directory Structure

```
Philosophical Text/
├── data/
│   ├── raw/
│   │   ├── gita_qa/              # 18 chapters of Q&A (~12,000 pairs)
│   │   ├── philosophy_corpus/    # Classical philosophy texts (Plato, etc.)
│   │   └── political_thought/    # Political philosophy corpus
│   └── processed/
│       ├── train.jsonl           # Training data (for fine-tuning)
│       └── valid.jsonl           # Validation data
│
├── models/
│   ├── base_quantized/           # 4-bit quantized DeepSeek model
│   ├── adapters/                 # Fine-tuned LoRA adapters (optional)
│   └── personaplex/              # PersonaPlex model (optional)
│
├── vector_db/                    # ChromaDB vector database
│   └── philosophical_guide/      # Embedded philosophical texts
│
├── configs/
│   ├── lora_config.yaml
│   └── training_config.yaml
│
├── notebooks/
│   └── finetune_deepseek_m4.ipynb  # Fine-tuning notebook
│
└── scripts/
    ├── build_vector_db.py        # Build vector database
    ├── rag_chat.py               # RAG-powered chat (RECOMMENDED)
    └── chat_with_model.py        # Direct model chat
```

## Two Approaches

### 1. RAG System (Recommended)
Uses vector database + reasoning model. Works immediately, no training needed.

```bash
# Build vector DB (first time only)
python scripts/build_vector_db.py

# Chat with RAG
python scripts/rag_chat.py

# Options
python scripts/rag_chat.py --model deepseek-base  # Use base model
python scripts/rag_chat.py --model personaplex    # Use PersonaPlex
python scripts/rag_chat.py -k 6                   # Retrieve 6 documents
python scripts/rag_chat.py -t 0.5                 # Lower temperature
```

### 2. Fine-tuned Model (Advanced)
Train the model on your data. Takes hours but can improve style.

```bash
# Continue fine-tuning
jupyter notebook notebooks/finetune_deepseek_m4.ipynb

# Chat with fine-tuned model
python scripts/chat_with_model.py
```

## RAG Chat Commands

During interactive chat:
- `quit` / `exit` - End conversation
- `clear` - Clear conversation history
- `sources` - Show retrieved documents for last query

## Model Options

| Model | Description | Use Case |
|-------|-------------|----------|
| `deepseek` | DeepSeek with fine-tuned adapters | Best if adapters trained well |
| `deepseek-base` | DeepSeek base model | RAG-only, no fine-tuning |
| `personaplex` | NVIDIA PersonaPlex-7B | Good for persona consistency |

## Architecture

```
User Question
     │
     ▼
┌─────────────────┐
│ Vector Database │ ← Your 12,000+ Q&A pairs embedded
│   (ChromaDB)    │
└────────┬────────┘
         │ Top-K relevant passages
         ▼
┌─────────────────┐
│ Reasoning Model │ ← DeepSeek/PersonaPlex
│  (MLX/Metal)    │
└────────┬────────┘
         │ Streaming response
         ▼
    User sees answer in real-time
```

## Hardware Requirements

- Apple Silicon Mac (M1/M2/M3/M4)
- 16GB+ unified memory
- ~15GB disk space (models + vector DB)

## Performance

- Vector DB build: ~2-3 minutes
- Model load: ~30 seconds
- Response generation: Real-time streaming (~10-20 tokens/sec)
- Memory usage: ~6-8GB

## Troubleshooting

**"Vector database not found"**
```bash
python scripts/build_vector_db.py
```

**"Model not found"**
```bash
# The model should already be at models/base_quantized/
# If not, the notebook will download it
```

**Garbled output (Ġ characters)**
- This is a tokenizer issue - the scripts have fixes built in
- Try `--model deepseek-base` for cleaner output

## Data Sources

- **Bhagavad Gita Q&A**: 18 chapters of wisdom applied to modern life
- **Philosophy Corpus**: Classical texts from Plato and other philosophers
- **Political Thought**: Additional philosophical perspectives
