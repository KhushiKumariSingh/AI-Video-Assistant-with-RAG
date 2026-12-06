
# 🎥 AI Video Assistant – Meeting Intelligence System

AI Video Assistant is an AI-powered application built using **Python, Streamlit, and Retrieval-Augmented Generation (RAG)** that transforms video, audio, and PDF content into structured, searchable information. It processes YouTube videos, local media files, and PDF documents, generates transcripts and summaries, extracts important insights, and enables users to interact with the content through an intelligent question-answering system.

## ✨ Features

- **Audio Processing:** Processes audio from YouTube videos and local media files.
- **PDF Processing:** Extracts and processes information from PDF documents.
- **Speech-to-Text Transcription:** Converts audio into text using an automated transcription pipeline.
- **Multi-language Support:** Supports English and Hinglish transcription.
- **Automatic Title Generation:** Generates meaningful titles based on video or meeting content.
- **AI Summarisation:** Generates concise summaries from lengthy transcripts and documents.
- **Action Item Extraction:** Identifies important tasks and follow-up activities.
- **Key Decision Extraction:** Extracts significant decisions discussed during meetings.
- **Open Question Extraction:** Identifies unresolved questions and discussion points.
- **RAG-based Question Answering:** Allows users to ask context-aware questions about processed content.
- **Semantic Search:** Retrieves relevant information using vector embeddings and similarity search.
- **Interactive Streamlit Interface:** Provides a dashboard with processing status, summaries, transcripts, and an interactive chat interface.

## 🏗️ System Architecture

The application follows an AI-powered processing pipeline:

1. **Input:** User provides a YouTube URL, local video/audio file, or PDF document.
2. **Audio Processing:** Extracts and prepares audio for transcription.
3. **Transcription:** Converts audio into text.
4. **Document Processing:** Extracts and prepares text from PDF documents.
5. **Title Generation:** Generates a suitable title from the extracted content.
6. **Summarisation:** Produces a structured summary.
7. **Information Extraction:** Extracts action items, key decisions, and open questions where applicable.
8. **RAG Engine:** Creates a retrieval-based question-answering system using processed content.
9. **Interactive Chat:** Users can ask questions and receive context-aware answers.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Frontend:** Streamlit
- **AI/LLM:** Groq / Mistral (as configured in the project)
- **Speech Processing:** Whisper / Sarvam AI (as configured)
- **RAG:** Retrieval-Augmented Generation
- **Embeddings:** Sentence Transformers
- **Vector Database:** ChromaDB
- **PDF Processing:** PDF text extraction libraries
- **Audio Processing:** FFmpeg and audio processing libraries
- **Environment Management:** Python dotenv
- **Data Processing:** Pandas
- **Version Control:** Git and GitHub

## 📂 Project Structure

```text
AI-Video-Assistant-with-RAG/
│
├── core/
│   ├── extractor.py
│   ├── rag_engine.py
│   ├── summarizer.py
│   ├── transcriber.py
│   └── vector_store.py
│
├── utils/
│   └── audio_processor.py
│
├── downloads/
│   └── Downloaded video/audio files
│
├── vector_db/
│   └── Vector database storage
│
├── app.py
├── main.py
├── requirements.txt
├── README.md
├── test.py
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/KhushiKumariSingh/AI-Video-Assistant-with-RAG.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Video-Assistant-with-RAG
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory and add the API keys required by your project.

```env
GROQ_API_KEY=your_groq_api_key
SARVAM_API_KEY=your_sarvam_api_key
```

Use the actual environment variable names referenced in your project files.

**Important:** Never upload your `.env` file or actual API keys to GitHub.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🚀 How to Use

1. Launch the Streamlit application.
2. Enter a YouTube video URL or provide a local video/audio file path.
3. Upload a PDF document when using the document-processing functionality.
4. Select the preferred transcription language (English or Hinglish) for audio/video input.
5. Click the **Analyse** button to start processing.
6. Wait for the processing pipeline to complete.
7. View the generated title, summary, and extracted content.
8. Explore the full transcript, action items, key decisions, and open questions where applicable.
9. Use the RAG chat interface to ask questions about the processed content.

## 💡 Use Cases

- Meeting transcription and documentation
- Online lecture summarisation
- Educational video analysis
- PDF document understanding and summarisation
- Extracting tasks and decisions from discussions
- Searching information within long videos and documents
- Asking questions about recorded meetings
- Context-aware question answering from PDF documents

## 🎯 Project Objective

The objective of this project is to simplify the process of understanding lengthy video, audio, and PDF content by combining speech recognition, document processing, natural language processing, information extraction, vector embeddings, semantic search, and Retrieval-Augmented Generation into a single interactive application.

## 👩‍💻 Author

Khushi Kumari Singh

- GitHub: [KhushiKumariSingh](https://github.com/KhushiKumariSingh)
- LinkedIn: [Khushi Kumari Singh](https://www.linkedin.com/in/khushi-kumari-singh-7252a7322/)

