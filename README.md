<p align="center">
  <img src="images/hero.svg" alt="DocuMind AI - chat with your documents" width="100%"/>
</p>

<p align="center">
  <b>An AI-powered PDF question-answering app.</b><br/>
  Upload a PDF, ask in natural language, and get answers grounded in your document with the source chunks shown.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white" alt="FAISS"/>
  <img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Sentence%20Transformers-all--MiniLM--L6--v2-7c3aed?style=flat-square" alt="Sentence Transformers"/>
  <img src="https://img.shields.io/badge/RAG-Retrieval--Augmented%20Generation-db2777?style=flat-square" alt="RAG"/>
</p>

---

## ⚡ Ask in 3 steps

<table>
  <tr>
    <td align="center" width="33%">
      <h3>① Upload</h3>
      Drop in a PDF and click <b>Process PDF</b>
    </td>
    <td align="center" width="33%">
      <h3>② Ask</h3>
      Type any question about the document in the chat box
    </td>
    <td align="center" width="33%">
      <h3>③ Understand</h3>
      Get an answer plus the exact source chunks it came from
    </td>
  </tr>
</table>

## 🔢 At a glance

<div align="center">

| ✂️ Chunk size | 🔁 Overlap | 🧬 Embedding size | 🎯 Retrieved chunks |
|:---:|:---:|:---:|:---:|
| **500** characters | **100** characters | **384** dimensions | **Top 3** |

</div>

---

## 📸 See it in action

<table>
  <tr>
    <td align="center"><b>🖥️ Interface</b></td>
    <td align="center"><b>💬 Chat and answer</b></td>
  </tr>
  <tr>
    <td><img src="images/UI.png" alt="DocuMind AI UI"/></td>
    <td><img src="images/chat-answer.png" alt="DocuMind AI Chat"/></td>
  </tr>
</table>

---

## 🧠 Under the hood: RAG architecture

DocuMind AI uses **Retrieval-Augmented Generation (RAG)**. Instead of relying only on the language model's built-in knowledge, it retrieves the relevant parts of your document and hands them to Gemini as context.

<p align="center">
  <img src="images/architecture.svg" alt="DocuMind AI RAG architecture" width="100%"/>
</p>

<details>
<summary><b>📋 Step-by-step workflow</b></summary>

<br/>

1. **PDF Upload:** The user uploads a PDF document.
2. **Text Extraction:** PyMuPDF extracts readable text from the document.
3. **Text Chunking:** Extracted text is divided into smaller chunks with overlapping content.
4. **Embedding Generation:** Sentence Transformers converts each chunk into a 384-dimensional vector.
5. **Vector Storage:** FAISS stores the vectors for similarity search.
6. **Question Processing:** The user's question is converted into an embedding.
7. **Context Retrieval:** FAISS retrieves the three most relevant document chunks.
8. **Answer Generation:** Google Gemini generates an answer using the retrieved context.
9. **Source Display:** The application displays the retrieved document chunks for reference.

</details>

<details>
<summary><b>🗺️ Original Mermaid diagram</b></summary>

```mermaid
flowchart TD
    A[Upload PDF] --> B[PyMuPDF Text Extraction]
    B --> C[Text Chunking]
    C --> D[Sentence Transformer Embeddings]
    D --> E[FAISS Vector Database]

    F[User Question] --> G[Question Embedding]
    G --> H[FAISS Similarity Search]

    E --> H

    H --> I[Retrieve Top 3 Chunks]
    I --> J[Prepare Context]
    J --> K[Google Gemini API]
    K --> L[AI Generated Answer]
    L --> M[Display Answer and Sources]
```

</details>

### 🔬 Core concepts

<details>
<summary><b>✂️ Text chunking</b></summary>

<br/>

Large documents are divided into smaller text segments to make information retrieval more effective.

- Chunk Size: 500 characters
- Chunk Overlap: 100 characters

</details>

<details>
<summary><b>🧬 Embeddings</b></summary>

<br/>

The `all-MiniLM-L6-v2` model converts text into numerical vectors. Each embedding contains **384 dimensions** and represents semantic information from the text.

</details>

<details>
<summary><b>🔍 FAISS vector search</b></summary>

<br/>

FAISS performs similarity search to identify document chunks relevant to a user's question. The application uses normalized vectors with inner-product similarity to calculate cosine similarity.

</details>

<details>
<summary><b>🤖 Retrieval-Augmented Generation</b></summary>

<br/>

RAG combines information retrieval with generative AI. Instead of relying only on the language model's existing knowledge, DocuMind AI retrieves relevant document content and provides it as context to Gemini.

</details>

---

