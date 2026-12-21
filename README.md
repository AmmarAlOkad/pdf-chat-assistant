<div align="center">

![Banner](docs/images/banner.svg)

<h1>📄 PDF Chat Assistant</h1>

<p>
<img src="https://img.shields.io/badge/Gemma_4-Powered-FF6F00?style=for-the-badge&logo=google&logoColor=white"/>
<img src="https://img.shields.io/badge/Ollama-Local_LLM-000000?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/100%25-Private-28A745?style=for-the-badge"/>
</p>

<p>
<img src="https://img.shields.io/badge/Streamlit-Web_UI-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Click-CLI-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white"/>
<img src="https://img.shields.io/badge/pytest-Tests-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square"/>
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square"/>
<img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>

<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
</p>

**[Features](#-features) • [Quick Start](#-quick-start) • [CLI](#-cli-reference) • [Web UI](#-web-ui) • [Architecture](#-architecture) • [API](#-api-reference) • [FAQ](#-faq)**

<br/>

> Chat with your PDF documents using a local AI — ask questions, get contextual answers, and keep your data 100% private.

<br/>

🏠 Part of [90 Local LLM Projects](https://github.com/kennedyraju55/90-local-llm-projects)

</div>

---

## 🎯 Why This Project?

Working with PDFs shouldn't mean surrendering your data to the cloud. PDF Chat Assistant lets you
have natural-language conversations with your documents while everything stays on your machine.

| # | Problem | Solution |
|---|---------|----------|
| 1 | **Ctrl+F doesn't understand context** — keyword search fails when your question is conceptual | Semantic chunking + LLM reasoning finds answers even when exact words don't match |
| 2 | **Cloud AI services see your data** — uploading confidential PDFs to ChatGPT or similar services exposes sensitive content | Runs entirely on your local machine via Ollama — zero data leaves your network |
| 3 | **API costs add up fast** — token-based pricing makes heavy PDF analysis expensive | 100 % free after initial setup — no API keys, no subscriptions, no per-token billing |
| 4 | **No internet? No answers** — cloud tools are useless on air-gapped networks or during outages | Fully offline-capable once the model is pulled — works on planes, in secure labs, anywhere |
| 5 | **Lost in long documents** — scrolling through 200-page reports to find one detail wastes hours | Intelligent chunk retrieval surfaces the most relevant passages and synthesizes a direct answer |

---

## ✨ Features

![Features](docs/images/features.svg)

<table>
<tr>
<td width="50%" valign="top">

### 📑 Document Processing
- **Multi-PDF support** — load and query across multiple documents simultaneously with `--pdf`
- **Smart text extraction** — reliable text parsing from any standard PDF via `extract_text_from_pdf`
- **Configurable chunking** — tune `chunk_size` and `overlap` to match your document style

</td>
<td width="50%" valign="top">

### 🧠 Intelligent Q&A
- **Context-aware answers** — `find_relevant_chunks` retrieves the top-k most relevant passages
- **Conversation history** — follow-up questions use prior context for coherent multi-turn dialogue
- **Adjustable creativity** — set `temperature` from 0.0 (deterministic) to 1.0 (creative)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔒 Privacy & Security
- **100 % local** — powered by Ollama; no internet connection required after setup
- **No telemetry** — zero analytics, tracking, or phone-home behavior
- **Your hardware, your rules** — runs on CPU or GPU, on any machine you control

</td>
<td width="50%" valign="top">

### 🛠️ Developer Experience
- **Dual interface** — feature-rich CLI _and_ Streamlit Web UI for every workflow
- **Export chats** — save conversations to timestamped Markdown files with `--export`
- **Extensible config** — YAML-based configuration with CLI overrides via `--config`

</td>
</tr>
</table>

---

## 🚀 Quick Start

### Prerequisites

Before you begin, make sure the following tools are installed and working:

| Requirement | Minimum Version | Check Command |
|-------------|----------------|---------------|
| Python | 3.10+ | `python --version` |
| pip | 23.0+ | `pip --version` |
| Ollama | 0.1.0+ | `ollama --version` |
| Git | 2.30+ | `git --version` |

#### 1. Install Ollama

```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows — download the installer from https://ollama.com/download
```

#### 2. Pull the default model

```bash
ollama pull gemma4
```

#### 3. Verify the model is available

```bash
ollama list
# You should see "gemma4" in the output
```

> **💡 Tip:** You can use any Ollama-compatible model by changing the `model` field in
> `config.yaml` or passing it through the Web UI settings panel.

---

### Installation

```bash
# Clone the repository
git clone https://github.com/kennedyraju55/90-local-llm-projects.git
cd 90-local-llm-projects/01-pdf-chat-assistant

# Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate   # Linux / macOS
.venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt

# Or use the Makefile shortcut
make install
```

<details>
<summary><strong>📦 What gets installed?</strong></summary>

| Package | Purpose |
|---------|---------|
| `PyPDF2` | PDF text extraction |
| `ollama` | Local LLM communication |
| `click` | CLI framework |
| `streamlit` | Web UI |
| `pyyaml` | Configuration parsing |
| `pytest` | Testing framework |
| `rich` | Terminal formatting |

</details>

---

### 🎬 First Run

Drop a PDF into the project and fire up the CLI:

```bash
python -m pdf_chat_assistant --pdf docs/sample.pdf
```

You'll see output like this:

```
╭──────────────────────────────────────────────╮
│  📄 PDF Chat Assistant                       │
│  Model: gemma4 | Chunks: 12 | Temp: 0.7     │
╰──────────────────────────────────────────────╯

Extracting text from: docs/sample.pdf
✔ Extracted 24,831 characters
✔ Created 12 chunks (size=2000, overlap=200)

You: What is the main topic of this document?

🤖 Assistant:
The document primarily discusses sustainable energy
solutions for urban environments, focusing on solar panel
integration in residential buildings...

You: █
```


## 🐳 Docker Deployment

Run this project instantly with Docker — no local Python setup needed!

### Quick Start with Docker

```bash
# Clone and start
git clone https://github.com/kennedyraju55/pdf-chat-assistant.git
cd pdf-chat-assistant
docker compose up

# Access the web UI
open http://localhost:8501
```

### Docker Commands

| Command | Description |
|---------|-------------|
| `docker compose up` | Start app + Ollama |
| `docker compose up -d` | Start in background |
| `docker compose down` | Stop all services |
| `docker compose logs -f` | View live logs |
| `docker compose build --no-cache` | Rebuild from scratch |

### Architecture

```
┌─────────────────┐     ┌─────────────────┐
│   Streamlit UI  │────▶│   Ollama + LLM  │
│   Port 8501     │     │   Port 11434    │
└─────────────────┘     └─────────────────┘
```

> **Note:** First run will download the Gemma 4 model (~5GB). Subsequent starts are instant.

---


---


---

## ⚡ REST API

Every project includes a FastAPI REST API with auto-generated docs.

### Start the API Server

```bash
# Run directly
uvicorn src.pdf_chat.api:app --reload --port 8000

# Or with Docker
docker compose up
```

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/docs` | Interactive Swagger UI |
| `GET` | `/redoc` | ReDoc documentation |
| `POST` | `/analyze` | Main analysis endpoint |

### Example Request

```bash
curl -X POST http://localhost:8000/analyze \
  -H "Content-Type: application/json" \
  -d '{"text": "your input here"}'
```

> 📖 Visit `http://localhost:8000/docs` for the full interactive API documentation.

## 💻 CLI Reference

The CLI is the fastest way to interact with your PDFs from the terminal.

### Basic Usage

```bash
# Single PDF
python -m pdf_chat_assistant --pdf report.pdf

# Multiple PDFs
python -m pdf_chat_assistant --pdf report.pdf --pdf appendix.pdf --pdf summary.pdf

# Auto-export the chat session when you quit
python -m pdf_chat_assistant --pdf report.pdf --export

# Use a custom configuration file
python -m pdf_chat_assistant --pdf report.pdf --config my_config.yaml
```

### CLI Options

| Option | Short | Type | Default | Description |
|--------|-------|------|---------|-------------|
| `--pdf` | `-p` | `PATH` | _(required)_ | Path to a PDF file. Can be specified multiple times for multi-document queries. |
| `--export` | `-e` | `FLAG` | `False` | Automatically export the chat transcript to the configured `output_dir` on exit. |
| `--config` | `-c` | `PATH` | `config.yaml` | Path to a custom YAML configuration file. Overrides the default config. |
| `--help` | `-h` | `FLAG` | — | Show the help message and exit. |

### Interactive Commands

Once the chat session is running, these commands are available at the `You:` prompt:

| Command | Action |
|---------|--------|
| `quit` | End the session and exit. If `--export` was passed, the transcript is saved automatically. |
| `export` | Manually export the current conversation to a timestamped Markdown file in the `exports/` directory. |
| `clear` | Clear the conversation history and start fresh with the same loaded PDF(s). |
| _(any text)_ | Ask a question about your loaded document(s). The assistant will retrieve relevant chunks and respond. |

### Example Session

```bash
$ python -m pdf_chat_assistant --pdf financial_report_2024.pdf --export

╭──────────────────────────────────────────────╮
│  📄 PDF Chat Assistant                       │
│  Model: gemma4 | Chunks: 47 | Temp: 0.7     │
╰──────────────────────────────────────────────╯

Extracting text from: financial_report_2024.pdf
✔ Extracted 98,204 characters
✔ Created 47 chunks (size=2000, overlap=200)

You: What was the total revenue for Q3?

🤖 Assistant:
According to the financial report, total revenue for Q3 2024
was $4.2 billion, representing a 12% year-over-year increase
compared to Q3 2023's revenue of $3.75 billion.

You: How does that compare to Q2?

🤖 Assistant:
Q2 2024 revenue was $3.9 billion, so Q3 showed a sequential
increase of approximately 7.7%. The report attributes this
growth primarily to the expansion in the APAC region.

You: export
✔ Chat exported to: exports/chat_2024-01-15_14-32-07.md

You: quit
✔ Session ended. Transcript auto-exported to: exports/chat_2024-01-15_14-32-07.md
```

### Multi-PDF Workflow

```bash
# Load three related documents and query across all of them
python -m pdf_chat_assistant \
  --pdf contracts/vendor_a.pdf \
  --pdf contracts/vendor_b.pdf \
  --pdf contracts/vendor_c.pdf

You: Which vendor offers the longest warranty period?

🤖 Assistant:
Comparing the three contracts:
- Vendor A: 24-month warranty
- Vendor B: 36-month warranty (longest)
- Vendor C: 18-month warranty

Vendor B offers the longest warranty period at 36 months,
which also includes on-site support for the first 12 months.
```

---

## 🌐 Web UI

The Streamlit-based Web UI provides a visual, browser-based experience with the same
capabilities as the CLI.

### Launch

```bash
streamlit run app.py
```

The app opens at `http://localhost:8501` by default.

### Web UI Features

- **📁 File uploader** — drag-and-drop or browse for PDF files in the sidebar
- **⚡ Real-time chunk extraction** — watch as your PDF is parsed and chunked live
- **💬 Chat interface** — type questions and receive streamed answers
- **📜 Chat history** — full scrollable conversation log with user/assistant message bubbles
- **📥 Export button** — download the entire chat as a Markdown file with one click

### Sidebar Settings

The sidebar exposes key configuration options so you can tune behavior without editing YAML:

| Setting | Type | Default | Range / Options |
|---------|------|---------|-----------------|
| **Model** | Dropdown | `gemma4` | Any model available in your local Ollama instance |
| **Temperature** | Slider | `0.7` | `0.0` – `1.0` |
| **Chunk Size** | Number input | `2000` | `500` – `10000` |
| **Top K** | Number input | `3` | `1` – `10` |

### Web UI Walkthrough

1. **Upload** — Click "Browse files" or drag a PDF into the sidebar uploader
2. **Wait for processing** — The status bar shows extraction and chunking progress
3. **Ask** — Type your question into the chat input at the bottom of the page
4. **Review** — The assistant's answer appears with the relevant context highlighted
5. **Export** — Click the "Export Chat" button in the sidebar to download the transcript
6. **Adjust** — Change model, temperature, or chunking settings in the sidebar and ask again

---

## 🏗️ Architecture

![Architecture](docs/images/architecture.svg)

### How It Works

The PDF Chat Assistant follows a **Retrieval-Augmented Generation (RAG)** pipeline:

```
┌─────────┐    ┌──────────────┐    ┌────────────┐    ┌──────────┐
│  PDF(s)  │───▶│ Text Extract │───▶│  Chunking  │───▶│  Chunks  │
└─────────┘    └──────────────┘    └────────────┘    └────┬─────┘
                                                          │
┌─────────┐    ┌──────────────┐    ┌────────────┐    ┌────▼─────┐
│  Answer  │◀──│   LLM Call   │◀──│  Context   │◀──│ Retrieve │
└─────────┘    └──────────────┘    └────────────┘    └──────────┘
                                                          ▲
                                                     ┌────┴─────┐
                                                     │ Question │
                                                     └──────────┘
```

#### Step-by-Step

| Step | Function | Description |
|------|----------|-------------|
| 1. **PDF Loading** | `extract_text_from_pdf(pdf_path)` | Reads the PDF file and extracts raw text from every page using PyPDF2. |
| 2. **Multi-PDF Loading** | `extract_text_from_multiple_pdfs(pdf_paths)` | Iterates over a list of PDF paths and concatenates extracted text from all documents. |
| 3. **Text Chunking** | `chunk_text(text, chunk_size=2000, overlap=200)` | Splits the full text into overlapping segments. Overlap ensures context isn't lost at chunk boundaries. |
| 4. **Question Input** | CLI prompt or Web UI input | The user types a natural-language question about the document(s). |
| 5. **Chunk Retrieval** | `find_relevant_chunks(question, chunks, top_k=3)` | Scores each chunk against the question and returns the `top_k` most relevant passages. |
| 6. **LLM Generation** | `ask_question(question, context_chunks, history, model, temperature)` | Sends the question, retrieved context, and conversation history to the local Ollama model. |
| 7. **Answer Display** | CLI / Streamlit | The generated answer is displayed to the user and appended to the conversation history. |

