# 🚀 Advanced RAG FastAPI Application

An enterprise-level Retrieval-Augmented Generation (RAG) application built using **FastAPI**, **LangChain**, **Google Gemini**, and **ChromaDB**.

This project allows users to upload multiple document formats, converts them into embeddings, stores them in a vector database, retrieves relevant information using semantic search, and generates accurate AI responses using Gemini.

---

# 📌 Features

✅ FastAPI REST APIs

✅ Google Gemini LLM Integration

✅ Google Gemini Embeddings

✅ Chroma Vector Database

✅ SQLite Metadata Database

✅ PDF Support

✅ DOCX Support

✅ TXT Support

✅ Multi File Upload

✅ Duplicate File Detection (SHA256)

✅ Semantic Search

✅ Retrieval-Augmented Generation (RAG)

✅ Conversation History

✅ Source Citation

✅ Debug APIs

✅ Modular Project Structure

---

# 🏗 Architecture

```
                    +----------------------+
                    |   User Question      |
                    +----------+-----------+
                               |
                               |
                        FastAPI REST API
                               |
                               |
                     Retrieval Service
                               |
                               |
                  Chroma Vector Database
                               |
                Similar Chunks Retrieved
                               |
                               |
                      Gemini LLM (LLM)
                               |
                               |
                     Final AI Response
```

---

# 📁 Project Structure

```
rag_fastapi_app/
│
├── app/
│   ├── api/
│   ├── core/
│   ├── schemas/
│   ├── services/
│   ├── utils/
│   └── main.py
│
├── uploaded_docs/
├── chroma_db/
├── app_data/
│
├── requirements.txt
├── .env
└── README.md
```

---

# 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| FastAPI | REST API Framework |
| LangChain | AI Orchestration |
| Google Gemini | Large Language Model |
| Gemini Embeddings | Text Embedding |
| ChromaDB | Vector Database |
| SQLite | Metadata Storage |
| Python | Backend Language |

---

# 📦 Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/rag_fastapi_app.git
```

```
cd rag_fastapi_app
```

---

## Create Virtual Environment

Windows

```bash
python -m venv venv
```

Activate

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ⚙ Environment Variables

Create a `.env` file.

```
GOOGLE_API_KEY=YOUR_API_KEY

LLM_MODEL=gemini-1.5-flash
EMBEDDING_MODEL=models/gemini-embedding-2

UPLOAD_DIR=uploaded_docs
CHROMA_PERSIST_DIR=chroma_db
SQLITE_DB_PATH=app_data/rag.db

COLLECTION_NAME=rag_documents

CHUNK_SIZE=1000
CHUNK_OVERLAP=200
TOP_K=4

MAX_FILE_SIZE_MB=10
MAX_FILES_PER_UPLOAD=10

SUPPORTED_EXTENSIONS=.pdf,.txt,.docx

MAX_HISTORY_MESSAGES=10
```

---

# ▶ Run Application

```bash
uvicorn app.main:app --reload
```

Open Swagger

```
http://127.0.0.1:8000/docs
```

---

# 📄 Supported Documents

Currently supported

- PDF

- DOCX

- TXT

---

# 🔄 RAG Workflow

```
Upload Document

↓

Read File

↓

Split into Chunks

↓

Generate Embeddings

↓

Store into ChromaDB

↓

User Question

↓

Embedding Generation

↓

Similarity Search

↓

Relevant Chunks

↓

Gemini

↓

Final Response
```

---

# 📚 Available APIs

## Upload Single File

POST

```
/rag/upload
```

---

## Upload Multiple Files

POST

```
/rag/upload-multiple
```

---

## Ask Question

POST

```
/rag/ask
```

Example

```json
{
  "question":"What is maternity leave?",
  "session_id":"employee001"
}
```

---

## List Uploaded Documents

GET

```
/rag/documents
```

---

## Delete Document

DELETE

```
/rag/documents/{document_id}
```

---

## Chat History

GET

```
/rag/chat-history/{session_id}
```

---

## Clear Chat

DELETE

```
/rag/chat-history/{session_id}
```

---

## Debug Vector Database

GET

```
/rag/debug/vector-store
```

---

## Debug Retrieval

POST

```
/rag/debug/retrieve
```

---

# 📊 Project Flow

```
User Uploads File
        │
        ▼
Document Loader
        │
        ▼
Chunking Service
        │
        ▼
Embedding Service
        │
        ▼
Chroma Vector Database
        │
        ▼
Question Asked
        │
        ▼
Retriever
        │
        ▼
Relevant Chunks
        │
        ▼
Gemini LLM
        │
        ▼
Final Answer
```

---

# 🧠 Concepts Covered

- Retrieval Augmented Generation

- Vector Database

- Embeddings

- Semantic Search

- Chunking

- Metadata Filtering

- Similarity Search

- Prompt Engineering

- Context Injection

- Chat History

- FastAPI Dependency Injection

- Modular Architecture

- Enterprise Folder Structure

---

# 📈 Future Improvements

- CSV Support

- Excel Support

- Markdown Support

- HTML Support

- PowerPoint Support

- OCR Support

- Image Question Answering

- Hybrid Search

- BM25 Retrieval

- Parent Document Retriever

- Multi Vector Retriever

- Cross Encoder Reranking

- Streaming Responses

- Authentication

- Docker Support

- Kubernetes Deployment

- CI/CD Pipeline

---

# 👨‍💻 Author

Rajendran M L

Python Backend Developer

FastAPI | Django | LangChain | RAG | AI Agents | Gemini | ChromaDB

---

# ⭐ If you found this project useful

Please consider giving this repository a ⭐ on GitHub.

It helps others discover the project and motivates future improvements.