## ✨ Features

| | | |
|---|---|---|
| 📄 **PDF Text Extraction**<br/>Extract readable text from uploaded PDFs | ✂️ **Intelligent Chunking**<br/>Split large documents into overlapping chunks | 🧠 **Semantic Embeddings**<br/>Turn text into vectors with Sentence Transformers |
| 🔍 **Vector Search**<br/>Retrieve relevant chunks with FAISS | 🤖 **AI-Powered Answers**<br/>Natural-language responses from Google Gemini | 📚 **Source References**<br/>See the chunks used to generate each answer |
| 💬 **Interactive Chat**<br/>Ask multiple questions about a document | 🎨 **Modern UI**<br/>Clean, responsive Streamlit interface | 🔄 **Document Management**<br/>Upload a new document or reset the chat |

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Core programming language |
| 🖥️ Streamlit | Interactive web application |
| 📄 PyMuPDF | PDF text extraction |
| 🧬 Sentence Transformers | Text embeddings |
| 🔤 all-MiniLM-L6-v2 | Embedding model |
| 🗂️ FAISS | Vector similarity search |
| ✨ Google Gemini API | AI answer generation |
| 🔢 NumPy | Numerical operations |
| 🔑 python-dotenv | Environment variable management |

---

## 🚀 Quick Start

```bash
# 1. Clone and enter the project
git clone https://github.com/21vicky/DocuMind-AI.git
cd DocuMind-AI

# 2. Create a virtual environment
python -m venv venv

# 3. Install dependencies (after activating the environment, see below)
pip install -r requirements.txt
```

<details>
<summary><b>🪟 Activate the virtual environment</b></summary>

<br/>

**Windows PowerShell**

```powershell
.\venv\Scripts\Activate.ps1
```

**Windows Command Prompt**

```cmd
venv\Scripts\activate
```

</details>

### 🔑 Add your Gemini API key

1. Get a key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Create a `.env` file in the project root.
3. Add this line, replacing the placeholder with your real key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

> 🔒 **Important:** Never upload your `.env` file or expose your API key publicly. It is excluded from Git through `.gitignore`.

### ▶️ Run it

```bash
python -m streamlit run app.py
```

The app opens in your browser, usually at `http://localhost:8501`.

### 📖 Usage

1. Launch DocuMind AI.
2. Upload a PDF document.
3. Click **Process PDF**.
4. Wait for text extraction, embedding generation, and vector database creation.
5. Enter a question in the chat input.
6. Receive an AI-generated answer based on your document.
7. Expand the source section to inspect the retrieved text chunks.

---

## 📂 Project Structure

<details>
<summary><b>Click to expand</b></summary>

```text
DocuMind-AI/
│
├── src/
│   ├── pdf_processor.py
│   ├── text_chunker.py
│   ├── embedding.py
│   ├── vector_store.py
│   └── gemini_client.py
│
├── data/
│
├── images/                 # screenshots, README hero and architecture animation
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

</details>

---

## ⚠️ Current Limitations

> - Supports PDF documents only.
> - Scanned PDFs without an embedded text layer are not currently supported.
> - Answers depend on the quality and content of the uploaded document.
> - An active internet connection and valid Gemini API key are required for AI-generated answers.
> - Very large documents may require additional processing time.
> - Similarity scores are retrieval metrics, not guaranteed answer-confidence percentages.

## 🔮 Roadmap

- [ ] Support multiple PDF documents
- [ ] Add OCR support for scanned PDFs
- [ ] Add conversation memory
- [ ] Implement document summarization
- [ ] Add downloadable chat history
- [ ] Support DOCX and TXT files
- [ ] Deploy with a public application URL
- [ ] Improve retrieval using advanced RAG techniques

---

## 👨‍💻 Developer

<table>
  <tr>
    <td>
      <b>Vignesh U</b><br/>
      Full Stack Developer | Python | AI & Data Analytics<br/><br/>
      <a href="https://github.com/21vicky"><img src="https://img.shields.io/badge/GitHub-21vicky-181717?style=flat-square&logo=github"/></a>
      <a href="https://github.com/21vicky/DocuMind-AI"><img src="https://img.shields.io/badge/Repo-DocuMind--AI-7c3aed?style=flat-square&logo=github"/></a>
      <a href="https://linkedin.com/in/vignesh1121"><img src="https://img.shields.io/badge/LinkedIn-vignesh1121-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
    </td>
  </tr>
</table>

## 📜 License

License information will be added once a license file is included in the repository.

<p align="center"><sub>📚 Built with RAG, FAISS and Gemini · If DocuMind AI helped you, a ⭐ means a lot</sub></p>
