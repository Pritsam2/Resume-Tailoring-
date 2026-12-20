# 📄 Resume Tailoring App

An AI-powered tool to tailor your resume for specific job descriptions using Gradio, Python, and web scraping.

## 🚀 Features

- Upload a resume in PDF format
- Paste or scrape a job description from a URL
- Tailor resume suggestions using AI
- Simple, interactive web interface built with Gradio

## 🛠️ Tech Stack

- 🐍 Python
- 🤖 OpenAI API (GPT-4o-mini) – resume tailoring
- 🧾 PyMuPDF (`fitz`) – PDF parsing
- 🌐 BeautifulSoup / Requests – Web scraping
- 🖼️ Gradio – Web UI

## 📦 Installation

```bash
git clone https://github.com/Pritsam2/Resume-Tailoring-.git
cd Resume-Tailoring-
pip install openai python-dotenv gradio requests beautifulsoup4 pymupdf python-docx
```

Add your OpenAI API key to a `.env` file as `OPENAI_API_KEY=...`, then open `Chat_api_claude.ipynb` and run the cells to launch the Gradio app.
