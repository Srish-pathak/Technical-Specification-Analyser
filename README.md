<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:6d28d9,100:ec4899&height=200&section=header&text=TechSpecAnalyser&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=From%20Raw%20Code%20to%20Engineering%20Intelligence&descSize=18&descAlignY=58" width="100%"/>

<a href="#"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=A78BFA&center=true&vCenter=true&width=600&lines=Analyze+first.;Reason+second.;Report+with+evidence.;AI+should+reason+from+evidence%2C+not+invent+it." alt="Typing animation"/></a>

**A static-analysis-grounded multi-agent system for automated code review & documentation generation**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Core](https://img.shields.io/badge/Deterministic_core-working-4ade80)
![AI](https://img.shields.io/badge/AI_agents-planned-a78bfa)
![Security](https://img.shields.io/badge/Code_execution-never-ef4444)
![API](https://img.shields.io/badge/FastAPI-verification_pending-f59e0b)

</div>

---

## 💡 The Idea

Code is more than text: it holds structure, decisions, dependencies, logic and risk. TechSpecAnalyser makes inspection **measurable, explainable and easy to understand**.

It starts with deterministic analysis (structure, issues, complexity, quality, security). That evidence becomes the foundation for a future multi-agent AI pipeline whose agents interpret findings, challenge observations and synthesise technical reports.

> 🧠 **AI should reason from evidence, not invent it.** Uploaded code is parsed and analysed, never executed.

---

## 🧩 What It Does

<details open><summary><b>📥 01 · Secure Intake</b></summary>

Direct input, single files and ZIP projects. Inputs are validated and archives handled safely, with no execution.
</details>

<details><summary><b>🌳 02 · Structural Intelligence</b></summary>

Python parsing + AST inspection extract functions, classes, imports, calls, docstrings and structure, and flag syntax issues.
</details>

<details><summary><b>📏 03 · Complexity & Quality</b></summary>

Deterministic rules plus **Ruff** and **Radon** adapters, with built-in fallbacks. Every result names the method used.
</details>

<details><summary><b>🛡️ 04 · Security Inspection</b></summary>

Built-in deterministic rules plus a **Bandit** integration path. Findings carry evidence, severity, confidence and recommended fixes.
</details>

<details><summary><b>🧾 05 · Evidence-Based Findings</b></summary>

One consistent, deduplicated structure (rule ID, category, severity, location, evidence, correction, confidence), traceable to its originating analysis method.
</details>

<details><summary><b>📊 06 · History & Dashboard</b></summary>

Derived results are stored in SQLite for history and statistics. Source code is never treated as executable content.
</details>

<details><summary><b>🤖 07 · Multi-Agent Intelligence (Planned)</b></summary>

Specialised agents receive grounded evidence, review their assigned domains and feed an orchestration and synthesis pipeline that turns isolated findings into a fuller engineering review.
</details>

---

## 🏗️ Architecture

```text
 📥 SOURCE INPUT ─► 🔒 SECURE PROCESSING ─► ⚙️ STATIC ANALYSIS ─► 🧾 NORMALIZATION ─► 💾 SQLITE
 Paste·Files·ZIP    Validate·Inspect·Parse   Syntax·AST·Complexity  Findings·Severity·   Derived
                    Never Execute            Quality·Security       Source·Confidence    results only
                                                                                              │
                                                                                              ▼
                                                                                   🖥️ REVIEW INTERFACE
                                                                                   Dashboard·History·APIs
                                                                                              │
                                                                       ┌──────────────────────┴───────────────────┐
                                                                       ▼                                          ▼
                                                               🤖 AI AGENT LAYER                          📄 REPORTING LAYER
                                                                  (planned)                                  (planned)
                                                                       └──────────────────────┬───────────────────┘
                                                                                              ▼
                                                                             ✅ EVIDENCE-BASED REVIEW & DOCS
```

| Layer | Responsibility |
|---|---|
| 📥 Intake | Validate source files, inputs and archives |
| 🌳 Parsing | Build structural understanding of Python code |
| ⚙️ Analysis | Detect syntax, quality, complexity and security concerns |
| 🧾 Normalization | Convert analyzer output into a common finding format |
| 💾 Storage | Persist derived results and history |
| 🤖 Intelligence | *Future:* agent-based interpretation and synthesis |
| 📄 Reporting | *Future:* structured documentation and reviews |

---

## ⚙️ The Deterministic Engine

Same input + same configuration = **same output**, unlike a generative model.

| Analysis | Implementation |
|---|---|
| Syntax | Python parsing |
| Structure, functions/classes, imports/calls | AST-based analysis |
| Complexity | Radon adapter *or* built-in McCabe approximation |
| Code quality | Ruff adapter *or* built-in AST rules |
| Security | Built-in AST rules + Bandit adapter |
| Finding management | Normalization, deduplication, structured evidence |

<details><summary><b>🪂 Fallback philosophy: no fake tool coverage</b></summary>

It never pretends an external tool ran. When an analyzer is unavailable, it falls back to built-in rules where supported, and the report states:

- Which analyzer executed
- Which fallback was used
- Which checks were unavailable
- What the fallback could and could not detect
</details>

<details><summary><b>🔎 A finding is more than a warning (click for the schema)</b></summary>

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

Built for traceability, filtering, prioritization and future AI synthesis. Each observation stays distinguishable from an AI-generated recommendation or a finding that still needs human verification.
</details>

---

## 🧠 Designed for AI, Grounded in Analysis

```text
 🧪 DETERMINISTIC EVIDENCE ─► 🎛️ AI ORCHESTRATOR ─► 🛡️ 🧩 ⚡ SPECIALIST AGENTS ─► 🔍 EVIDENCE VALIDATION ─► 🧬 SYNTHESIS ─► 📘 STRUCTURED REVIEW & DOCS
```

The multi-agent layer **extends** the deterministic foundation and never replaces it. It is **planned, not implemented**. Its purpose is to separate review responsibilities, reduce unstructured AI output, validate generated observations against available evidence, and synthesise results into coherent technical documentation.

---

## 🔐 Security by Design

Uploaded code is **untrusted input**, inspected but never executed.

- ✅ Source is parsed, never executed
- ✅ ZIPs are read in memory, not extracted to disk
- ✅ Archive member paths are validated, and traversal attempts cause rejection
- ✅ Secret values are never echoed into findings or stored in the database
- ✅ External analyzers are optional, with transparent execution status
- ✅ Findings keep their source and confidence information

> ⚠️ Security analysis is not a guarantee of a vulnerability-free project. It identifies potential concerns within the scope of the configured checks.

---

## 📍 Project Status

Built in phases, deterministic foundation first.

| Component | Status |
|---|---|
| Secure source input (paste, file, ZIP) | ✅ Implemented & tested |
| Python syntax analysis | ✅ Implemented & tested |
| AST-based code inspection | ✅ Implemented & tested |
| Built-in complexity analysis | ✅ Implemented & tested |
| Built-in code-quality rules | ✅ Implemented & tested |
| Built-in security rules | ✅ Implemented & tested |
| Finding normalization & deduplication | ✅ Implemented & tested |
| Ruff / Bandit / Radon adapters | 🟡 Implemented; tested with fake executables and sample output |
| SQLite history & dashboard statistics | ✅ Implemented & tested |
| FastAPI endpoints | 🟡 Written; runtime verification pending |
| Frontend integration | ⚪ Not started |
| Six specialized AI agents | 🔵 Planned |
| Agent orchestrator & synthesis | 🔵 Planned |
| Documentation generation | 🔵 Planned |
| Markdown / JSON / PDF reports | 🔵 Planned |
| GitHub repository review | ⚪ Not started |
| PDF specification analysis | ⛔ Out of scope for current phase |
| Academic evaluation | ⏳ Pending |

> 🧾 **Implementation honesty:** Real Ruff, Bandit and Radon executables have **not** yet been run as part of validation; their adapters were tested with controlled fixtures. FastAPI endpoints await runtime verification. The original frontend is still a prototype and is not connected to the backend analysis workflow.

---

## 🧪 Testing & Validation

The core test suite needs no third-party packages.

```bash
cd backend
python -m unittest discover -s tests -t .
```

Tests cover input processing, secure handling, deterministic rules, normalization, storage and analyzer adapters using controlled inputs. External analyzer behavior is **not fully validated** until tests run against the real installed tools.

---

## 🚀 Getting Started

**Requirements:** Python 3.10+ · pip · *(optional)* Ruff, Bandit, Radon

```bash
git clone <repository-url>
cd TechSpecAnalyser/backend
python -m venv .venv
```

<details open><summary><b>🪟 Windows (PowerShell)</b></summary>

```powershell
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```
</details>

<details><summary><b>🐧 Linux / macOS</b></summary>

```bash
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```
</details>

**Run the backend** at `http://127.0.0.1:8000`:

```bash
uvicorn app.main:app --reload
```

Without an AI key, the deterministic layer is meant to stay fully usable. AI review stays unavailable until its integration is built.

---

## 🎓 Academic Evaluation *(planned)*

A structured comparison, not subjective demos, using real runs and documented inputs.

| | Approach |
|---|---|
| **A** | Deterministic static analysis |
| **B** | AI-based review |
| **C** | Combined evidence-grounded analysis |

**Dimensions:** finding accuracy · false-positive rate · issue coverage · explanation quality · reproducibility · analysis time · traceability of recommendations to source evidence.

*No comparative results are claimed at this stage.*

---

## 🧭 Research & Design Independence

The GitHub reference repositories were inaccessible during the research phase because network access was unavailable. **No code or design was copied from them.** The implementation and design were developed independently.

---

## 🗺️ Roadmap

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

## 🌅 Vision

Move code review beyond isolated warnings toward structured engineering understanding: a system that inspects code, measures technical properties, identifies risks, explains findings and generates documentation, while keeping a clear line between **what the analysis observed** and **what AI inferred**.

<div align="center">

### Measure what is real. Explain what matters. Document what you know.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ec4899,50:6d28d9,100:0f172a&height=100&section=footer" width="100%"/>

<sub>TechSpecAnalyser · Evidence-first software intelligence · Built for developers</sub>

</div>
