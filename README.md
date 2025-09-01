# 📚 Hot-off-the-Press Research Digest (RAG + Groq + HuggingFace)

## 🔍 Overview

This project builds a Research Digest Generator that:

- **Fetches** the latest research papers from arXiv
- **Embeds** their abstracts using Hugging Face Sentence Transformers (free, no API key required)
- **Stores** them in a FAISS vector database for semantic search
- **Uses** Groq LLM `openai/gpt-oss-20b` to generate:
  - Daily bullet-point digests of recent papers
  - Question-answering on-demand (e.g., "What's new in reinforcement learning?")

This is a true **Retrieval-Augmented Generation (RAG)** pipeline without needing OpenAI or other paid APIs.

## ⚡ Features

- **Daily Digest Mode** → Summarizes latest arXiv papers in plain English
- **Question Mode** → Ask queries like "What's new in reinforcement learning?" and get context-aware answers
- **Free & Open** → Uses Hugging Face embeddings + Groq's free-tier API
- **Extensible** → Can be turned into a web app (Streamlit, Flask, or Next.js frontend)

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| **Data Source** | arXiv API |
| **Embeddings** | `sentence-transformers/all-MiniLM-L6-v2` (free, Hugging Face) |
| **Vector DB** | FAISS |
| **LLM** | Groq `openai/gpt-oss-20b` |
| **Environment** | Google Colab or local Python |

## 🚀 Getting Started

### 1. Install Dependencies

```bash
pip install arxiv faiss-cpu groq sentence-transformers python-dotenv
```

### 2. Set Up API Key

Get your Groq API key from [console.groq.com](https://console.groq.com) and add it to your environment:

```bash
export GROQ_API_KEY="your_groq_api_key_here"
```

Or create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key_here
```

### 3. Run the Notebook

Open the notebook in Google Colab and run the cells to start generating digests.

## 🧩 Usage

Run the notebook cells in order:

### Daily Digest
Automatically summarizes the latest cs.AI papers into a short digest.

### Question Answering
Ask questions like:
```python
ask_question("What are the latest methods in reinforcement learning?", db, papers)
```

## 📊 Example Output

### Daily Digest Example:
```
🔎 Fetching latest papers...
📝 Generating digest with Groq...

1. 📄 Title: Efficient Transformer Architectures
   📝 Summary: Proposes a lightweight transformer variant with reduced compute.
   🌍 Why it matters: Enables faster training for large-scale NLP tasks.
   🔗 Link: https://arxiv.org/abs/1234.5678
```

### Question Answering Example:
```
Q: What are the latest methods in reinforcement learning?

A: Recent papers explore hybrid policy optimization techniques, leveraging 
transformer-based representations, and introducing new exploration mechanisms 
for sample efficiency...
```



## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [arXiv](https://arxiv.org) for providing free access to research papers
- [Hugging Face](https://huggingface.co) for free embedding models
- [Groq](https://groq.com) for fast LLM inference
- [FAISS](https://github.com/facebookresearch/faiss) for efficient vector search

---

✅ **With this setup, you now have a fully working RAG pipeline using:**
- Free embeddings (Hugging Face)
- FAISS for retrieval  
- Groq's `openai/gpt-oss-20b` for summarization + Q&A