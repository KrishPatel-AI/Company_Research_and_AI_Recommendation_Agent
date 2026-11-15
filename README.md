# AI-Powered Research & Recommendation Agent

An enterprise intelligence platform that leverages Google Gemini 2.5 Pro with real-time Google Search grounding to perform corporate research, analyze operational bottlenecks, discover high-impact artificial intelligence opportunities, generate personalized executive pitches, and export publication-ready reports in Markdown, PDF, and JSON formats.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Proposed Solution](#proposed-solution)
- [Key Features](#key-features)
- [How It Works (Step-by-Step)](#how-it-works-step-by-step)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Technical Implementation](#technical-implementation)
  - [1. Research Agent & Prompt Engineering (`agent.py`)](#1-research-agent--prompt-engineering-agentpy)
  - [2. Model Fallback and Resilience Engine](#2-model-fallback-and-resilience-engine)
  - [3. Section Parsing and Extraction Algorithm (`app.py`)](#3-section-parsing-and-extraction-algorithm-apppy)
  - [4. Publication-Grade PDF Generation (`pdf_generator.py`)](#4-publication-grade-pdf-generation-pdf_generatorpy)
  - [5. Structured Data Serialization](#5-structured-data-serialization)
- [Installation & Setup](#installation--setup)
  - [Prerequisites](#prerequisites)
  - [Local Setup](#local-setup)
- [Environment Configuration](#environment-configuration)
- [How to Run](#how-to-run)
  - [Standard Local Execution](#standard-local-execution)
  - [VS Code Dev Container Execution](#vs-code-dev-container-execution)
- [Usage Instructions](#usage-instructions)
- [Example Input and Output](#example-input-and-output)
  - [Sample Input](#sample-input)
  - [Report Structure](#report-structure)
  - [Competitor Matrix Structure](#competitor-matrix-structure)
  - [JSON Export Schema](#json-export-schema)
- [API Documentation](#api-documentation)
  - [External APIs](#external-apis)
  - [Internal Module Interfaces](#internal-module-interfaces)
- [Database & Data Management](#database--data-management)
- [Testing & Verification](#testing--verification)
  - [Static Code Audit](#static-code-audit)
  - [Component Execution Verification](#component-execution-verification)
- [Actual Project Metrics](#actual-project-metrics)
- [Current Implementation Status](#current-implementation-status)
- [Limitations & Known Issues](#limitations--known-issues)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Project Overview

The **AI-Powered Research & Recommendation Agent** is a full-stack Python application designed to assist enterprise sales teams, management consultants, and technology strategists in conducting deep corporate reconnaissance. 

Given only a company name (e.g., *NVIDIA*, *Adani Realty*, *Prestige Group*), the agent queries Google Gemini models integrated with live Google Search grounding. It synthesizes publicly available market intelligence, operational profiles, financial signals, and strategic roadmaps into an organized, five-part assessment dossier. The application also provides an on-demand competitor comparison matrix and enables users to export reports into three industry-standard formats: raw Markdown, formatted A4 PDF, and structured JSON.

---

## Problem Statement

Preparing high-quality business proposals and AI transformation roadmaps presents several persistent hurdles:

1. **Labor-Intensive Desk Research**: Analyzing a target enterprise requires manually reviewing corporate filings, press releases, leadership interviews, and competitive landscapes across fragmented web sources.
2. **Information Staleness**: Static language models often hallucinate or rely on outdated training cutoffs, rendering proposals inaccurate regarding recent leadership changes, product launches, or acquisitions.
3. **Generic Recommendations**: Standard AI prompts generate vague recommendations (e.g., *"implement chatbots"*) rather than grounded, domain-specific architectures tailored to the target enterprise's unique business model.
4. **Format Fragmentation**: Converting raw unstructured findings into clean presentation documents, executive one-pagers, and machine-readable data usually requires manual reformatting across disparate software tools.

---

## Proposed Solution

This project solves these challenges through an automated, end-to-end intelligence pipeline:

- **Live Search Grounding**: Leverages Google Search tool bindings directly inside Gemini 2.5 Pro to fetch live, verifiable corporate information.
- **Strict Structural Enforcement**: Enforces a five-section schema via system prompting and programmatic regex post-processing, eliminating conversational filler and standardizing dossier delivery.
- **Dual-Model Fallback Architecture**: Guarantees reliability by falling back from `gemini-2.5-pro` to `gemini-2.5-flash` with rate-limit backoff on HTTP 429 (`RESOURCE_EXHAUSTED`) events.
- **Domain-Specific AI Opportunities**: Explicitly guides the model to produce customized AI/ML architectures across five enterprise pillars: Sales & Lead Generation, Customer Experience, Operations, Analytics, and Document Processing.
- **On-Demand Competitor Matrix**: Provides a targeted 6-factor comparison matrix against 3–4 direct market rivals without incurring unnecessary API overhead upfront.
- **Direct Multi-Format Export**: Generates raw Markdown (`.md`), structured JSON (`.json`), and custom-styled A4 PDF documents (`.pdf`) directly from memory.

---

## Key Features

- **Live Web Intelligence**: Real-time factual grounding via Google Search integration (`tools=[{"google_search": {}}]`).
- **Resilient Model Switching**: Automatic failover from `gemini-2.5-pro` to `gemini-2.5-flash` upon API rate exhaustion, with built-in sleep delays.
- **Interactive Multi-Tab Dashboard**: Clean Streamlit layout separating the intelligence dossier into modular, focused tabs:
  1. *Company Overview*
  2. *Key Business Information*
  3. *Business Challenges*
  4. *Company-Specific AI Opportunities*
  5. *Personalized CEO Pitch*
  6. *Competitor Snapshot* (On-demand)
- **Executive Pitch Card View**: Custom CSS/HTML dark-gradient container styled specifically for C-level presentation readability.
- **On-Demand Competitor Benchmarking**: Generates a 6-row comparison table benchmarking Founded Year, Revenue Range, Key Markets, Primary Strength, Biggest Weakness, and AI Adoption Level, followed by key differentiator insights.
- **In-Memory Cache**: Caches competitor snapshots in `st.session_state` to prevent duplicate API queries while offering an instant refresh option.
- **Three-Way Export Engine**:
  - **Markdown (.md)**: Unaltered full text for documentation and note-taking systems.
  - **PDF (.pdf)**: Publication-grade A4 document compiled via ReportLab Platypus featuring custom typography, table grids, headers, and colored dividers.
  - **JSON (.json)**: Machine-readable data structure containing section-by-section text and line count metrics.
- **Session History Tracker**: Preserves an active session log of researched companies accessible from the sidebar.
- **Containerized Development**: Ships with a ready-to-run `.devcontainer/devcontainer.json` configuration for VS Code and GitHub Codespaces.

---

## How It Works (Step-by-Step)

```
[ User Input: Company Name ]
             │
             ▼
[ Streamlit Web Application (app.py) ]
             │
             ▼
[ Agent Core (agent.py) ]
      ├── Reads GEMINI_API_KEY from environment
      ├── Builds system prompt with strict H1 formatting constraints
      └── Executes genai.Client with Google Search Grounding
             │
     ┌───────┴──────────────────────────────┐
     │ Try Primary: gemini-2.5-pro          │
     │ On Quota Error: sleep 5s             │
     │ Fallback: gemini-2.5-flash           │
     └───────┬──────────────────────────────┘
             │
             ▼
[ Raw Markdown Generated ]
             │
             ▼
[ Regex Section Parser (parse_sections) ]
      ├── Strips any greeting or preamble text
      ├── Slices text between canonical H1 headers
      └── Normalizes titles to standard section keys
             │
             ▼
[ Streamlit Presentation Layer ]
      ├── Populates 5 intelligence tabs
      ├── Renders styled CEO Pitch card
      ├── Offers On-Demand Competitor Analysis tab
      └── Tracks session history in sidebar
             │
             ▼
[ Export Layer ]
      ├── Raw Markdown (.md)
      ├── ReportLab Platypus PDF (.pdf)
      └── Serialized JSON (.json)
```

1. **Query Submission**: The user enters a company name into the Streamlit web form and triggers execution.
2. **Agent Dispatch**: `app.py` passes the sanitized company name to `generate_company_report()` in `agent.py`.
3. **Grounding & Generation**: The agent communicates with the Google GenAI API, requesting `gemini-2.5-pro` with live Google Search grounding at temperature `0.2`.
4. **Error Handling**: If a `RESOURCE_EXHAUSTED` error is detected, the agent pauses for 5 seconds and retries the prompt against `gemini-2.5-flash`.
5. **Dossier Slicing**: Upon receiving the markdown response, `parse_sections()` uses regular expressions to discard any text preceding the first H1 header and segments the content into five canonical dictionaries.
6. **UI Rendering**: Streamlit renders the structured content into individual tabs and stores the assessment in `st.session_state.history`.
7. **Competitor Analysis**: When selected, the "Competitor Snapshot" tab queries `generate_competitor_snapshot()` on demand, storing the result in `st.session_state.competitor_cache`.
8. **Document Generation**: When requested by the user, `create_pdf()` converts the markdown into a formatted A4 PDF buffer using ReportLab, while `report_to_json()` generates an annotated JSON payload.

---

## System Architecture

The following diagram illustrates the interaction between system components, session state, external Google services, and the output rendering pipeline:

```mermaid
flowchart TD
    subgraph Client ["Client Browser"]
        UI["Streamlit Web UI (Port 8501)"]
        Sidebar["Sidebar History & Controls"]
    end

    subgraph AppServer ["Application Backend (app.py)"]
        State["Streamlit Session State\n- history\n- competitor_cache"]
        Parser["Regex Section Parser\nparse_sections()"]
        JSONExport["JSON Serializer\nreport_to_json()"]
    end

    subgraph AgentModule ["Intelligence Agent (agent.py)"]
        GenReport["generate_company_report()"]
        GenComp["generate_competitor_snapshot()"]
        Failover{"Try Model:\ngemini-2.5-pro\nCatch RESOURCE_EXHAUSTED\nFallback: gemini-2.5-flash"}
    end

    subgraph ExternalServices ["External Google GenAI Services"]
        GeminiPro["Gemini 2.5 Pro"]
        GeminiFlash["Gemini 2.5 Flash"]
        SearchGrounding["Google Search Tool"]
    end

    subgraph DocumentEngine ["PDF Generator (pdf_generator.py)"]
        Tokenizer["Markdown Line Tokenizer"]
        TableParser["_parse_table()"]
        XMLSanitizer["_safe() XML Escaper"]
        ReportLab["ReportLab SimpleDocTemplate (A4)"]
    end

    subgraph DownloadOutputs ["Export Deliverables"]
        MDFile["Markdown (.md)"]
        PDFFile["Styled PDF (.pdf)"]
        JSONFile["Structured JSON (.json)"]
    end

    UI -->|Submit Company Name| GenReport
    Sidebar -->|Clear History| State
    GenReport --> Failover
    GenComp --> Failover
    Failover -->|SDK Client Call| GeminiPro
    Failover -.->|Fallback on 429| GeminiFlash
    GeminiPro <--> SearchGrounding
    GeminiFlash <--> SearchGrounding

    Failover -->|Raw Markdown| Parser
    Parser -->|Structured Sections| State
    State -->|Render Tabs & CEO Card| UI

    UI -->|Click Competitor Tab| GenComp
    GenComp -->|Markdown Table| State

    UI -->|Export Markdown| MDFile
    UI -->|Export JSON| JSONExport --> JSONFile
    UI -->|Export PDF| Tokenizer
    Tokenizer --> TableParser
    Tokenizer --> XMLSanitizer
    TableParser --> ReportLab
    XMLSanitizer --> ReportLab
    ReportLab -->|BytesIO Buffer| PDFFile
```

---

## Technology Stack

| Component / Layer | Technology | Version | Purpose in Project |
| :--- | :--- | :--- | :--- |
| **Language** | Python | `3.11` / `3.14` | Core runtime language across the application |
| **Frontend Framework** | Streamlit | `1.58.0` | Web UI, responsive form inputs, tab routing, and session state |
| **GenAI SDK** | `google-genai` | `2.7.0` | Official Google GenAI SDK interfacing with Gemini models |
| **Primary LLM** | Gemini 2.5 Pro | `gemini-2.5-pro` | Deep reasoning and comprehensive intelligence report synthesis |
| **Fallback LLM** | Gemini 2.5 Flash | `gemini-2.5-flash` | High-speed, rate-limit fallback generation |
| **Live Grounding** | Google Search Tool | Native SDK Binding | Real-time web retrieval to eliminate hallucination |
| **PDF Engine** | ReportLab | `4.5.1` | Programmatic A4 document generation using Platypus flowables |
| **Configuration** | `python-dotenv` | `1.2.2` | Loading environment variables from local `.env` files |
| **Dev Environment** | VS Code Dev Container | `python:1-3.11-bookworm` | Standardized Debian-based development container configuration |
| **Package Dependency** | `markdown` | Listed in requirements | Declared in `requirements.txt` (see [Known Issues](#limitations--known-issues)) |

---

## Project Structure

```
AI_Powered_Research_and_Recommendation_Agent/
├── .devcontainer/
│   └── devcontainer.json       # Dev container configuration for VS Code & Codespaces
├── .idea/                      # IntelliJ / PyCharm workspace metadata (untracked)
├── .streamlit/
│   └── secrets.toml            # Optional Streamlit secrets store (git-ignored)
├── __pycache__/                # Cached Python bytecode (.pyc)
├── .env                        # Local environment variables containing GEMINI_API_KEY (git-ignored)
├── .gitignore                  # Git exclusions for secrets, virtualenvs, and temporary files
├── agent.py                    # Intelligence agent: prompt definitions, Gemini API client, search tool, fallback
├── app.py                      # Main Streamlit web application: UI layout, tabs, parsing, state, exports
├── pdf_generator.py            # ReportLab PDF compilation engine: table parsing, styling, flowable generation
├── requirements.txt            # Python package dependencies
└── README.md                   # Comprehensive project documentation
```

### Detailed File Responsibilities

- **`agent.py`** (170 lines): Contains core LLM interaction logic. Defines `generate_company_report()` and `generate_competitor_snapshot()`. Implements the system prompt, model parameters (`temperature=0.2` and `0.1`), Google Search tool grounding, and the dual-model retry mechanism.
- **`app.py`** (299 lines): The Streamlit presentation layer. Initializes environment variables, manages session states (`history`, `competitor_cache`), defines regex section parsing via `parse_sections()`, renders tabbed views, applies custom CSS styling to the CEO pitch, and wires export triggers.
- **`pdf_generator.py`** (292 lines): Converts raw markdown text into an A4 PDF document in memory. Implements custom Platypus stylesheet palettes, handles XML escaping, parses markdown pipe tables into styled ReportLab `Table` instances, formats headers/lists, and writes to an in-memory `io.BytesIO` buffer.
- **`requirements.txt`** (5 lines): Specifies pip dependencies required to install and run the application.
- **`.devcontainer/devcontainer.json`** (33 lines): Configures a standardized Docker environment based on Python 3.11, auto-forwards port 8501, and specifies pre-install hooks.
- **`.env`**: Stores the required API credential (`GEMINI_API_KEY`). Strictly ignored by version control.

---

## Technical Implementation

### 1. Research Agent & Prompt Engineering (`agent.py`)

The agent acts under the persona of a *Principal AI Engineer and Business Strategist*. To ensure deterministic presentation in the frontend, the prompt enforces five strict structural constraints:

1. **Zero Preamble**: The response must begin immediately with `# Company Overview`. Greetings, introductory sentences, or conversational remarks are forbidden.
2. **Exact H1 Header Schema**: Must use exactly five H1 headers matching `REQUIRED_SECTIONS`:
   - `# Company Overview`
   - `# Key Business Information`
   - `# Business Challenges`
   - `# Company-Specific AI Opportunities`
   - `# Personalized CEO Pitch`
3. **Sub-heading Hierarchy**: Requires `##` for sub-sections and `###` for sub-sub-sections.
4. **Boundary Restrictions**: No additional sections or post-hoc concluding paragraphs are permitted.
5. **Detailed Field Guidance**: Explicit prompts mandate evidence-based analysis for business challenges and require that AI recommendations cover at least five enterprise areas: *Sales & Lead Gen*, *Customer Experience*, *Operations*, *Analytics*, and *Document Processing*.

### 2. Model Fallback and Resilience Engine

To maintain high availability when operating within Google Gemini API quota limits (such as the free tier rate limits), `agent.py` wraps model generation in a fallback loop:

```python
models_to_try = [PRIMARY_MODEL, FALLBACK_MODEL]  # gemini-2.5-pro, gemini-2.5-flash
last_error = None

for model_name in models_to_try:
    try:
        response = client.models.generate_content(
            model=model_name,
            contents=prompt,
            config=types.GenerateContentConfig(
                temperature=0.2,
                tools=[{"google_search": {}}],
            ),
        )
        return response.text
    except Exception as e:
        last_error = str(e)
        if "RESOURCE_EXHAUSTED" in last_error:
            time.sleep(5)
            continue
        raise
```

- If `gemini-2.5-pro` succeeds, the report returns immediately.
- If Google returns an HTTP 429 `RESOURCE_EXHAUSTED` error, the execution catches the exception, sleeps for 5 seconds to clear short-window burst limits, and retries the identical prompt against `gemini-2.5-flash`.
- If non-quota exceptions occur (e.g., authentication failure), they are raised immediately without waiting.

### 3. Section Parsing and Extraction Algorithm (`app.py`)

The function `parse_sections(report_text: str)` converts raw LLM markdown into an accessible dictionary. Its parsing logic operates as follows:

1. **Line Ending Normalization**: Converts `\r\n` and `\r` to standard `\n`.
2. **Regex Header Detection**: Compiles a case-insensitive multiline regular expression:
   ```python
   header_pattern = re.compile(
       r"^#{1,2}\s+(?:\*{1,2})?(" + "|".join(escaped) + r")(?:\*{1,2})?\s*$",
       re.MULTILINE | re.IGNORECASE,
   )
   ```
3. **Preamble Stripping**: Any text occurring before the first matched header is discarded, eliminating unwanted prologue text.
4. **Boundary Slicing**: Slices content between `match.end()` of the current header and `matches[i + 1].start()` of the subsequent header.
5. **Casing Canonicalization**: Normalizes matched titles against canonical strings in `KNOWN_SECTIONS`.
6. **Graceful Fallback**: If the LLM generates a malformed response lacking matching headers, the parser returns `{"Full Report": text.strip()}`, ensuring no output is lost.

### 4. Publication-Grade PDF Generation (`pdf_generator.py`)

The PDF generation engine compiles raw markdown into an A4 document without external browser dependencies (like WeasyPrint or headless Chrome):

- **Typography & Color Palette**:
  - `DARK_BLUE` (`#16213e`): Document title, H1 section headings, and table header rows.
  - `ACCENT` (`#e94560`): Divider rules and H2 subheadings.
  - `LIGHT_GRAY` (`#f5f5f5`): Alternating table row backgrounds.
  - `MID_GRAY` (`#555555`): H3 headers and subtitle labels.
- **Table Parsing (`_parse_table`)**: Detects markdown pipe tables (`| col1 | col2 |`), extracts cell contents, strips separator rows (`|---|---|`), normalizes jagged columns, and computes dynamic column widths based on the printable A4 page width (`(A4[0] - 80) / max_cols`).
- **Table Styling**: Applies a custom `TableStyle` featuring dark blue header banners with bold white text, alternating row fills, fine gridlines (`0.4pt`), cell padding, and header row repetition (`repeatRows=1`) across page breaks.
- **XML Sanitization (`_safe`)**: Escapes XML reserved characters (`&`, `<`, `>`) via `xml.sax.saxutils.escape` before converting markdown syntax (`***bold italic***`, `**bold**`, `*italic*`, `` `code` ``) into ReportLab-compatible markup tags (`<b>`, `<i>`, `<font name='Courier'>`).
- **In-Memory Assembly**: Constructs flowables into a `SimpleDocTemplate` and streams the resulting binary payload through `BytesIO` directly to Streamlit's download button.

### 5. Structured Data Serialization

The `report_to_json()` utility packages the parsed report into an annotated JSON payload:

```json
{
  "company": "Adani Realty",
  "sections": {
    "Company Overview": {
      "raw_markdown": "...",
      "line_count": 42
    },
    "Key Business Information": {
      "raw_markdown": "...",
      "line_count": 38
    }
  }
}
```

This format provides consumers with both raw markdown strings and calculated line-count metrics for downstream ingestion.

---

## Installation & Setup

### Prerequisites

- **Python**: Version `3.11` or higher (verified on Python 3.11.9 and Python 3.14.0).
- **Git**: For version control.
- **Google Gemini API Key**: An active API key with access to Gemini 2.5 models and search grounding tools. Obtainable from [Google AI Studio](https://aistudio.google.com/).

### Local Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/KrishPatel-AI/AI_Powered_Research_and_Recommendation_Agent.git
   cd AI_Powered_Research_and_Recommendation_Agent
   ```

2. **Create a Virtual Environment**:
   ```bash
   # On macOS / Linux
   python3 -m venv venv
   source venv/bin/activate

   # On Windows (PowerShell)
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Install Dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## Environment Configuration

The application requires a valid Google Gemini API key.

1. Create a `.env` file in the root directory:
   ```bash
   # Windows PowerShell
   New-Item -ItemType File -Name .env
   
   # Linux / macOS
   touch .env
   ```

2. Add your Gemini API key to `.env`:
   ```env
   GEMINI_API_KEY=your_actual_gemini_api_key_here
   ```

> [!IMPORTANT]
> Keep your `.env` file secret. It is already added to `.gitignore` to prevent accidental credential leakage.

> [!NOTE]
> If deploying to **Streamlit Cloud**, Streamlit reads from `.streamlit/secrets.toml`. Because `agent.py` accesses credentials via `os.getenv("GEMINI_API_KEY")`, ensure `GEMINI_API_KEY` is exported into the process environment or configured in Streamlit Cloud Secrets.

---

## How to Run

### Standard Local Execution

Launch the Streamlit web server from the project root:

```bash
streamlit run app.py
```

Upon startup, Streamlit provides local access URLs:
```
Local URL: http://localhost:8501
Network URL: http://<your-lan-ip>:8501
```

To run on a custom port or bind to all network interfaces:
```bash
streamlit run app.py --server.port 8080 --server.address 0.0.0.0
```

### VS Code Dev Container Execution

The repository includes a ready-to-use Dev Container:

1. Open the project folder in **Visual Studio Code**.
2. When prompted with *"Folder contains a Dev Container configuration file"*, click **Reopen in Container** (or press `F1` and select `Dev Containers: Reopen in Container`).
3. The container will build using `mcr.microsoft.com/devcontainers/python:1-3.11-bookworm`, automatically run `pip install -r requirements.txt`, forward port `8501`, and execute the launch command:
   ```bash
   streamlit run app.py --server.enableCORS false --server.enableXsrfProtection false
   ```

---

## Usage Instructions

1. **Open the Application**: Navigate to `http://localhost:8501` in your browser.
2. **Enter Company Name**: In the input form, enter the name of the target organization (e.g., *NVIDIA*, *Stripe*, *Adani Realty*).
3. **Generate Research Report**: Click the **Generate Research Report** button. The application displays a progress indicator while retrieving live web data and synthesizing findings.
4. **Review Report Tabs**: Navigate through the generated tabs:
   - **Company Overview**: Inspect business model, revenue scale, headcount, and geographic footprint.
   - **Key Business Information**: Review major products, recent acquisitions, leadership, and public financials.
   - **Business Challenges**: Examine operational bottlenecks, market competition, and regulatory friction.
   - **Company-Specific AI Opportunities**: Review tailored AI/ML solutions categorized across enterprise functions.
   - **Personalized CEO Pitch**: Read the high-conviction one-page executive pitch rendered inside the dark-mode card.
5. **Generate Competitor Snapshot (On-Demand)**:
   - Click the **Competitor Snapshot** tab.
   - Click **Generate Competitor Snapshot**.
   - Review the structured benchmarking table and key differentiator bullets.
   - Click **🔄 Refresh Snapshot** to invalidate the cache and re-query if necessary.
6. **Export Deliverables**: Scroll down to the **Export Assessment** section and choose:
   - Click **📝 Markdown (.md)** to download the unformatted report text.
   - Click **📄 PDF (.pdf)** to download a styled A4 PDF document.
   - Click **🗂️ JSON (.json)** to download the structured data payload.
7. **Session History Management**: View previously researched companies listed in the left sidebar. Click **Clear History** to reset session storage.

---

## Example Input and Output

### Sample Input

```
Enter Company Name: Prestige Group
```

### Report Structure

The generated report contains five structured sections:

```markdown
# Company Overview
- **Core Business Model**: Prestige Group is a major Indian property development company...
- **Industry & Market Segment**: Real Estate Development (Residential, Commercial, Retail, Hospitality)...
- **Scale**: Over 250+ completed projects covering millions of square feet...
- **Geographic Presence**: Headquartered in Bengaluru, with active presence across Chennai, Hyderabad, Mumbai...
- **Founded Year**: 1986 by Razack Sattar...

# Key Business Information
- **Major Product/Service Offerings**: Luxury residential apartments, tech parks, shopping malls...
- **Recent Developments**: Aggressive land acquisitions in Mumbai and NCR markets...
- **Leadership**: Irfan Razack (Chairman and Managing Director)...

# Business Challenges
- **Operational Bottlenecks**: Complex multi-vendor supply chain tracking across construction sites...
- **Customer Experience Pain Points**: Timely updates on construction milestones to property buyers...

# Company-Specific AI Opportunities
- **AI-Powered Predictive Construction Scheduling**: Computer-vision analysis of site progress...
- **Intelligent CRM & Lead Qualification**: Conversational AI agents scoring high-net-worth inquiries...

# Personalized CEO Pitch
Dear Mr. Razack,
...
```

### Competitor Matrix Structure

Generated in the *Competitor Snapshot* tab:

```markdown
| Attribute | Prestige Group | DLF Limited | Godrej Properties | Brigade Enterprises |
|---|---|---|---|---|
| Founded | 1986 | 1946 | 1990 | 1986 |
| Revenue Range | ₹8,000+ Cr | ₹6,000+ Cr | ₹3,000+ Cr | ₹4,000+ Cr |
| Key Markets | South India, Mumbai | North India, NCR | Pan-India | South India |
| Primary Strength | South India Dominance | Massive Land Bank | Strong Brand Equity | Commercial Portfolio |
| Biggest Weakness | Expansion Execution | Slower Turnaround | Margin Pressure | Regional Concentration |
| AI Adoption Level | Low | Low | Medium | Low |

## Key Differentiators
- Strong execution track record in integrated township development.
- Diversified asset mix spanning hospitality, malls, and grade-A commercial real estate.
```

### JSON Export Schema

```json
{
  "company": "Prestige Group",
  "sections": {
    "Company Overview": {
      "raw_markdown": "- Core Business Model: ...",
      "line_count": 18
    },
    "Key Business Information": {
      "raw_markdown": "- Major Offerings: ...",
      "line_count": 22
    },
    "Business Challenges": {
      "raw_markdown": "- Operational Bottlenecks: ...",
      "line_count": 25
    },
    "Company-Specific AI Opportunities": {
      "raw_markdown": "- AI Construction Scheduling: ...",
      "line_count": 30
    },
    "Personalized CEO Pitch": {
      "raw_markdown": "Dear Mr. Razack,\n...",
      "line_count": 28
    }
  }
}
```

---

## API Documentation

### External APIs

The application integrates with the **Google Gemini API** via the official Python SDK (`google-genai`).

- **Authentication**: `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))`
- **Report Generation Endpoint**:
  - Model: `gemini-2.5-pro` (Primary) / `gemini-2.5-flash` (Fallback)
  - Tool Grounding: `tools=[{"google_search": {}}]`
  - Generation Temperature: `0.2`
- **Competitor Analysis Endpoint**:
  - Model: `gemini-2.5-pro` (Primary) / `gemini-2.5-flash` (Fallback)
  - Tool Grounding: `tools=[{"google_search": {}}]`
  - Generation Temperature: `0.1`

### Internal Module Interfaces

#### Module: `agent.py`

##### `generate_company_report(company_name: str) -> str`
- **Purpose**: Generates the complete 5-section corporate intelligence assessment.
- **Parameters**: `company_name` (*str*) — Name of the company to evaluate.
- **Returns**: `str` — Raw markdown text containing the five mandatory H1 sections.
- **Exceptions**:
  - `ValueError`: Raised if `GEMINI_API_KEY` is unset.
  - `RuntimeError`: Raised if both primary and fallback models fail.

##### `generate_competitor_snapshot(company_name: str, industry_hint: str = "") -> str`
- **Purpose**: Generates a competitor benchmark table and differentiators.
- **Parameters**:
  - `company_name` (*str*) — Target company name.
  - `industry_hint` (*str*, optional) — Additional industry context (defaults to `""`).
- **Returns**: `str` — Markdown pipe table with bulleted differentiators.
- **Exceptions**: `ValueError`, `RuntimeError`.

#### Module: `app.py`

##### `parse_sections(report_text: str) -> dict`
- **Purpose**: Parses raw markdown into a dictionary keyed by canonical section titles.
- **Parameters**: `report_text` (*str*) — Raw markdown output from the LLM.
- **Returns**: `dict` — Mapping of `{section_title: section_content}`. Falls back to `{"Full Report": ...}` if headers are absent.

##### `report_to_json(company_name: str, sections: dict) -> str`
- **Purpose**: Serializes parsed report sections into an indented JSON string.
- **Parameters**:
  - `company_name` (*str*) — Name of the company.
  - `sections` (*dict*) — Dictionary produced by `parse_sections()`.
- **Returns**: `str` — Formatted JSON string.

##### `clear_history() -> None`
- **Purpose**: Resets `st.session_state.history` and `st.session_state.competitor_cache`.

#### Module: `pdf_generator.py`

##### `create_pdf(markdown_text: str, company_name: str = "") -> bytes`
- **Purpose**: Transforms markdown text into a styled, publication-ready A4 PDF.
- **Parameters**:
  - `markdown_text` (*str*) — Full markdown dossier.
  - `company_name` (*str*, optional) — Company name displayed in the title block.
- **Returns**: `bytes` — In-memory binary representation of the compiled PDF.

---

## Database & Data Management

The application operates with an **in-memory, session-scoped state architecture**:

- **Session State Management**: Uses Streamlit's built-in `st.session_state`:
  - `st.session_state.history`: A list storing research runs: `[{"company": str, "report": str}, ...]`.
  - `st.session_state.competitor_cache`: A dictionary storing generated competitor tables: `{company_name: snapshot_markdown}`.
- **Data Persistence**: **None**. No external database (SQL/NoSQL) or local filesystem cache is utilized.
- **Lifecycle & Volatility**: Data is scoped to the individual user session. Refreshing the browser page, closing the tab, restarting the Streamlit server, or clicking "Clear History" permanently wipes session data.

---

## Testing & Verification

### Static Code Audit

A complete static code audit verified all source files:

1. **Compilation Verification**: All Python modules compile cleanly without syntax errors:
   ```bash
   python -m py_compile agent.py app.py pdf_generator.py
   # Result: Exit code 0 (No syntax or compilation errors)
   ```
2. **Dependency Audit**:
   - `streamlit`, `google-genai`, `python-dotenv`, and `reportlab` are actively imported and used.
   - `markdown` is declared in `requirements.txt` but not imported in source code.

### Component Execution Verification

- **PDF Generation Test**: Validated `pdf_generator.create_pdf()` using sample markdown containing headers, lists, and pipe tables. Successfully returned a valid `2,346-byte` PDF stream in memory.
- **Parser & Serializer Test**: Validated `app.parse_sections()` against multi-section markdown with irregular line endings and preambles. Verified that prelude text was correctly stripped and all five canonical sections were extracted. Validated that `report_to_json()` emitted valid, properly formatted JSON.

> [!NOTE]
> There is currently no automated unit test suite (e.g., `pytest` or `unittest`) checked into the repository. Verification was conducted via direct runtime execution and static analysis.

---

## Actual Project Metrics

The following metrics were calculated directly from the project repository:

| Metric Category | Verified Value | Calculation Source / Notes |
| :--- | :--- | :--- |
| **Python Source Files** | 3 files | `agent.py`, `app.py`, `pdf_generator.py` |
| **Configuration / Project Files** | 3 files | `requirements.txt`, `.gitignore`, `.devcontainer/devcontainer.json` |
| **Total Tracked Lines** | 812 lines | Sum of tracked lines in Git repository |
| **Total Tracked Bytes** | 30,186 bytes | Total file size across tracked project files |
| **Python Code Lines** | 761 lines | `agent.py` (170) + `app.py` (299) + `pdf_generator.py` (292) |
| **Python Code Size** | 28,933 bytes | Combined disk size of Python modules |
| **Total Functions** | 9 functions | 2 in `agent.py`, 3 in `app.py`, 4 in `pdf_generator.py` |
| **Object-Oriented Classes** | 0 classes | Pure functional / procedural script pipeline |
| **Supported Export Formats** | 3 formats | Markdown (`.md`), PDF (`.pdf`), JSON (`.json`) |
| **Primary LLM** | `gemini-2.5-pro` | Defined in `agent.py` (`PRIMARY_MODEL`) |
| **Fallback LLM** | `gemini-2.5-flash` | Defined in `agent.py` (`FALLBACK_MODEL`) |
| **Automated Test Files** | 0 files | No `test_*.py` or test directory present |

---

## Current Implementation Status

| Feature / Component | Status | Implementation Details |
| :--- | :--- | :--- |
| **Google Search Grounding** | **Implemented** | Configured via `tools=[{"google_search": {}}]` in `agent.py` |
| **Model Failover & Retry** | **Implemented** | Automatic switch from `gemini-2.5-pro` to `gemini-2.5-flash` upon 429 quota errors |
| **Regex Section Parser** | **Implemented** | Robust extraction handling casing, headers, and preamble removal |
| **Streamlit Web UI** | **Implemented** | Responsive layout, sidebar history, tabs, and error alerts |
| **Executive Card View** | **Implemented** | Styled HTML/CSS gradient card for the CEO pitch |
| **Competitor Snapshot** | **Implemented** | On-demand generation and in-memory caching |
| **Three-Way Export** | **Implemented** | In-memory generation for Markdown, PDF, and JSON |
| **Dev Container** | **Implemented** | Python 3.11 container environment configured in `.devcontainer` |
| **Industry Hint Context** | **Partially Implemented** | `industry_hint` parameter exists in `agent.py` but is not exposed in the UI |
| **Tab Icons** | **Partially Implemented** | `TAB_ICONS` dictionary is defined in `app.py` but contains empty strings |
| **Requirements Cleanliness** | **Unused Dependency** | `markdown` package is listed in `requirements.txt` but never imported |
| **Automated Test Suite** | **Not Implemented** | No unit tests, integration tests, or CI test workflows exist |
| **Persistent Storage** | **Not Implemented** | No database backing; data is lost upon session termination |

---

## Limitations & Known Issues

1. **API Rate Quota Sensitivity**: Generating comprehensive reports with real-time search grounding consumes significant model tokens and tool invocations. On free-tier Google AI Studio API keys, back-to-back requests may trigger rate limits.
2. **Volatile Session Storage**: Because assessments are stored solely in Streamlit's `st.session_state`, refreshing the browser or disconnecting the session clears all previous reports.
3. **Streamlit Cloud Environment Bridge**: `agent.py` accesses credentials via `os.getenv("GEMINI_API_KEY")`. When running on platforms that store secrets exclusively in `st.secrets` without exporting them to operating system environment variables, the key must be manually bridged.
4. **Single-Prompt Generation**: The research report is produced in a single generation step. If the model omits an expected H1 header due to extreme output truncation, `parse_sections()` falls back to displaying the entire report under a single "Full Report" tab.
5. **Unused Package in Requirements**: `requirements.txt` includes `markdown`, but markdown rendering is handled natively by Streamlit (`st.markdown`) and PDF generation is handled by custom regex logic in `pdf_generator.py`.

---

## Future Improvements

- [ ] **Persistent Database Storage**: Integrate SQLite or PostgreSQL with SQLAlchemy to persist research dossiers and competitor comparisons across sessions.
- [ ] **Automated Testing Suite**: Introduce `pytest` suites with mocked Gemini API responses to validate regex parsing, prompt integrity, and PDF generation across Python versions.
- [ ] **Expose Industry Context in UI**: Add an optional text input or dropdown to supply the `industry_hint` parameter to `generate_competitor_snapshot()`.
- [ ] **Populate Tab Icons**: Add intuitive emoji or SVG icons to `TAB_ICONS` in `app.py` to improve UI aesthetics.
- [ ] **Dependency Cleanup**: Remove `markdown` from `requirements.txt` to minimize container build times.
- [ ] **Multi-Agent Evaluation Loop**: Implement an iterative multi-agent architecture where a secondary critic agent verifies facts against retrieved citations before presenting recommendations.

---

## Contributing

Contributions to improve stability, add features, or enhance test coverage are welcome:

1. **Fork the Repository** on GitHub.
2. **Create a Feature Branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit Your Changes**: Follow clear commit message standards:
   ```bash
   git commit -m "feat: add persistent sqlite storage for reports"
   ```
4. **Push to Your Branch**:
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Open a Pull Request**: Submit your pull request to the `main` branch with a description of your changes.

---

## License

No explicit license file is currently included in the repository. All rights are reserved by the original author and maintainer ([KrishPatel-AI](https://github.com/KrishPatel-AI)). For permissions or commercial use inquiries, please contact the maintainer.

---

## Acknowledgements

- [Google Gemini API](https://ai.google.dev/) for multimodal reasoning and live search grounding tools.
- [Streamlit](https://streamlit.io/) for the rapid web application interface.
- [ReportLab](https://www.reportlab.com/) for the Python PDF generation toolkit.
