# 🔬 NexusAI — Multi-Agent AI Research System

> **Four specialized AI agents collaborate — searching, scraping, writing, and critiquing — to deliver a polished research report on any topic.**

Built with **LangChain**, **Mistral AI**, **Tavily**, and **Streamlit**.

---

## 📌 Overview

NexusAI is a multi-agent pipeline that automates the entire research workflow. You provide a topic; the system autonomously:

1. **Searches** the web for recent, reliable information
2. **Scrapes** the most relevant source for deeper content
3. **Writes** a structured, professional research report
4. **Critiques** the report and provides a quality score with actionable feedback

The result is a downloadable Markdown report, all from a single prompt.

---

## 🏗️ Architecture

```
User Input (Topic)
       │
       ▼
┌─────────────────┐
│  Search Agent   │  ← Tavily API · finds top 5 web results
└────────┬────────┘
         │ titles, URLs, snippets
         ▼
┌─────────────────┐
│  Reader Agent   │  ← BeautifulSoup · scrapes the best URL
└────────┬────────┘
         │ extracted page content
         ▼
┌─────────────────┐
│  Writer Chain   │  ← LangChain · drafts a structured report
└────────┬────────┘
         │ Introduction · Key Findings · Conclusion · Sources
         ▼
┌─────────────────┐
│  Critic Chain   │  ← LangChain · scores & reviews the report
└────────┬────────┘
         │ Score / Strengths / Areas to Improve / Verdict
         ▼
  Final Report + Feedback (downloadable .md)
```

---

## ✨ Features

- **4-step agentic pipeline** — search → scrape → write → critique, fully automated
- **Real-time web search** via Tavily (up-to-date information, not static knowledge)
- **Deep content extraction** — goes beyond search snippets by scraping the best source
- **Structured reports** — Introduction, Key Findings (3+ points), Conclusion, Sources
- **AI critic** — every report is automatically reviewed and scored out of 10
- **Streamlit UI** — live pipeline progress tracking with a polished dark-theme interface
- **CLI mode** — run `pipeline.py` directly from the terminal without the UI
- **Downloadable output** — export the final report as a `.md` file

---

## 🗂️ Project Structure

```
MultiAgent_AI_Research_System/
├── app.py            # Streamlit web UI (NexusAI frontend)
├── pipeline.py       # CLI entry point — run the pipeline from the terminal
├── agents.py         # Agent & chain definitions (Search, Reader, Writer, Critic)
├── tools.py          # LangChain tools: web_search (Tavily) & scrape_url (BS4)
├── requirements.txt  # All Python dependencies
└── .gitignore
```

### File Responsibilities

| File | Purpose |
|------|---------|
| `tools.py` | Defines `web_search` (Tavily, top 5 results) and `scrape_url` (BeautifulSoup, 3000 chars) as LangChain `@tool` functions |
| `agents.py` | Builds the Search Agent, Reader Agent, Writer Chain (`ChatPromptTemplate → Mistral → StrOutputParser`), and Critic Chain |
| `pipeline.py` | Orchestrates all four steps sequentially; prints results to the console; also the `__main__` CLI entry point |
| `app.py` | Streamlit frontend — renders the hero UI, live pipeline step cards, result panels, and the download button |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- A **Mistral AI** API key → [console.mistral.ai](https://console.mistral.ai)
- A **Tavily** API key → [app.tavily.com](https://app.tavily.com)

### 1. Clone the repository

```bash
git clone https://github.com/Abhijeetkhade11/MultiAgent_AI_Research_System.git
cd MultiAgent_AI_Research_System
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
MISTRAL_API_KEY=your_mistral_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

---

## ▶️ Running the App

### Option A — Streamlit Web UI (recommended)

```bash
streamlit run app.py
```

Open your browser at `http://localhost:8501`, enter a research topic, and click **⚡ Run Research Pipeline**.

### Option B — CLI / Terminal

```bash
python pipeline.py
```

You'll be prompted to enter a topic. The pipeline runs and prints all four stages to the console.

---

## 🧩 How Each Agent Works

### 🔍 Search Agent
Uses the `web_search` tool (backed by Tavily) to retrieve the top 5 recent web results for a topic. Returns raw titles, URLs, and content snippets without summarizing — preserving full fidelity for downstream agents.

### 📄 Reader Agent
Receives the search results, selects the most relevant URL, and calls the `scrape_url` tool. BeautifulSoup strips scripts, styles, nav, and footer elements before returning up to 3,000 characters of clean page text.

### ✍️ Writer Chain
A `ChatPromptTemplate → ChatMistralAI → StrOutputParser` chain that receives the combined search + scraped content and produces a structured report with:
- **Introduction**
- **Key Findings** (minimum 3 well-explained points)
- **Conclusion**
- **Sources** (all URLs found in the research)

### 🧐 Critic Chain
A second LangChain chain that evaluates the generated report and responds in a strict format:
```
Score: X/10
Strengths:
  - ...
Areas to Improve:
  - ...
One line verdict: ...
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| LLM | Mistral AI (`mistral-small-2603`) via `langchain-mistralai` |
| Agent Framework | LangChain (`create_agent`, `ChatPromptTemplate`, `StrOutputParser`) |
| Web Search | Tavily Python client |
| Web Scraping | `requests` + `BeautifulSoup4` |
| UI | Streamlit |
| Environment | `python-dotenv` |
| Utilities | `rich`, `pydantic`, `tenacity`, `tiktoken` |

---

## 📦 Dependencies

```
langchain>=0.2.0
langchain-core>=0.2.0
langchain-community>=0.2.0
langchain-mistralai>=0.1.0
mistralai>=1.0.0
tavily-python>=0.3.0
beautifulsoup4>=4.12.0
requests>=2.31.0
streamlit>=1.20.0
python-dotenv>=1.0.0
rich>=13.7.0
pydantic>=2.5.0
tiktoken>=0.6.0
```

See `requirements.txt` for the full pinned list.

---

## 📸 UI Preview

The Streamlit interface features:
- A dark-themed hero banner with the **NexusAI** branding
- A split layout — topic input on the left, live pipeline step cards on the right
- Step cards that transition: `WAITING → ● RUNNING → ✓ DONE`
- Collapsible raw output panels for Search and Reader results
- A full rendered Markdown report panel with a **⬇ Download Report (.md)** button
- A Critic Feedback panel with the score and review

---

## 👤 Author

**Abhijeet Khade**
GitHub: [@Abhijeetkhade11](https://github.com/Abhijeetkhade11)

---

## 📄 License

This project is open source. Feel free to fork, extend, and build on it.