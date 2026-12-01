# TechSpecAnalyser

### From Raw Code to Engineering Intelligence.

**A Static-Analysis-Grounded Multi-Agent System for Automated Code Review & Documentation Generation**

TechSpecAnalyser is a developer-oriented code intelligence platform designed to transform source code into structured, evidence-based engineering insights.

Instead of blindly trusting AI to review code, TechSpecAnalyser begins with deterministic analysis — examining code structure, identifying potential issues, measuring complexity, and detecting quality and security concerns. The collected evidence forms the foundation for a future multi-agent AI pipeline, where specialised agents will interpret findings, challenge observations, and synthesise meaningful technical reports.

> **Analyze first. Reason second. Report with evidence.**

---

## The Idea Behind TechSpecAnalyser

Code is more than text. It contains structure, decisions, dependencies, logic, and potential risks.

Understanding a codebase requires more than simply reading files. Developers need to identify what the code does, where complexity exists, what might go wrong, and how the system can be improved.

TechSpecAnalyser is being built around this idea: turn code inspection into a structured process that is measurable, explainable, and easier to understand.

The platform follows a simple principle:

**AI should reason from evidence, not invent it.**

Uploaded source code is parsed and analyzed, never executed.

---

## What TechSpecAnalyser Does

<details>
<summary>01 — Source Intake & Secure Processing</summary>

Accepts source code through direct input, individual files, and ZIP-based project uploads.

The intake layer validates inputs, handles archives safely, and prepares files for static analysis without executing uploaded code.

</details>

<details>
<summary>02 — Structural Code Intelligence</summary>

Uses Python parsing and AST-based inspection to extract information about functions, classes, imports, calls, docstrings, and source structure.

It also identifies syntax issues and provides a structured representation of the codebase.

</details>

<details>
<summary>03 — Complexity & Code Quality</summary>

Evaluates code complexity and quality through deterministic rules and analyzer integrations.

Supported analysis paths include built-in fallback rules and adapters for Ruff and Radon, with results identifying which analysis method was used.

</details>

<details>
<summary>04 — Security Inspection</summary>

Examines supported Python code for potentially unsafe patterns using built-in deterministic rules and an integration path for Bandit.

Findings include evidence, severity, confidence, and recommended corrections where available.

</details>

<details>
<summary>05 — Evidence-Based Findings</summary>

Converts analysis results into a consistent finding structure containing rule identifiers, categories, severity, source locations, evidence, recommended corrections, and confidence.

Results are deduplicated and designed to remain traceable to their originating analysis method.

</details>

<details>
<summary>06 — Analysis History & Intelligence Dashboard</summary>

Stores derived analysis results in SQLite, allowing analysis history and dashboard statistics to be organized without treating uploaded source code as executable content.

</details>

<details>
<summary>07 — Multi-Agent Code Intelligence (Planned)</summary>

The future AI layer will introduce specialised agents for focused review tasks. Agents will receive grounded analysis evidence, examine their assigned domains, and contribute structured outputs to an orchestration and synthesis pipeline.

The objective is to transform isolated findings into a more comprehensive engineering review.

</details>

---

## Architecture

TechSpecAnalyser follows an evidence-first processing pipeline.

```text
                  ┌─────────────────────────────┐
                  │       SOURCE INPUT         │
                  │  Paste · Files · ZIP      │
                  └──────────────┬──────────────┘
                                 │
                                 ▼
                  ┌─────────────────────────────┐
                  │   SECURE INPUT PROCESSING   │
                  │  Validate · Inspect · Parse │
                  │     Never Execute Code      │
                  └──────────────┬──────────────┘
                                 │
                                 ▼
                  ┌─────────────────────────────┐
                  │   STATIC ANALYSIS ENGINE    │
                  │                             │
                  │ Syntax · AST · Complexity   │
                  │ Quality · Security         │
                  └──────────────┬──────────────┘
                                 │
                                 ▼
                  ┌─────────────────────────────┐
                  │   EVIDENCE NORMALIZATION    │
                  │                             │
                  │ Findings · Severity · Source│
                  │ Confidence · Recommendations│
                  └──────────────┬──────────────┘
                                 │
                                 ▼
                  ┌─────────────────────────────┐
                  │      SQLITE STORAGE        │
                  │    Derived Results Only    │
                  └──────────────┬──────────────┘
                                 │
                                 ▼
                  ┌─────────────────────────────┐
                  │     REVIEW INTERFACE       │
                  │ Dashboard · History · APIs │
                  └──────────────┬──────────────┘
                                 │
                     ┌───────────┴────────────┐
                     ▼                        ▼
            ┌──────────────────┐     ┌──────────────────┐
            │ AI AGENT LAYER  │     │ REPORTING LAYER  │
            │   Planned        │     │     Planned      │
            └────────┬─────────┘     └────────┬────────┘
                     └────────────┬────────────┘
                                  ▼
                     ┌────────────────────────┐
                     │ EVIDENCE-BASED REVIEW │
                     │  & DOCUMENTATION      │
                     └────────────────────────┘
```

