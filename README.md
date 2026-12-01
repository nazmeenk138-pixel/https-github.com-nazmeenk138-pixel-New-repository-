AI-Based Document Query Assistant

Project Overview

The AI-Based Document Query Assistant is a Python-based application that allows users to upload PDF documents and ask questions related to their content. It extracts information from documents and provides relevant answers using AI and similarity-based search.

Objectives

- To make document searching easier and faster.
- To extract text from uploaded PDF files.
- To divide extracted text into smaller chunks.
- To generate embeddings for document content.
- To retrieve relevant information using FAISS.
- To provide answers to user questions through an interactive interface.

Key Features

- PDF document upload.
- Automatic text extraction.
- Text processing and chunking.
- Embedding generation.
- FAISS vector database for similarity search.
- AI-powered question answering.
- Interactive Streamlit interface.
- Search history support.

Technologies Used

- Python
- Streamlit
- FAISS
- Sentence Transformers
- NumPy
- pdfplumber
- Google Gemini API
- Google GenAI

Project Workflow

1. User uploads a PDF document.
2. The system extracts text from the PDF.
3. Extracted text is divided into smaller chunks.
4. Embeddings are generated from the text.
5. FAISS stores and searches the vector representations.
6. User enters a question.
7. The system retrieves relevant information and generates an answer.

Project Structure

- "app.py" – Main application and user interface.
- "document_reader.py" – Reads and extracts PDF text.
- "text_processor.py" – Processes and divides text into chunks.
- "vector_database/" – Stores FAISS index and chunk metadata.
- "requirements.txt" – Project dependencies.

Installation and Setup

1. Clone the repository:
   
   "git clone https://github.com/nazmeenk138-pixel/Document_Query_Assistant.git"

2. Open the project folder.

3. Install dependencies:
   
   "pip install -r requirements.txt"

4. Configure your Gemini API key securely.

5. Run the application:
   
   "streamlit run app.py"

Team Members and Contributions

Member 1: Fathimath

- Responsible for document upload and PDF reading.

Member 2: Sai Krishna Teza

- Responsible for AI integration and question answering.

Member 3: Rasmiya

- Responsible for user interface and design.

Member 4: Khan Nazmeen

- Responsible for testing, debugging and documentation.
- Worked on FAISS search integration and testing.

Conclusion

The AI-Based Document Query Assistant makes it easier to find information from PDF documents using AI and vector search technology. It combines document processing, FAISS retrieval and an interactive interface to provide a simple document question-answering solution.

GitHub Repository

https://github.com/nazmeenk138-pixel/Document_Query_Assistant
