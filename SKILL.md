---
name: github-ai-discover
description: >-
  This skill should be used whenever the user wants to discover new AI-related projects on GitHub.
  It searches GitHub for recently created AI/ML/LLM projects, filters by quality (star count),
  and generates a structured Markdown daily report. Trigger phrases include "GitHub AI trending",
  "今天有什么新的AI项目", "看看最近有什么好的AI开源项目", "new AI projects on GitHub",
  "AI daily report", "GitHub AI 日报", or whenever the user is looking for new/trending AI repositories.
---

# GitHub AI Discover

## Overview

This skill discovers new, high-quality AI-related projects on GitHub by querying the GitHub Search API
via `gh api`. It runs multiple targeted searches across AI sub-domains (ML, LLM, deep learning, etc.),
deduplicates results, filters by star count, and generates a structured Markdown daily report.

## When to Activate

Activate this skill when:

1. The user asks about new, trending, or recent AI projects on GitHub.
2. The user wants a daily AI project report or digest.
3. The user mentions "GitHub AI", "AI trending", "AI 日报", or similar phrases.

Do NOT activate this skill for:
- Searching for a specific known repository by name.
- General GitHub operations unrelated to AI project discovery.
- Questions about a particular AI tool or framework.

## Workflow

### Step 1: Execute the Search Script

Run the `scripts/fetch_ai_projects.py` script to search GitHub and generate a report.

```bash
python scripts/fetch_ai_projects.py [--date YYYY-MM-DD] [--min-stars N] [--top N]
```

Parameters:
- `--date` (optional): Target date in `YYYY-MM-DD` format. Defaults to today.
- `--min-stars` (optional): Minimum star count threshold. Defaults to `500`.
- `--top` (optional): Maximum number of projects to include. Defaults to `20`.

Examples:
- Default search (last 30 days, ≥500 stars, top 20): `python scripts/fetch_ai_projects.py`
- Specific end date: `python scripts/fetch_ai_projects.py --date 2026-04-02`
- Lower threshold: `python scripts/fetch_ai_projects.py --min-stars 100`
- More results: `python scripts/fetch_ai_projects.py --top 50`

**Important**: Use the full Python path if needed:
```
"C:\Users\admin\.workbuddy\binaries\python\versions\3.14.3\python.exe" scripts/fetch_ai_projects.py
```

### Step 2: Present Results

After the script completes:

1. Show a brief summary in the conversation (project count, top 5 projects).
2. Open the generated Markdown report using `open_result_view` for full details.

### Step 3: Handle History Requests

If the user asks to view past reports (e.g., "看看之前的AI日报", "show past AI reports"),
list the files in `reports/` directory and let the user choose which to view.

## Report Format

Reports are stored in:
```
~/.codebuddy/skills/github-ai-discover/reports/YYYY-MM-DD.md     (Markdown)
~/.codebuddy/skills/github-ai-discover/reports/YYYY-MM-DD.docx   (Word)
```

Each report contains:
- Date range and generation timestamp
- Min stars threshold and total project count
- For each project: name, URL, description, README overview excerpt, stars, forks, language, topics

## Resources

### scripts/

- **fetch_ai_projects.py** — Core Python script that queries GitHub Search API via `gh api`,
  merges results from multiple queries, deduplicates, filters, and generates a Markdown report.
  - Requires `gh` CLI installed and authenticated.
  - Runs 6 search queries covering: AI+ML, LLM, deep learning, generative AI, CV/NLP/RL, and general AI keywords.
  - Searches projects created within the last 30 days by default.

### reports/

- Auto-generated daily Markdown report files. Not loaded into context — opened via `open_result_view`.
