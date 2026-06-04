# Basics of RAG

Small demo showing a simple Retrieval-Augmented Generation (RAG) example.

## Contents

- `RAG.py` — Demo script that builds a small FAISS index, retrieves documents, and uses a Hugging Face causal LM to generate answers.

## Requirements

- Python 3.8+
- pip

Install dependencies:

```bash
pip install -r requirements.txt
```

Or individually:

```bash
pip install transformers torch faiss-cpu sentence-transformers
```

## Usage

Run the demo:

```bash
python RAG.py
```

Notes:
- The script downloads models the first time it runs and requires internet access.
- `torch` may select CPU-only or GPU builds depending on your environment.

## License

See repository license (if any).