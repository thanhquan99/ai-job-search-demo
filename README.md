# AI Job Search — Agentic Workflow

> **Drop in your CV. Let the agents do the hunting.**
>
> An AI-driven job-search assistant that reads your CV, understands who you are,
> generates the right searches across **LinkedIn** and **Facebook groups**, and
> scores every posting it finds against *your* profile — with an explainable fit
> score and a breakdown of why.

This repository is a **demo showcase**. It introduces the idea and links to a
video walkthrough of the working product. The full application source is kept
private.

---

## 🎥 Video demo

> **Watch the agent take a real CV from upload → extraction → multi-source search → scored matches.**

▶️ **[Watch the demo (`assets/video/demo.mp4`)](assets/video/demo.mp4)** — or click the preview below:


https://github.com/user-attachments/assets/484784ae-93d7-4016-8bcc-459e7e8b41bd


[![AI Job Search demo — click to watch](assets/screenshots/workflow-live.png)](assets/video/demo.mp4)

<!--
  For a native inline player on GitHub: open this README on GitHub in edit mode,
  drag-and-drop assets/video/demo.mp4 into this section, and GitHub replaces the
  thumbnail above with an embedded <video> player.
-->

<sub>⏱ ~4 min · silent screen recording · 1440p</sub>

---

## The problem

Job hunting is repetitive, manual, and noisy:

- You re-type the same keywords into every job board.
- You skim hundreds of postings that don't actually fit.
- The good matches — especially in **Facebook groups** — are buried and un-searchable.
- You have no consistent way to decide *"is this role actually worth my time?"*

## The idea

Turn the search into an **agentic workflow**. You provide one input — your CV —
and the system runs the whole loop for you:

| # | The agent does… | So you get… |
|---|-----------------|-------------|
| 1 | **Reads your CV** and extracts a structured profile | Skills, seniority, experience — understood, not just stored |
| 2 | **Derives search queries** from that profile | 4–6 real role-title searches (e.g. *Backend Engineer*, *AI Engineer*, *Python Developer*) instead of a keyword dump |
| 3 | **Searches multiple sources** in one run | LinkedIn + your Facebook groups, together |
| 4 | **Scores every job against you** | An explainable fit score with reasoning and gaps |
| 5 | **Saves the run** | Re-runnable configs + a dated history you can revisit |

---

## How it works

### High-level flow

```mermaid
flowchart LR
    CV["📄 Upload CV<br/>(PDF / DOCX)"] --> EXT["🧠 CV Extraction Agent"]
    EXT --> PROF["Structured Profile<br/>skills · seniority · titles"]
    PROF --> QGEN["🔎 Query Generation<br/>4–6 role-title searches"]
    QGEN --> SRC{{"Multi-source search"}}
    SRC --> LI["💼 LinkedIn"]
    SRC --> FB["👥 Facebook Groups"]
    LI --> AGG["📥 Aggregate & de-dupe jobs"]
    FB --> AGG
    AGG --> FIT["⚖️ Fit-Evaluation Agent"]
    PROF -. "grounds scoring" .-> FIT
    FIT --> RESULT["🏆 Scored Matches<br/>fit score + reasoning + gaps"]
    RESULT --> DB[("🗂️ Saved run<br/>dated & re-runnable")]
```

### The agentic loop, step by step

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant App as Web App
    participant Extract as CV Extraction Agent
    participant Search as Search Orchestrator
    participant LinkedIn
    participant Facebook as Facebook Groups
    participant Fit as Fit-Evaluation Agent
    participant Store as Run Store

    User->>App: Upload CV
    App->>Extract: Extract structured profile
    Extract-->>App: Profile + suggested queries + location
    Note over App,Extract: Skills normalized · role titles derived<br/>(nothing invented — CV-grounded only)

    App->>Search: Run search (LinkedIn + Facebook)
    par LinkedIn phase
        Search->>LinkedIn: One search per role-title query
        LinkedIn-->>Search: Job postings
    and Facebook phase
        Search->>Facebook: Crawl saved groups (human-like)
        Facebook->>Fit: OCR image job-ads → text
        Facebook-->>Search: Normalized job postings
    end
    Search-->>App: Aggregated, de-duplicated jobs

    loop For each job
        App->>Fit: Score job vs. profile
        Fit-->>App: Fit score + per-dimension reasoning + gaps
    end

    App->>Store: Persist run (dated snapshot)
    App-->>User: Ranked matches you can filter & revisit
