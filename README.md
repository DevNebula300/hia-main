# HIA – Health Insights Agent

**Your Personal Health Insights Agent** — Discover a Healthier You with AI.

HIA is a Streamlit web app that lets you upload health report PDFs (e.g. blood work), get AI-powered analysis and insights, and ask follow-up questions in a chat. It uses Supabase for auth and storage, and Groq for fast LLM responses.

---

## Features

- **PDF report analysis** — Upload a health report PDF (up to 20MB, 50 pages) or use a sample report
- **AI insights** — Get structured analysis and recommendations powered by Groq
- **Follow-up chat** — Ask questions about your report in natural language
- **User accounts** — Sign up / sign in with Supabase Auth; sessions and messages are stored
- **Rate limiting** — Daily analysis limit (configurable) to manage usage
- **Session management** — Multiple analysis sessions per user with chat history

---

## Tech Stack

| Layer        | Technology |
|-------------|------------|
| Frontend/UI | Streamlit  |
| Auth & DB   | Supabase (GoTrue + Postgres) |
| AI/LLM      | Groq       |
| PDF parsing | pdfplumber |
| RAG/embeddings | LangChain, FAISS, sentence-transformers |

---

## Prerequisites

- **Python 3.8+** (3.11 recommended)
- **Supabase** project ([supabase.com](https://supabase.com))
- **Groq** API key ([console.groq.com](https://console.groq.com))
- Optional: **Python-magic** (Linux/mac) or **python-magic-bin** (Windows) for file type checks

---

## Quick Start

### 1. Clone and install

```bash
git clone https://github.com/harshhh28/hia.git
cd hia
pip install -r requirements.txt
```

### 2. Configure secrets

Create `.streamlit/secrets.toml` (and add it to `.gitignore` so it is never committed):

```toml
SUPABASE_URL = "https://your-project.supabase.co"
SUPABASE_KEY = "your-supabase-anon-key"
GROQ_API_KEY = "your-groq-api-key"
```

- **SUPABASE_URL** / **SUPABASE_KEY**: from your Supabase project → Settings → API  
- **GROQ_API_KEY**: from [Groq Console](https://console.groq.com) → API Keys  

### 3. Set up the database

Run the SQL in `public/db/script.sql` in your Supabase SQL Editor to create `users`, `chat_sessions`, and `chat_messages` (and indexes). Adjust table/schema names if your project uses a different structure.

### 4. Run the app

```bash
streamlit run src/main.py
```

Open the URL shown (default: `http://localhost:8501`).

---

## Configuration

| Variable | Description |
|----------|-------------|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_KEY` | Supabase anon/public key |
| `GROQ_API_KEY` | Groq API key for LLM calls |

App behavior (in `src/config/app_config.py`):

- `MAX_UPLOAD_SIZE_MB` — Max PDF size (default: 20 MB)
- `MAX_PDF_PAGES` — Max pages to process (default: 50)
- `SESSION_TIMEOUT_MINUTES` — Session timeout
- `ANALYSIS_DAILY_LIMIT` — Max analyses per user per day (default: 15)

---

## Project Structure

```
hia/
├── src/
│   ├── main.py              # Streamlit entry point
│   ├── auth/                # Session + Supabase auth
│   ├── agents/              # Analysis + chat agents, model manager
│   ├── components/          # UI: sidebar, header, footer, auth, analysis form
│   ├── config/              # App config, prompts, sample data
│   ├── services/            # AI/chat service
│   └── utils/               # PDF extraction, validators
├── public/db/
│   └── script.sql           # DB schema (users, sessions, messages)
├── .streamlit/
│   └── config.toml          # Streamlit server config
├── .devcontainer/           # Dev container (e.g. Codespaces)
├── requirements.txt
└── README.md
```

---

## Development

- **Dev container**: Use the `.devcontainer` setup (e.g. GitHub Codespaces); it installs dependencies and runs `streamlit run src/main.py` with port 8501 forwarded.
- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, workflow, and coding standards.
- **Code of conduct**: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- **Security**: [SECURITY.md](SECURITY.md)

---

## License

See [LICENSE](LICENSE).
