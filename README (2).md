# RAG Q&A with FAISS

Question answering over PDFs and URLs using LangChain, FAISS, and HuggingFace.

## Install

```bash
pip install langchain langchain-core langchain-community langchain-huggingface \
    langchain-text-splitters faiss-cpu sentence-transformers pypdf \
    beautifulsoup4 lxml huggingface_hub transformers
```

## Set token

```python
import os
os.environ["HUGGINGFACEHUB_API_TOKEN"] = "your_token_here"
```

## Usage

```python
# from URLs
ask_query(
    query="What are large language models?",
    urls=["https://en.wikipedia.org/wiki/Large_language_model"],
    answer_length="medium"
)

# from PDF
ask_query(
    query="What are the key findings?",
    pdf_path="/content/your_file.pdf",
    answer_length="long"
)
```

`answer_length` options: `short` / `medium` / `long` / `detailed`

## Models

- Embeddings: `sentence-transformers/all-MiniLM-L6-v2`
- LLM: `Qwen/Qwen2.5-7B-Instruct` via HuggingFace Inference API
