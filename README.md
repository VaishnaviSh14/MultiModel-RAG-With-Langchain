# MultiModel-RAG-With-LangChain

A **multimodal Retrieval-Augmented Generation (RAG)** framework built using LangChain, PyMuPDF (fitz), CLIP embeddings, and a custom FAISS vector index — allowing you to embed, index, and query mixed-modality documents (text + images) such as PDFs.  

---

## ✨ Features

- Support for **multimodal documents** (text + images) — e.g. PDFs containing both paragraphs and figures.  
- Extracts text via PyMuPDF and chunks it for embedding + retrieval.  
- Extracts image content and embeds via CLIP for semantic similarity.  
- Stores embeddings (both text and image) in a custom FAISS index.  
- Provides a retrieval + generation pipeline (RAG) that can answer user queries using context from both text and images.  
- Demonstrates a **local setup** (no need for cloud services) — good for experimentation, research, or private data.  

---

## 🛠️ How It Works (Workflow)

1. **Ingest documents** — Open PDF (or other supported formats), extract text and images.  
2. **Chunk the content** — Split long text into manageable chunks; treat each image as a separate chunk.  
3. **Embed content** — Use CLIP to generate embeddings for both text and images (normalized vectors).  
4. **Build vector store** — Store all embeddings (with metadata) in FAISS via the `from_embeddings` method.  
5. **Query + retrieval** — Given a user query, embed (or encode) the query and retrieve top-k most similar documents (text or image).  
6. **Answer generation** — Combine retrieved content into a prompt (text + image placeholders) and pass to an LLM (or local text-generation model) to generate final answer.  

---

## 🚀 Quick Start / Installation

```bash
# Clone the repo
git clone https://github.com/<your-username>/MultiModel-RAG-With-Langchain.git
cd MultiModel-RAG-With-Langchain

# (Optional) create a virtual environment
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

# Install Python dependencies
pip install -r requirements.txt