### The Evidence Pipeline

| Layer | Responsibility |
|---|---|
| Intake | Validate source files, inputs, and archives |
| Parsing | Build structural understanding of Python code |
| Analysis | Detect syntax, quality, complexity, and security concerns |
| Normalization | Convert analyzer output into a common finding format |
| Storage | Persist derived results and analysis history |
| Intelligence | Future agent-based interpretation and synthesis |
| Reporting | Future structured documentation and review generation |

---

## The Deterministic Analysis Engine

The foundation of TechSpecAnalyser is its deterministic analysis layer.

Unlike a generative AI model, deterministic analysis is designed to produce reproducible outputs for the same input and analysis configuration.

### Analysis capabilities

| Analysis | Implementation |
|---|---|
| Syntax inspection | Python parsing |
| Structural analysis | Abstract Syntax Tree (AST) |
| Function and class extraction | AST-based analysis |
| Imports and call inspection | AST-based analysis |
| Complexity | Radon adapter or built-in McCabe approximation |
| Code quality | Ruff adapter or built-in AST rules |
| Security | Built-in AST rules and Bandit adapter |
| Finding management | Normalization, deduplication, and structured evidence |

### Analyzer fallback philosophy

TechSpecAnalyser does not pretend an external tool has run when it is unavailable.

When an external analyzer cannot be used, the system can fall back to built-in deterministic analysis where supported.

The resulting report should clearly identify:

- Which analyzer executed
- Which fallback was used
- Which checks were unavailable
- What the fallback could and could not detect

This keeps analysis transparent and prevents false claims of tool coverage.

---

## A Finding Is More Than a Warning

Every finding is designed to preserve the context needed to understand and act upon it.

```json
{
  "finding_id": "unique-finding-id",
  "rule_id": "example-rule",
  "category": "security",
  "severity": "warning",
  "file_path": "src/example.py",
  "line_number": 12,
  "column_number": 4,
  "description": "Potentially unsafe code pattern detected",
  "evidence": "Evidence from the inspected source",
  "recommended_correction": "Review and replace with a safer approach",
  "source": "static_analyzer",
  "confidence": 0.85
}
```

The finding model is designed to support traceability, filtering, prioritization, and future AI synthesis.

Each observation should be distinguishable from an AI-generated recommendation or a finding that still requires human verification.

---

## Designed for AI. Grounded in Analysis.

The planned multi-agent architecture is an extension of the deterministic foundation, not a replacement for it.

The future system will assign specialised review responsibilities to AI agents, allowing analysis to be examined from different technical perspectives.

### Planned AI pipeline

```text
        DETERMINISTIC ANALYSIS EVIDENCE
                     │
                     ▼
              AI ORCHESTRATOR
                     │
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
  SPECIALIST     SPECIALIST    SPECIALIST
    AGENT         AGENT         AGENT
       │             │             │
       └─────────────┼─────────────┘
                     │
          ADDITIONAL SPECIALISTS
                     │
                     ▼
              EVIDENCE VALIDATION
                     │
                     ▼
             RESULT SYNTHESIS
                     │
                     ▼
       STRUCTURED REVIEW & DOCUMENTATION
```

The multi-agent layer is currently planned, not implemented.

Its intended purpose is to separate review responsibilities, reduce unstructured AI output, validate generated observations against available evidence, and synthesize results into coherent technical documentation.

---

## Security by Design

Uploaded code is treated as untrusted input.

TechSpecAnalyser is designed to inspect code without executing it.

### Security principles

- Uploaded source code is parsed, never executed.
- ZIP files are read in memory instead of extracted to disk.
- Archive member paths are validated.
- Traversal attempts cause archive rejection.
- Secret values are not echoed into findings or persisted in the analysis database.
- External analyzers are optional and their execution status is transparent.
- Findings retain their source and confidence information.

