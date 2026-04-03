# GitHub AI Discover

> A CodeBuddy skill for discovering trending AI-related projects on GitHub.
> Searches GitHub for newly created, high-quality AI/ML/LLM projects and generates structured reports in both Markdown and Word formats.

## Features

- **Multi-domain search**: 6 query groups covering AI/ML, LLM, Deep Learning, Generative AI, CV/NLP/RL, and general AI keywords
- **Quality filtering**: Defaults to 500+ stars, excludes forks
- **Auto date range**: Scans projects created within the last 30 days
- **README crawling**: Fetches the first paragraph of each project's README via GitHub API
- **Dual output**: Generates both `.md` (Markdown) and `.docx` (Word) reports
- **GitHub API authentication**: Uses `gh` CLI token for higher rate limits

## Prerequisites

| Requirement | Description |
|-------------|-------------|
| Python 3.8+ | Script runtime |
| python-docx | Word document generation (`pip install python-docx`) |
| GitHub CLI (`gh`) | Used to extract authentication token |
| `gh auth login` | Must be authenticated to a GitHub account |

## Installation

### 1. Install as a CodeBuddy Skill

Copy the `github-ai-discover` folder to your CodeBuddy skills directory:

```
~/.codebuddy/skills/github-ai-discover/
```

### 2. Install Python Dependencies

```bash
pip install python-docx
```

### 3. Authenticate GitHub CLI

```bash
gh auth login
```

Follow the prompts to authenticate with your GitHub account.

## Usage

### Command Line

```bash
python scripts/fetch_ai_projects.py [OPTIONS]
```

**Options:**

| Option | Default | Description |
|--------|---------|-------------|
| `--date` | today | Target end date `YYYY-MM-DD` (searches 30 days before this date) |
| `--min-stars` | 500 | Minimum star count threshold |
| `--top` | 20 | Maximum number of projects to include |
| `--output` | auto | Custom output file path (default: `reports/YYYY-MM-DD.md`) |

**Examples:**

```bash
# Default: last 30 days, >=500 stars, top 20
python scripts/fetch_ai_projects.py

# Custom date range endpoint
python scripts/fetch_ai_projects.py --date 2026-04-01

# Lower star threshold for more results
python scripts/fetch_ai_projects.py --min-stars 100

# More projects
python scripts/fetch_ai_projects.py --top 50

# Custom output path
python scripts/fetch_ai_projects.py --output ./my-report.md
```

### CodeBuddy Skill Triggers

The skill activates when you say things like:

- "今天有什么新 AI 项目"
- "GitHub AI trending"
- "看看最近有什么好的 AI 开源项目"
- "AI 日报" / "AI daily report"
- "new AI projects on GitHub"

## Output

Reports are saved to `reports/` directory:

| File | Format | Description |
|------|--------|-------------|
| `YYYY-MM-DD.md` | Markdown | Structured report with tables and links |
| `YYYY-MM-DD.docx` | Word | Formatted document with styled tables |

Each project entry includes:

- Project name with clickable GitHub URL
- Description
- README overview excerpt (first paragraph)
- Stars, Forks, Language
- Topics tags

## Project Structure

```
github-ai-discover/
├── README.md                          # This file
├── SKILL.md                           # CodeBuddy skill definition
├── .gitignore                         # Git ignore rules
├── scripts/
│   └── fetch_ai_projects.py           # Core script
└── reports/                           # Generated reports (gitignored)
    └── YYYY-MM-DD.md
    └── YYYY-MM-DD.docx
```

## How It Works

1. **Authentication**: Extracts GitHub token from `gh auth token`
2. **Search**: Runs 6 parallel GitHub Search API queries across AI sub-domains
3. **Merge & Deduplicate**: Combines results, removes duplicates by repo full_name
4. **Filter**: Removes forks and projects below the star threshold
5. **Sort**: Ranks by star count (descending)
6. **Enrich**: Fetches README first paragraph for each project via GitHub API
7. **Export**: Generates both Markdown and Word reports

## License

MIT
