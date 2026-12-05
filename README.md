VTU Textbook Knowledge Assistant (RAG)

A Retrieval-Augmented Generation (RAG) chatbot that answers questions from selected VTU textbooks and shows the book name and page number for every answer. If the textbooks do not contain the answer, it says so instead of guessing.

Problem Statement:
Finding a specific topic in a long VTU textbook is slow. General search engines and AI chatbots can return answers that are out of syllabus, outdated, or invented (hallucinations), and they cannot tell the student which page to verify.

Solution:
The system uses selected VTU textbooks as its only knowledge source:

Text is extracted from the textbook PDFs page by page.
The text is split into small overlapping chunks.
Each chunk is converted into an embedding (a vector that represents its meaning) and stored in a vector database.
When a student asks a question, the question is embedded and the most similar chunks are retrieved (semantic search).
If no chunk is close enough, the system replies that the topic is not available in the textbooks.
Otherwise, the retrieved chunks are sent to an LLM, which is told to answer only from them.
The answer is shown with the book name and page numbers.
Architecture
Textbook PDFs
     |
     v
Text extraction (PyMuPDF, with page numbers)
     |
     v
Chunking (800 characters, 150 overlap)
     |
     v
Embeddings (all-MiniLM-L6-v2)  -->  ChromaDB (vector database + metadata)
                                          |
Student question --> embedding --> semantic search --> top matching chunks
                                          |
                                distance below cut-off?
                                   |               |
                                  no              yes
                                   |               |
                   "Not available in the     Gemini LLM answers only from
                    selected textbooks"      the retrieved chunks
                                                   |
                                                   v
                                    Answer + book name + page numbers
Features:
Answers grounded in selected VTU textbooks only
Book name and page reference with every answer
Subject filter (for example, Computer Networks)
Answer styles: detailed, key points, definition
Refuses out-of-syllabus questions instead of hallucinating
Automatic fallback to backup Gemini models when one is busy
Simple chat-style web interface
Expandable: add more subjects by adding PDFs and re-running ingestion
Tech Stack
Part	Technology
Language	Python
PDF processing	PyMuPDF
Chunking	LangChain text splitter
Embeddings	Sentence Transformers (all-MiniLM-L6-v2)
Vector database	ChromaDB
LLM	Google Gemini API
Backend	FastAPI + Uvicorn
Frontend	HTML, CSS, JavaScript
Environment	VS Code
Project Structure
vtu-rag/
├── data/
│   └── pdfs/              # textbook PDFs (not included in the repo)
├── static/
│   └── index.html         # chat web page
├── app.py                 # FastAPI backend
├── rag.py                 # retrieval + LLM logic
├── ingest.py              # builds the vector database from PDFs
├── search_test.py         # tests retrieval without the LLM
├── run_tests.py           # runs questions.txt and saves results.csv
├── test_llm.py            # checks the Gemini connection
├── list_models.py         # lists Gemini models available to your key
├── questions.txt          # test questions
├── requirements.txt
├── .env.example           # template for your API key
└── .gitignore
Setup

Requirements: Python 3.11 or 3.12 recommended, a free Gemini API key from Google AI Studio, and textbook PDFs with selectable text (scanned PDFs need OCR and will not work as they are).

Clone the repository
git clone https://github.com/YOUR_USERNAME/vtu-rag.git
cd vtu-rag
Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate

On Mac or Linux: source venv/bin/activate

Install the libraries
pip install -r requirements.txt
Add your API key. Copy .env.example to a new file named .env and fill it in:
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-3.5-flash-lite

Model names change often. Run python list_models.py to see which models your key can use, and update GEMINI_MODEL if you get a "model not found" error.

Add textbooks. Put PDFs in data/pdfs/, named semester_subject_book.pdf with exactly two underscores, for example:
sem5_CN_Forouzan.pdf

The middle part (CN) is used by the subject filter in the web page.

Build the knowledge base (run once, and again whenever you add books)
python ingest.py
Start the app
uvicorn app:app --reload

Wait for Application startup complete., then open http://127.0.0.1:8000 in your browser.

Usage
Choose a subject (or "All subjects") and an answer style.
Type a question, for example: what is the OSI model.
Read the answer and check the source badges (book and page).
Out-of-scope questions such as "who won the IPL" return: This is not available in the selected textbooks.

Page numbers are PDF page numbers, which can differ from the numbers printed in the book.

Configuration

Settings in rag.py:

Setting	Meaning
MAX_DIST	Distance cut-off. Chunks farther than this are ignored. Lower is stricter.
k in retrieve()	Number of chunks retrieved per question
MODELS	Gemini models tried in order if one is busy

Settings in ingest.py: chunk_size and chunk_overlap. After changing them, delete the chroma_db folder and run python ingest.py again.

Testing
python search_test.py shows the top matching chunks and their distances for any question, without using the LLM.
python run_tests.py runs every question in questions.txt and saves results.csv with the answer, sources and best distance, so accuracy can be checked by hand.

Test run (Computer Networks, Forouzan, 4436 chunks, 30 questions):

Group	Observation
20 in-book questions	Best distances between 0.20 and 0.51; 19 returned an answer
5 out-of-scope questions	Best distances between 0.68 and 0.81; all 5 were refused
Short and misspelled questions	Answered correctly (for example "what is arp", "wat is subnetting")

One comparison question ("difference between a hub, switch and router") was refused because the retrieved passages did not contain a direct comparison. The system prefers refusing to guessing.

Limitations
Diagrams, tables and complex equations are not understood (text extraction only).
Scanned PDFs need OCR, which is not included.
Page numbers are PDF page numbers, not the printed ones.
The free Gemini tier can be slow or busy at peak times.
Answers depend on retrieval quality, so questions that span several sections may be refused.
Future Work
Add more branches, semesters and subjects
Show the exact source passage under each answer
Chat history and follow-up questions
OCR support for scanned books
Better retrieval (re-ranking, hybrid keyword and semantic search)

Note on Textbooks and Keys:

The textbooks are copyrighted and are not included in this repository. This project is for academic and educational use only. Never upload your .env file or API key. If a key is ever uploaded by mistake, delete it in Google AI Studio and create a new one.
