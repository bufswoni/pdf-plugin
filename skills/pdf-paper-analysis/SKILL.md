---
name: pdf-paper-analysis
description: This skill should be used when the user wants to analyze an academic paper or research paper in PDF format, asks to "analyze a paper", "review a research paper", "critique a paper", "extract methodology from a paper", "summarize findings", "evaluate research quality", or discusses academic literature. Provides structured academic paper analysis.
---

# PDF Paper Analysis Skill

This skill provides deep, structured analysis of academic and research papers in PDF format.

## When This Skill Applies

- User provides a PDF that is a research paper, journal article, thesis, or conference paper
- User asks for academic paper analysis, critique, or review
- User wants to extract methodology, findings, or contributions from a paper
- User wants to evaluate the quality or validity of a paper
- User is doing literature review and needs structured summaries

## Analysis Framework

### `/pdf-paper` — Full Academic Paper Analysis

Read the paper and produce a comprehensive structured analysis:

#### 1. Bibliographic Information
- Title, authors, institution, journal/conference, year, DOI (if present)

#### 2. Research Overview
- **Research Question / Objective**: What problem does this paper address?
- **Motivation**: Why is this problem important?
- **Main Contribution**: What does this paper add to the field?

#### 3. Methodology
- **Study Design**: experimental, survey, theoretical, simulation, case study, etc.
- **Data**: dataset used, sample size, data collection method
- **Methods/Algorithms**: key techniques applied
- **Evaluation Metrics**: how results are measured
- **Limitations acknowledged by authors**

#### 4. Results & Findings
- Key quantitative results (tables, numbers, benchmarks)
- Key qualitative findings
- Comparison with baselines or prior work

#### 5. Discussion & Conclusions
- Authors' interpretation of results
- Claimed significance and implications
- Future work suggested

#### 6. Critical Evaluation
- **Strengths**: what the paper does well
- **Weaknesses**: gaps, potential flaws, unsupported claims
- **Reproducibility**: is there enough detail to replicate?
- **Novelty**: how original is the contribution?

#### 7. Relevance & Context
- Related work and how this paper fits the broader field
- Who would benefit from reading this paper

## Output Format

Present the analysis in clear sections using the framework above. Use markdown headers, bullet points, and tables where appropriate. Keep critical evaluation balanced and evidence-based — cite specific sections of the paper when making evaluative claims.

## Important Notes

- Base all analysis strictly on the paper's content
- Distinguish between what the authors claim and your evaluation
- Note if key sections (e.g., methodology, limitations) are missing or underdeveloped
- For non-English papers, note the language and work from the content as-is
