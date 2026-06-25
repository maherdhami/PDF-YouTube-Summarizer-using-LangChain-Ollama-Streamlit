# PDF-YouTube-Summarizer-using-LangChain-Ollama-Streamlit
A Streamlit-based AI summarization app that summarizes PDF documents and YouTube videos using LangChain document loaders and the Ollama Llama 3 model.

```markdown
# 📄 PDF & YouTube Summarizer using LangChain + Ollama + Streamlit

An AI-powered summarization application built with **Streamlit**, **LangChain**, and **Ollama**. The application can summarize both **PDF documents** and **YouTube videos** using LangChain document loaders and the **Llama 3** language model running locally with Ollama.

---

## 🚀 Features

- 📄 Upload and summarize PDF documents
- 🎥 Summarize YouTube videos using their transcripts
- 🤖 Uses Llama 3 via Ollama
- 🔗 Built with LangChain Expression Language (LCEL)
- 🎨 Simple Streamlit interface
- ⚡ Runs completely locally (except YouTube transcript retrieval)

---

## 🛠️ Technologies Used

- Python
- Streamlit
- LangChain
- Ollama
- Llama 3
- PyPDFLoader
- YoutubeLoader

---

## 📂 Project Structure

```

.
├── app.py
├── requirements.txt
└── README.md

````

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/pdf-youtube-summarizer.git
````

```bash
cd pdf-youtube-summarizer
```

---

### 2. Create a virtual environment (Optional)

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Install Ollama

Download Ollama from

https://ollama.com

---

### 5. Pull the Llama 3 model

```bash
ollama pull llama3:8b
```

---

### 6. Start Ollama

```bash
ollama serve
```

---

### 7. Run the Streamlit application

```bash
streamlit run app.py
```

---

## 📋 Requirements

```
streamlit
langchain
langchain-community
langchain-core
langchain-ollama
pypdf
youtube-transcript-api
```

---

## 🧠 How It Works

1. Upload a PDF file or provide a YouTube URL.
2. LangChain loads the content.
3. The text is combined into a single context.
4. A prompt template asks the Llama 3 model to summarize the content.
5. The generated summary is displayed in the Streamlit app.

---

## 📸 Demo

Upload a PDF or paste a YouTube video URL and click **Summarize**.

Example:

* PDF → Research Paper
* PDF → Notes
* PDF → E-book
* YouTube → Educational Video
* YouTube → Lecture
* YouTube → Tutorial

---

## 📖 Future Improvements

* Support DOCX files
* Support web page summarization
* Chunk large documents
* Map Reduce summarization
* Stuff Document Chain
* RAG integration
* Download summary as PDF
* Chat with uploaded documents
* Multi-language summaries

---

## 👨‍💻 Author

Maher Dhami

---

## ⭐ If you like this project

Give this repository a ⭐ on GitHub.

```
```
