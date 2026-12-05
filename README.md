# 📚 VTU Textbook Knowledge Assistant (RAG)

An AI-powered **Retrieval-Augmented Generation (RAG) chatbot** that answers students' questions using selected VTU textbooks. It provides textbook names and PDF page numbers with every answer, helping students find accurate, syllabus-related information.

## 🎯 Problem Statement

Searching for specific topics in lengthy VTU textbooks is time-consuming. General AI chatbots may generate incorrect or out-of-syllabus answers without providing reliable references.

## 💡 Solution

This project uses RAG technology to extract textbook content, generate embeddings, and store them in ChromaDB. When a student asks a question, the system retrieves relevant passages and uses Google Gemini to generate an answer based only on the retrieved content.

If the information is unavailable, the chatbot refuses to guess.

## ✨ Key Features

- Textbook-based answers using selected VTU PDFs.
- Book name and page number references.
- Subject-wise filtering.
- Multiple answer styles: Detailed, Key Points, and Definition.
- Semantic search using embeddings.
- Prevents unsupported and out-of-syllabus answers.
- Automatic fallback to backup Gemini models.
- Simple chat-style web interface.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python |
| PDF Processing | PyMuPDF |
| Chunking | LangChain |
| Embeddings | Sentence Transformers |
| Vector Database | ChromaDB |
| AI Model | Google Gemini API |
| Backend | FastAPI, Uvicorn |
| Frontend | HTML, CSS, JavaScript |


🏗️ System Architecture

             VTU Textbook PDFs
                     |
                     v
          Text Extraction (PyMuPDF)
             with Page Numbers
                     |
                     v
             Text Chunking
          (800 characters, 150 overlap)
                     |
                     v
             Text Embeddings
            (all-MiniLM-L6-v2)
                     |
                     v
                 ChromaDB
            (Vector Database)
                     |
                     |
Student Question     |
        |            |
        v            |
  Question Embedding |
        |            |
        v            |
   Semantic Search <-+
        |
        v
 Retrieve Top Matching Chunks
        |
        v
   Similarity Threshold Check
        |
        +----------------------+
        |                      |
        v                      v
   No Relevant              Relevant
    Content                  Content
        |                      |
        v                      v
  Not Available          Gemini LLM
  in Selected                |
  Textbooks                  v
                       Generate Answer
                       from Retrieved
                           Chunks
                              |
                              v
                      Answer + Book Name
                         + Page Number


## 📂 Project Structure

```text
vtu-rag/
├── data/pdfs/          # Textbook PDFs
├── static/
│   └── index.html      # Web interface
├── app.py              # FastAPI backend
├── rag.py              # RAG implementation
├── ingest.py           # PDF ingestion
├── search_test.py      # Retrieval testing
├── run_tests.py        # Automated testing
├── test_llm.py         # Gemini API testing
├── list_models.py      # Available Gemini models
├── questions.txt       # Test questions
├── requirements.txt
├── .env.example
└── .gitignore
```

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/vtu-rag.git
cd vtu-rag
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure Gemini API key**

Create a `.env` file using `.env.example` and add:

```env
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=your_model_name
```

**5. Add textbooks**

Place selectable-text PDF files inside `data/pdfs/`.

**6. Build the knowledge base**

```bash
python ingest.py
```

**7. Start the application**

```bash
uvicorn app:app --reload
```

Open `http://127.0.0.1:8000` in your browser.

## 🧪 Testing

- `search_test.py` – Tests document retrieval.
- `run_tests.py` – Evaluates questions and generates results.csv.
- `test_llm.py` – Checks Gemini API connectivity.

Tested with the Computer Networks textbook (Forouzan), containing 4,436 chunks. In the test run, 19 out of 20 in-book questions were answered, and all 5 out-of-scope questions were correctly refused.

## ⚠️ Limitations

- Scanned PDFs require OCR support.
- Diagrams, tables, and complex equations are not fully supported.
- Page references indicate PDF page numbers.
- Response speed depends on Gemini API availability and retrieval quality.

## 🚀 Future Enhancements

- Support additional VTU subjects and semesters.
- Add OCR for scanned textbooks.
- Display exact source passages.
- Implement chat history and follow-up questions.
- Improve retrieval using hybrid search and re-ranking.

## 🔐 Note

Textbooks are copyrighted and are not included in this repository. This project is intended for academic and educational purposes. Never upload your `.env` file or API keys.

## 👩‍💻 Author

**Pragathi**

Developed as an academic project using Artificial Intelligence and Retrieval-Augmented Generation.
