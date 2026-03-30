---
description: Convert a PDF into a structured markdown report
argument-hint: <pdf-file-path>
allowed-tools: [Read, Write]
---

# PDF to Report

Convert the PDF at the following path into a structured report: $ARGUMENTS

Follow the PDF skill report conversion workflow:
1. Read the PDF using the Read tool
2. Restructure the content into a clean report with: Executive Summary, Background/Context, Main Content, Key Data and Findings, Conclusions and Recommendations
3. Output as well-formatted markdown
4. Optionally save the report as a .md file if the user requests it
