---
description: Extract data (tables, numbers, entities) from a PDF file
argument-hint: <pdf-file-path> [what-to-extract]
allowed-tools: [Read]
---

# PDF Data Extraction

Extract data from the PDF at the following path: $ARGUMENTS

Follow the PDF skill extraction workflow:
1. Read the PDF using the Read tool
2. Identify and extract: tables (as markdown), numbers/statistics, named entities, key terms/definitions
3. Present all extracted data clearly with context and page references where possible