Security analysis itself is not a guarantee that a project is vulnerability-free. It is a mechanism for identifying potential concerns within the scope of the configured checks.

---

## Project Status

TechSpecAnalyser is being developed in phases, with the deterministic foundation taking priority over AI orchestration.

| Component | Status |
|---|---|
| Secure source input — paste, file, ZIP | Implemented & tested |
| Python syntax analysis | Implemented & tested |
| AST-based code inspection | Implemented & tested |
| Built-in complexity analysis | Implemented & tested |
| Built-in code-quality rules | Implemented & tested |
| Built-in security rules | Implemented & tested |
| Finding normalization & deduplication | Implemented & tested |
| Ruff adapter | Implemented; tested with fake executables and sample output |
| Bandit adapter | Implemented; tested with fake executables and sample output |
| Radon adapter | Implemented; tested with fake executables and sample output |
| SQLite history & dashboard statistics | Implemented & tested |
| FastAPI endpoints | Written; runtime verification pending |
| Frontend integration | Not started |
| Six specialized AI agents | Planned |
| Agent orchestrator & synthesis | Planned |
| Documentation generation | Planned |
| Markdown / JSON / PDF reports | Planned |
| GitHub repository review | Not started |
| PDF specification analysis | Out of scope for current phase |
| Academic evaluation | Pending |

**Implementation honesty:** External Ruff, Bandit, and Radon executables have not yet been run against real installations as part of the current validation. Their adapters have been tested using controlled fixtures. FastAPI endpoints have been written but are awaiting runtime verification. The original frontend is still a prototype and is not yet connected to the backend analysis workflow.

---

## Testing & Validation

The implemented foundation is tested without requiring third-party packages for its core test suite.

```bash
cd backend
python -m unittest discover -s tests -t .
```

Tests cover the implemented processing components, secure input handling, deterministic rules, finding normalization, storage, and analyzer adapters using controlled test inputs.

External analyzer behavior is not considered fully validated until tests are run with the actual installed tools.

---

## Getting Started

### Requirements

- Python 3.10+
- pip
- Optional: Ruff, Bandit, and Radon for external analyzer integrations

### Setup

```bash
git clone <repository-url>
cd TechSpecAnalyser/backend

python -m venv .venv
```

**Windows**

```powershell
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

**Linux / macOS**

```bash
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

### Run the backend

```bash
uvicorn app.main:app --reload
```

Backend URL:

`http://127.0.0.1:8000`

Without an AI key, the deterministic analysis layer is intended to remain usable. AI review is unavailable until its future integration is implemented.

---

## Academic Evaluation — Planned

TechSpecAnalyser will be evaluated using a structured comparison methodology rather than relying on subjective demonstrations alone.

The planned evaluation will compare:

- **A — Deterministic Static Analysis**
- **B — AI-Based Review**
- **C — Combined Evidence-Grounded Analysis**

The evaluation will use real runs and documented inputs.

Potential evaluation dimensions include:

- Finding accuracy
- False-positive rate
- Issue coverage
- Explanation quality
- Reproducibility
- Analysis time
- Traceability of recommendations to source evidence

No comparative results are claimed at this stage.

---

## Research & Design Independence

The GitHub reference repositories could not be accessed during the development environment's research phase because network access was unavailable.

No code or design was copied from those inaccessible references. The current implementation and design were developed independently.

---

## Roadmap

- [x] Secure source intake
- [x] Deterministic Python analysis foundation
- [x] AST-based inspection
- [x] Built-in quality and security checks
- [x] Analyzer adapter architecture
- [x] Finding normalization
- [x] SQLite persistence
- [ ] Runtime-verified API integration
- [ ] Frontend-to-backend integration
- [ ] Six specialized AI agents
- [ ] Orchestration and synthesis
- [ ] Evidence-grounded AI validation
- [ ] Automated documentation generation
- [ ] Markdown / JSON / PDF report export
- [ ] GitHub repository review
- [ ] Real-tool validation
- [ ] Academic evaluation

---

## Vision

TechSpecAnalyser aims to move code review beyond isolated warnings and toward structured engineering understanding.

The long-term vision is a system that can inspect code, measure technical properties, identify risks, explain findings, and generate documentation — while preserving a clear distinction between what the code analysis actually observed and what AI inferred.

**Measure what is real. Explain what matters. Document what you know.**

---

<sub>TechSpecAnalyser · Evidence-first software intelligence · Built for developers</sub>