```

### How a job gets scored

The **Fit-Evaluation Agent** grounds every judgement in your extracted profile —
it never invents skills you don't have, and records honest gaps where a posting
asks for something you lack.

```mermaid
flowchart TD
    JOB["Job posting"] --> EVAL["Fit-Evaluation Agent"]
    PROFILE["Your CV profile"] --> EVAL
    EVAL --> T["Technical Skills Match — 30%"]
    EVAL --> E["Experience Match — 25%"]
    EVAL --> B["Behavioral / Culture Fit — 15%"]
    EVAL --> C["Career Alignment & Motivation — 30%"]
    EVAL --> L["Location & Logistics — PASS / FAIL / FLAG"]
    T --> SCORE["⚖️ Weighted overall score"]
    E --> SCORE
    B --> SCORE
    C --> SCORE
    L -. "deal-breaker gate" .-> SCORE
    SCORE --> VERDICT["Verdict<br/>Strong · Good · Moderate · Weak · Poor Fit"]
```

| Overall score | Verdict |
|---------------|---------|
| 75+ | 🟢 **Strong Fit** |
| 60–74 | 🟩 **Good Fit** |
| 45–59 | 🟨 **Moderate Fit** |
| 30–44 | 🟧 **Weak Fit** |
| < 30 | 🟥 **Poor Fit** |

---

## What makes it different

- **CV-first, not keyword-first.** You don't craft queries — the agent derives a
  spread of real role-title searches from what your CV actually supports. A skill
  dump returns nothing on a job board; role titles return the right jobs.
- **Multi-source in one run.** LinkedIn *and* Facebook groups searched together,
  aggregated and de-duplicated into a single ranked list.
- **Sees images, too.** Facebook job-ads posted as images are OCR'd to text so
  they're searchable and scorable like any other posting.
- **Explainable scoring.** Every match comes with a weighted score, per-dimension
  reasoning, and an honest list of gaps — grounded strictly in your profile.
- **Human-like crawling.** The Facebook crawler paces itself (randomized delays,
  new-posts-first) to behave like a person, not a scraper.
- **Repeatable.** Save a run's configuration, then re-run it daily; every run is
  a dated, revisitable snapshot.

---

## Screenshots

| CV extraction | Live workflow run |
|---------------|-------------------|
| ![CV extraction](assets/screenshots/cv-extraction.png) | ![Workflow running](assets/screenshots/workflow-live.png) |

| Scored fit result | Matches, filtered by source |
|-------------------|------------------------------|
| ![Fit result](assets/screenshots/fit-results.png) | ![Matches](assets/screenshots/matches.png) |

---

## Under the hood

The product is a local, privacy-respecting web app:

```mermaid
flowchart LR
    subgraph Frontend
        UI["React + Vite + TypeScript"]
    end
    subgraph Backend
        API["FastAPI"]
        LLM["LLM Provider<br/>(Claude / GPT-4.1-mini)"]
        CLI["LinkedIn search"]
        PW["Playwright<br/>Facebook crawler"]
    end
    DB[("MongoDB<br/>runs · matches · profiles")]

    UI <-->|"REST + live SSE streaming"| API
    API --> LLM
    API --> CLI
    API --> PW
    API <--> DB
```

- **Streaming UI** — search and scoring progress stream to the browser live over
  Server-Sent Events, so you watch the agent work in real time.
- **Provider-flexible** — the LLM layer runs on either Claude or GPT-4.1-mini.
- **Runs locally** — your CV and data stay on your machine.

> ℹ️ This showcase repository intentionally contains only the overview and the
> demo video — not the application source.

---

## At a glance

**Input:** your CV → **Output:** a ranked, explainable shortlist of jobs from
LinkedIn and Facebook groups, scored against you, saved and re-runnable.

*Built as an agentic workflow — the search works for you, not the other way around.*
