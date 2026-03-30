# PDF Plugin for Claude Code

A Claude Code plugin for working with PDF files — summarizing, extracting data, comparing documents, generating reports, answering questions, and analyzing academic papers.

## Features

| Command | Description |
|---|---|
| `/pdf-summary <file>` | Summarize a PDF |
| `/pdf-extract <file> [what]` | Extract tables, data, entities from a PDF |
| `/pdf-compare <file1> <file2>` | Compare two PDFs side by side |
| `/pdf-report <file>` | Convert a PDF into a structured markdown report |
| `/pdf-qa <file> <question>` | Ask a question about a PDF |
| `/pdf-paper <file>` | Deep academic paper analysis |

## Installation

### From a local directory

```bash
claude plugin install /path/to/pdf-plugin --scope user
```

### From GitHub (after publishing)

```bash
claude plugin install github:<your-username>/pdf-plugin
```

## Usage Examples

```
/pdf-summary ~/Documents/report.pdf

/pdf-extract ~/Documents/data.pdf tables and statistics

/pdf-compare ~/Documents/v1.pdf ~/Documents/v2.pdf

/pdf-report ~/Documents/meeting-notes.pdf

/pdf-qa ~/Documents/contract.pdf "What is the termination clause?"

/pdf-paper ~/Documents/research-paper.pdf
```

## Skills Included

- **pdf**: General PDF tasks (summary, extraction, comparison, report, Q&A)
- **pdf-paper-analysis**: Structured academic paper analysis with critical evaluation

Skills are automatically triggered by Claude when relevant — you don't need to invoke them manually.

## Publishing to GitHub

1. Create a new GitHub repository named `pdf-plugin`
2. Push this directory to the repository
3. Users can then install with:
   ```bash
   claude plugin install github:<your-username>/pdf-plugin
   ```

## Plugin Structure

```
pdf-plugin/
├── .claude-plugin/
│   └── plugin.json        # Plugin metadata
├── skills/
│   ├── pdf/
│   │   └── SKILL.md       # General PDF skill
│   └── pdf-paper-analysis/
│       └── SKILL.md       # Academic paper analysis skill
├── commands/
│   ├── pdf-summary.md
│   ├── pdf-extract.md
│   ├── pdf-compare.md
│   ├── pdf-report.md
│   ├── pdf-qa.md
│   └── pdf-paper.md
└── README.md
```
