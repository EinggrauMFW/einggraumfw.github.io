---
title: "refcollector"
status: "In progress"
statusNote: "beta v0.2.0b1; 1,559 Python and 72 frontend tests pass, but the pilot quality benchmark is still open"
summary: "Local CLI, web app and stdio MCP server that extracts a PDF's bibliography, resolves metadata, checks downloaded PDFs and exports an audited reference library."
updated: 2026-12-16
order: 3
repo: "https://github.com/EinggrauMFW/refcollector"
languages: ["Python", "TypeScript", "JavaScript", "HTML", "CSS"]
licence: "AGPL-3.0-only"
commit:
  sha: "41bd056f95ffa81f48dc3498d22dbf6e877b54f9"
  url: "https://github.com/EinggrauMFW/refcollector/commit/41bd056f95ffa81f48dc3498d22dbf6e877b54f9"
verification:
  - "Repository gate scripts/check.py (2026-10-24): 1,559 Python tests, Ruff lint and formatting across 239 Python files passed."
  - "Web UI and client checks: 72 frontend tests, TypeScript checking, ESLint and 4 Node API client tests passed."
  - "Clean wheel and source installs passed outside the checkout on Windows (Python 3.11.17 and 3.13.15), covering CLI extraction/export, native PDF rendering, MCP import and 49 focused web tests."
  - "Live Windows browser and HTTP checks verified PDF upload, extraction, Library/Advanced switching, hash-matched exports (up to 312 audit rows) and one authorized DOI-first PDF retrieval."
openItems:
  - "Pilot quality benchmark (34 documents, metrics Q1-Q11 for extraction, identity and retrieval accuracy) is not yet annotated or measured."
  - "No OCR for scanned bibliographies (returns OCR_REQUIRED)."
  - "Clean installs checked only on Windows (Python 3.11 and 3.13); no GitHub Actions CI."
  - "Beta pre-release v0.2.0b1 only; not published on PyPI yet."
---

## Problem

A literature review starts from the reference lists of the theses and papers I already have. Copying each
entry into a reference manager by hand, verifying its identity, checking whether a downloaded PDF is really
the cited paper and keeping track of what is missing is slow, and silent mismatches are easy to miss.

## Method

Refcollector runs locally without needing an LLM for its main workflow. Three interfaces—a CLI, a loopback
FastAPI web app (**Library** at `/` and **Advanced** dashboard at `/advanced`) and a stdio MCP server—share
the same application services and one `RC_HOME` data folder (SQLite, stored files, cache and audit trail).
The earlier web app stays separately under `legacy/`.[^readme]

1. **Extract:** imports text-layer PDFs from allow-listed folders (or pasted reference text), finds
   bibliography sections and emits warnings if truncation or missing text layers are detected.
2. **Resolve:** queries Crossref, DataCite, DOI.org, OpenAlex, Semantic Scholar and Open Library, checks
   each candidate against the citation and marks uncertain entries `needs_review` instead of silently
   accepting them.
3. **Discover and check files:** checks verified local copies first, discovers open-access locations via
   Unpaywall and OpenAlex, and validates downloaded PDFs for structure, safety, identity and version
   separately from metadata approval. Malformed or unsafe files are rejected with no override; reviewable
   files wait for two-step human confirmation.[^webarch]
4. **Export and request:** writes BibTeX, CSL JSON, CSV, JSON, unresolved lists, complete-audit reports with
   SHA-256 manifests and copy-request drafts. It does not send email.
5. **MCP server:** exposes 22 scoped tools (every write takes an `idempotency_key`) and 3 prompts over
   stdio. Default scopes exclude `files:download`, MCP cannot raise its own scopes or enable retrieval, and
   agent decisions never count as human approval.[^mcp]
6. **Optional DOI fallback (off by default):** supports explicit opt-in DOI URL templates and an isolated
   visible Chromium browser worker (SeleniumBase 4.56.2 in a separate standalone Python environment) with
   the same PDF identity and safety checks applied afterward.[^fallback]

<details open>
<summary><h2>Verification</h2></summary>

| Check | Against | Result | Source |
|---|---|---|---|
| Python test suite, lint and format | `scripts/check.py` (pytest, Ruff, 239 Python files) | 1,559 Python tests pass; 2 HTTP client deprecation warnings remain; 15 focused HTTP tests pass on final API label change | [^verif] |
| Frontend and JS client | Library UI tests, TypeScript, ESLint, `node --test tests/unit/web/api_client.test.cjs` | 72 frontend tests and 4 Node client tests pass | [^verif] |
| Clean package installation | Beta `v0.2.0b1` wheel and sdist outside the checkout on Windows (Python 3.11.17, 3.13.15) | CLI workflow, native PDF rendering, MCP import and 49 focused web tests (FastAPI 0.159.1) pass | [^readiness] |
| Live browser and HTTP checks | Local Windows Chromium and loopback HTTP (`127.0.0.1:8001`) | Covered PDF upload (18 pages, 24.9 MB, 119 entries with truncation warning), Library/Advanced switch, 312-row audit exports and 1 authorized DOI-first 5-page PDF download with matching SHA-256 hashes | [^verif] [^corpus] |

