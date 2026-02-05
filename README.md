# 📺 YouTube AI Chatbot (RAG-based Analysis)

A powerful, Retrieval-Augmented Generation (RAG) powered tool that allows you to summarize and chat with any YouTube video transcript. Simply provide a YouTube video ID, and the agent will use advanced LLMs and vector search to answer your questions with precision.

## ✨ Features

- **Transcript Extraction**: Automatically fetches captions from YouTube videos (supports multiple languages).
- **Semantic Search**: Uses local vector storage (FAISS) and high-quality embeddings (`BAAI/bge-base-en-v1.5`) for fast, relevant context retrieval.
- **Intelligent Q&A**: Powered by **DeepSeek V3** via HuggingFace for accurate summarization and factual question-answering.
- **Strict Grounding**: The AI is instructed to answer *only* based on the video context, preventing hallucinations.

## 🛠️ Tech Stack

- **LangChain**: For building the RAG pipeline and agent logic.
- **HuggingFace**: Host for Embeddings and the LLM endpoint.
- **FAISS**: High-performance local vector database.
- **DeepSeek V3**: State-of-the-market LLM for reasoning and analysis.

## 🚀 Getting Started

### Prerequisites

1. **Python 3.8+**
2. **HuggingFace API Token**: Get yours [here](https://huggingface.co/settings/tokens).

### Installation

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd YoutubeChatbot
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Usage

1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook YoutubeChatbot.ipynb
   ```
2. In the first cell, set your HuggingFace API Token:
   ```python
   os.environ["HUGGINGFACEHUB_API_TOKEN"] = "your_token_here"
   ```
3. Set the `video_id` of the YouTube video you want to analyze:
   ```python
   video_id = "your_video_id"
   ```
4. Run all cells to process the transcript and start querying!

## 📜 Example Query

```python
main_chain.invoke("Can you summarize the key points of this video?")
```

## ⚠️ Limitations

- Requires the video to have accessible captions (manual or auto-generated).
- Dependent on HuggingFace Hub availability for model inference.

---
*Created with ❤️ using LangChain and DeepSeek.*
