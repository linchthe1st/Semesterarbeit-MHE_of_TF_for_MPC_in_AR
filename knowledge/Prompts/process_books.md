# Task: Process a scientific textbook efficiently

## Objective

Extract structured knowledge from one indexed textbook
while minimizing context consumption.

## Phase 1: Book Overview

- Identify the book and its BibTeX citation key.
- Retrieve its document outline using the literature MCP server.
- Create knowledge/Books/<citekey>/Overview.md.
- Record bibliographic information and chapter structure.
- Classify chapters according to their relevance:
  - High relevance
  - Medium relevance
  - Low relevance

Evaluate relevance with respect to the research objectives
and the existing seminar paper outline.

## Phase 2: Targeted Knowledge Extraction

- Select up to three highly relevant chapters or subsections.
- Retrieve only the required sections via MCP.
- Create an individual note for each selected chapter.
- Extract:
  - Fundamental definitions
  - Mathematical formulations
  - Variables and notation
  - Assumptions
  - Theoretical relationships
  - Relevant methods
  - Limitations
- Include precise source and page references.
- Link relevant existing Concept Notes.

## Token Efficiency

- Never retrieve the entire book.
- Do not use get_document for textbooks.
- Start with the document outline.
- Prefer individual subsections over complete chapters.
- Limit semantic searches to 3–5 results per query.
- Exclude images unless scientifically necessary.
- Avoid retrieving previously processed sections.
- Do not reproduce extensive source passages.
- Save each completed note immediately.

## Constraints

- Follow AGENTS.md.
- Use only indexed scientific literature.
- Verify equations and scientific statements against
  the original source.
- Never invent information or page numbers.
- Distinguish PDF page numbers from printed page numbers.
- Mark all generated notes as unreviewed.
- Do not modify LaTeX files.

## Final Report

- Processed chapters and subsections
- Remaining relevant chapters
- Missing or uncertain information
- Suggested next extraction tasks