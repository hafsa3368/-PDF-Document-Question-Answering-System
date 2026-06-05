# 📄 PDF & Document Question Answering System
> An intelligent RAG-based QA system that answers questions from PDF and Word documents using LLMs.

---

## 🚀 Overview

This project implements a **Retrieval-Augmented Generation (RAG)** pipeline that allows users to upload PDF or Word documents and ask natural language questions. The system retrieves relevant context and generates accurate, grounded answers — no hallucinations from irrelevant data.

**Key highlight:** Extended standard PDF support to handle `.docx` (Word) files using `Unstructured`, solving a real-world ingestion problem.

---

## 🛠️ Tech Stack

| Component | Tool |
|---|---|
| LLM | Groq (fast inference) |
| Embeddings | HuggingFace Sentence Transformers |
| Vector Store | FAISS |
| Document Loader | PyPDFLoader + Unstructured (for .docx) |
| Text Splitting | RecursiveCharacterTextSplitter |
| Orchestration | LangChain |

---

## 🧠 How It Works

```
User uploads PDF / Word doc
        ↓
Document loaded & split into chunks
        ↓
Chunks embedded via HuggingFace
        ↓
Stored in FAISS vector index
        ↓
User asks a question
        ↓
Top-k relevant chunks retrieved
        ↓
Groq LLM generates answer from context
```

---

## 🤖 Development Approach

**All code engineered using AI as a thinking partner** — problem defined, architected, and debugged by me. No tutorials followed.

---

## 💡 Key Problem Solved

Standard LangChain `PyPDFLoader` could not handle Word (`.docx`) files. I integrated `unstructured` library as a separate loader to support `.docx` ingestion — making the pipeline format-agnostic.

---

## ⚙️ Setup & Run

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/pdf-document-qa-rag.git
cd pdf-document-qa-rag

# Install dependencies
pip install -r requirements.txt

# Add your Groq API key
export GROQ_API_KEY="your_key_here"

# Run
python app.py
```

---

## 📁 Project Structure

```
pdf-document-qa-rag/
│
├── app.py                  # Main application
├── loader.py               # PDF + DOCX loader logic
├── embeddings.py           # HuggingFace embedding setup
├── retriever.py            # FAISS vector store & retrieval
├── chain.py                # LangChain QA chain
├── requirements.txt
└── README.md
```

---

## 🔮 Future Improvements

- [ ] Add Streamlit UI for file upload and chat interface
- [ ] Support more formats (Excel, HTML, CSV)
- [ ] Add conversation memory for multi-turn QA
- [ ] Deploy on Hugging Face Spaces
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/https://colab.research.google.com/drive/1eDmaZcW0Cdz9dl3m9rPGCDhTvBxqa2sS?authuser=2)

---

## 👩‍💻 Author

**Hafsa** — MPhil Data Science | NLP & AI Engineer  
🔗 [LinkedIn](https://linkedin.com/in/hafsa904) | 🐙 [GitHub](https://github.com/hafsa3368)
