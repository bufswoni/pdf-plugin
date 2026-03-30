---
name: pdf
description: This skill should be used when the user wants to work with a PDF file, asks to "read a PDF", "summarize a PDF", "extract data from PDF", "compare two PDFs", "convert PDF to report", or asks questions about PDF content. Handles general PDF tasks including reading, summarizing, data extraction, comparison, and Q&A.
---

# PDF Skill

This skill handles general PDF file tasks: reading, summarizing, extracting data, comparing documents, and answering questions about PDF content.

## When This Skill Applies

- User provides a PDF file path and wants to understand its content
- User asks to summarize a PDF
- User wants to extract specific data (tables, numbers, lists) from a PDF
- User wants to compare two PDF documents
- User wants to convert PDF content into a structured report
- User asks questions about what's inside a PDF

## How to Handle PDFs

Always use the `Read` tool to read PDF files. Claude Code natively supports reading PDF files.

## Workflow by Task Type

### 1. Summarize PDF (`/pdf-summary`)
1. Read the PDF with the `Read` tool
2. Identify: document type, main topic, key sections
3. Produce a structured summary:
   - **Document Overview**: type, purpose, length
   - **Key Points**: 5–10 bullet points
   - **Main Findings/Arguments**: core message
   - **Conclusion**: what the document concludes or recommends

### 2. Extract Data (`/pdf-extract`)
1. Read the PDF
2. Identify extraction targets based on user request:
   - Tables → reproduce as markdown tables
   - Numbers/statistics → list with context
   - Named entities (people, orgs, dates) → categorized list
   - Key terms/definitions → glossary format
3. Present extracted data clearly, noting page references when possible

### 3. Compare PDFs (`/pdf-compare`)
1. Read both PDFs
2. Compare across dimensions:
   - **Content**: overlapping topics, unique content in each
   - **Structure**: how each is organized
   - **Conclusions/Positions**: agreements and disagreements
   - **Data/Evidence**: what each document uses to support claims
3. Present as a comparison table + narrative summary

### 4. Convert to Report (`/pdf-report`)
1. Read the PDF
2. Restructure content into a clean report:
   - Executive Summary
   - Background/Context
   - Main Content (organized by theme)
   - Key Data and Findings
   - Conclusions and Recommendations
3. Output as well-formatted markdown

### 5. PDF Q&A (`/pdf-qa`)
1. Read the PDF
2. Answer the user's specific question based solely on document content
3. Quote or reference relevant sections
4. If the answer is not in the document, say so clearly

## Important Notes

- Always read the full PDF before responding
- Cite page numbers or sections when referencing specific content
- If the PDF is very long, note which sections were most relevant
- Do not invent or assume content not present in the PDF