</details>

<details open>
<summary><h2>Limitations and open items</h2></summary>

- **No measured accuracy benchmark yet.** The pilot corpus (`benchmarks/pilot/`, 34 documents: 12
  development, 22 evaluation candidates) is provisional and not frozen. Gold annotations and metrics Q1–Q11
  (extraction recall/precision, identity auto-acceptance precision, retrieval success, wrong verified files)
  are not yet measured.[^readiness] [^corpus]
- **No OCR.** Scanned bibliographies return `OCR_REQUIRED`. Complex PDF layouts can split, merge or
  truncate entries, so extraction warnings still need inspection.[^limits]
- **Limited platform verification and no CI.** Clean installations were checked only on Windows with Python
  3.11 and 3.13; Linux and macOS were not tested in that matrix, and there is no GitHub Actions CI workflow
  in the repository.[^readiness]
- **Beta pre-release only.** [`v0.2.0b1`](https://github.com/EinggrauMFW/refcollector/releases/tag/v0.2.0b1)
  (2026-10-24) is a source-and-wheel pre-release; PyPI publication waits on the quality benchmark and final
  release review. Code is `AGPL-3.0-only`; bundled installers or hosted deployments need separate compliance
  checks.[^limits] [^licence]
- **Live provider and fallback bounds.** Provider outages, missing keys, rate limits and upstream mirror
  changes affect live runs. The single live browser-fallback check is not a reliability or uptime guarantee.[^fallback]

</details>

## How to run

Python 3.11 or newer, Git and `uv` 0.13.4 or newer. Unpaywall, OpenAlex and Crossref ask for a real contact
email, which Refcollector stores locally under `RC_HOME`.

```powershell
git clone --branch v0.2.0b1 https://github.com/EinggrauMFW/refcollector.git
cd refcollector
uv sync --frozen
uv run python -m refcollector config set email "you@your-institution.org"
uv run python -m refcollector config allow-folder "C:/papers"
uv run python -m refcollector project create my-library
uv run python -m refcollector --project my-library import "C:/papers/thesis.pdf"
uv run python -m refcollector --project my-library run --wait
```

For the local web interface:

```powershell
uv sync --extra web --frozen
uv run --extra web --frozen python -m refcollector serve web --host 127.0.0.1 --port 8001
```

Or `uv run python -m refcollector serve mcp` for the stdio MCP server.

[^readme]: [README.md](https://github.com/EinggrauMFW/refcollector/blob/41bd056f95ffa81f48dc3498d22dbf6e877b54f9/README.md), status and "Features".
[^webarch]: [README.md](https://github.com/EinggrauMFW/refcollector/blob/41bd056f95ffa81f48dc3498d22dbf6e877b54f9/README.md), "Web system architecture and staged verification".
[^mcp]: [README.md](https://github.com/EinggrauMFW/refcollector/blob/41bd056f95ffa81f48dc3498d22dbf6e877b54f9/README.md), "MCP server".
[^fallback]: [README.md](https://github.com/EinggrauMFW/refcollector/blob/41bd056f95ffa81f48dc3498d22dbf6e877b54f9/README.md), "Optional DOI and browser fallback".
[^verif]: [README.md](https://github.com/EinggrauMFW/refcollector/blob/41bd056f95ffa81f48dc3498d22dbf6e877b54f9/README.md), "Verification and development" and "Verified browser coverage".
[^readiness]: [docs/orchestration/release-readiness.md](https://github.com/EinggrauMFW/refcollector/blob/41bd056f95ffa81f48dc3498d22dbf6e877b54f9/docs/orchestration/release-readiness.md).
[^corpus]: [benchmarks/pilot/corpus-status.md](https://github.com/EinggrauMFW/refcollector/blob/41bd056f95ffa81f48dc3498d22dbf6e877b54f9/benchmarks/pilot/corpus-status.md).
[^limits]: [README.md](https://github.com/EinggrauMFW/refcollector/blob/41bd056f95ffa81f48dc3498d22dbf6e877b54f9/README.md), "Known limits and distribution status".
[^licence]: [LICENSING.md](https://github.com/EinggrauMFW/refcollector/blob/41bd056f95ffa81f48dc3498d22dbf6e877b54f9/LICENSING.md).
