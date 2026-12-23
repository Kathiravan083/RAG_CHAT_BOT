# DocuMind — RAG PDF Assistant

DocuMind is a document question-answering application built with **Retrieval-Augmented Generation (RAG)**. It allows users to upload a PDF, convert its content into searchable text chunks, and ask questions using a clean, responsive interface.

The application retrieves relevant passages from the uploaded document and uses **Google Gemini** to generate answers grounded in that context.

## Features

- **PDF upload:** Upload a PDF document through the Gradio interface.
- **Text extraction:** Extract document text using PyPDF.
- **Text chunking:** Split extracted content into manageable chunks with overlap.
- **Semantic search:** Create embeddings with Sentence Transformers and store them in a FAISS vector index.
- **Context-based answers:** Retrieve the three most relevant chunks and pass them to Google Gemini.
- **Light professional UI:** A pure white interface with blue accents, subtle borders, and responsive components.
- **Missing-answer handling:** The model is instructed to say when the answer is not found in the retrieved document context.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| LangChain | Document processing and retrieval workflow |
| PyPDF | PDF text extraction |
| Sentence Transformers (`all-MiniLM-L6-v2`) | Text embeddings |
| FAISS | Vector similarity search |
| Google Gemini (`gemini-2.5-flash-lite`) | Context-grounded answer generation |
| Gradio | Web interface |

## How It Works

1. The user uploads a PDF.
2. PyPDF extracts the document text.
3. LangChain splits the text into chunks of 500 characters with 50 characters of overlap.
4. Sentence Transformers converts the chunks into embeddings.
5. FAISS stores the embeddings in a searchable vector index.
6. When the user asks a question, the application retrieves the top three relevant chunks.
7. The retrieved context and question are sent to Google Gemini.
8. The generated answer is displayed in the Gradio interface.

```text
PDF Upload
    |
    v
Text Extraction (PyPDF)
    |
    v
Text Chunking (LangChain)
    |
    v
Embedding Generation (Sentence Transformers)
    |
    v
FAISS Vector Index
    |
    v
User Question
    |
    v
Top-3 Relevant Chunks
    |
    v
Google Gemini
    |
    v
Document-Grounded Answer
```

## Getting Started

### Prerequisites

- Python 3.10 or newer is recommended.
- A Google Gemini API key.
- Jupyter Notebook or JupyterLab.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/DocuMind-RAG-PDF-Assistant.git
cd DocuMind-RAG-PDF-Assistant
```

Replace `YOUR_USERNAME` with your GitHub username and adjust the repository name if needed.

### 2. Open the notebook

Open `DocuMind_RAG_PDF_Assistant.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.

### 3. Install dependencies

Run the notebook's installation cell:

```bash
pip install langchain langchain-community langchain-text-splitters
pip install sentence-transformers faiss-cpu pypdf
pip install google-genai gradio
```

### 4. Configure your Gemini API key

When prompted by the notebook, enter your Google Gemini API key. The notebook uses `getpass` so the key is not displayed as ordinary input.

You can obtain an API key through [Google AI Studio](https://aistudio.google.com/).

### 5. Run the application

Run the notebook cells in order. The final cell launches the Gradio application locally.

1. Upload a PDF.
2. Select **Build knowledge base**.
3. Wait for the indexing status to confirm that the knowledge base is ready.
4. Enter a question about the uploaded document.
5. Select **Generate answer**.

## Project Structure

```text
DocuMind-RAG-PDF-Assistant/
|
|-- DocuMind_RAG_PDF_Assistant.ipynb
|-- README.md
|-- .gitignore
```

## Configuration

The notebook includes a `PROJECT_LINKS` dictionary for optional profile links in the application footer:

```python
PROJECT_LINKS = {
    "GitHub": "https://github.com/YOUR_USERNAME",
    "Portfolio": "https://YOUR_PORTFOLIO_URL",
    "LinkedIn": "https://www.linkedin.com/in/YOUR_PROFILE"
}
```

Replace the example values with your real URLs. Leave a value empty if you do not want that link displayed.

## Current Scope and Limitations

- The current workflow processes one uploaded PDF at a time.
- The FAISS index is created in memory and is not saved for reuse after the application stops.
- Retrieval uses the three most similar text chunks.
- Answers depend on the quality of the PDF text extraction and the relevance of retrieved passages.
- Scanned PDFs that do not contain extractable text may require OCR, which is not currently included.
- The application does not currently display source-page citations alongside generated answers.
- The notebook is configured for local execution. Public deployment requires additional configuration and security review.

## Security Notes

- **Never commit API keys** or credentials to GitHub.
- Do not upload confidential or sensitive documents to an untrusted public demo.
- Keep `.env` files, local secrets, and private test documents out of version control.
- Review Gradio sharing and deployment settings before exposing the application publicly.

## Future Improvements

- Display source passages and page references with each answer.
- Add support for multiple PDFs in one knowledge base.
- Persist and reload FAISS indexes.
- Add conversation history and follow-up questions.
- Add OCR support for scanned documents.
- Add deployment configuration for a hosted demo.

## Author

**YOUR NAME**

- GitHub: [YOUR GITHUB PROFILE](https://github.com/YOUR_USERNAME)
- Portfolio: [YOUR PORTFOLIO](https://YOUR_PORTFOLIO_URL)
- LinkedIn: [YOUR LINKEDIN PROFILE](https://www.linkedin.com/in/YOUR_PROFILE)

---

If you find this project useful, feel free to star the repository.
