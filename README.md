# 📄 Smart PDF RAG Assistant

A production-ready **Retrieval-Augmented Generation (RAG)** web application that allows users to upload any PDF document and ask context-grounded questions with zero hallucinations.

🔗 **Live Demo:** [Try it on Hugging Face Spaces](https://huggingface.co)

---

## 🧠 How It Works (Architecture)

Unlike basic chatbots that paste entire documents into a prompt, this system uses **Vector Semantic Search**:

1. **Text Extraction & Chunking:** Parses uploaded PDF files (`pypdf`) and splits text into manageable 600-character chunks.
2. **Vector Embeddings:** Encodes each chunk into dense vector representations using `gemini-embedding-001`.
3. **Semantic Retrieval:** Converts the user's question into an embedding and calculates vector similarity (`numpy`) to retrieve the **Top-3 most relevant chunks**.
4. **Grounded Response Generation:** Passes only the retrieved context to `gemini-3.5-flash-lite` with strict instructions to answer solely from the provided text.

---

## 🛠️ Tech Stack

* **Language:** Python 3.12+
* **LLM & Embeddings:** Google GenAI SDK (`gemini-3.5-flash-lite`, `gemini-embedding-001`)
* **Vector Math:** NumPy
* **PDF Processing:** PyPDF
* **Frontend & Hosting:** Gradio & Hugging Face Spaces

---

## 🚀 Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd smart-pdf-rag-assistant
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt gradio
   ```

3. **Set your Gemini API Key:**
   ```bash
   export GEMINI_API_KEY="your_api_key_here"
   ```

4. **Launch the app:**
   ```bash
   python app.py
   ```

---

## 👨‍💻 Author
**Ahmad Yar** — BS Artificial Intelligence Student  
[Hugging Face](https://huggingface.co) | [GitHub](https://github.com)
