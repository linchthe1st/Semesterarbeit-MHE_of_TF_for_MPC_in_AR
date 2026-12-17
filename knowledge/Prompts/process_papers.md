# Task: Process the next five publications

Use the literature MCP server to extend the existing
Obsidian knowledge base.

## Selection

- List all indexed publications using the MCP server.
- Match their filenames to citation keys in references.bib.
- Identify the publication type using BibTeX metadata.
- Distinguish between papers, books and book chapters.
- Check knowledge/Papers/ and knowledge/Books/ for existing notes.
- Select the next five unprocessed publications.
- Skip publications that have already been processed.
- Report ambiguous publication types or missing citation keys.

## Processing Strategy

### Scientific Papers

For each paper:

1. Retrieve the document outline and relevant original sections.
2. Follow the template in knowledge/Templates/Paper.md.
3. Extract research objectives and contributions.
4. Extract methodology, mathematical formulations and assumptions.
5. Identify models, inputs, measurements and estimated parameters.
6. Include quantitative results and experimental conditions.
7. Extract limitations and future research directions.
8. Preserve relevant equations and define their variables.
9. Provide page references for all scientific findings.
10. Save the note as knowledge/Papers/<citekey>.md.
11. Set its review status to unreviewed.

### Books

If the publication is a book:

- Follow knowledge/Prompts/process_books.md instead of
  the scientific paper workflow.
- Start by retrieving the document outline.
- Never retrieve the entire book.
- Create or update its Overview.md.
- Process at most three relevant chapters or subsections.
- Store notes under knowledge/Books/<citekey>/.
- Record processed and remaining chapters in Overview.md.
- Count the book as one publication towards the batch limit.

### Individual Book Chapters

For individually indexed book chapters:

- Follow the scientific paper workflow where applicable.
- Adapt the extraction to theoretical content.
- Do not require experimental results or research contributions
  if they are not applicable.
- Store the note under knowledge/Books/<citekey>/.

## Research Relevance

Prioritize knowledge relevant to the seminar paper,
particularly:

- Vehicle dynamics
- Tire modeling
- Tire-road friction estimation
- State and parameter estimation
- Recursive Least Squares
- Moving Horizon Estimation
- Model Predictive Control
- Observability and identifiability
- Autonomous racing

## Scientific Accuracy

- Follow all instructions in AGENTS.md.
- Verify claims against original publications via MCP.
- Use only the provided literature.
- Never fabricate information, equations or page numbers.
- Explicitly indicate missing or uncertain information.
- Distinguish published findings from interpretations.
- Preserve source references and valid BibTeX keys.

## Token Efficiency

- Retrieve only relevant sections.
- Avoid redundant retrieval of previously retrieved content.
- Exclude images unless scientifically necessary.
- Use existing notes to maintain consistent terminology.
- Avoid lengthy quotations.
- Never retrieve entire textbooks.

## File Management

- Save each completed note immediately.
- Do not overwrite completed or manually reviewed notes.
- Do not create Concept Notes yet.
- Do not modify LaTeX files or original publications.

## Execution

Process publications sequentially.
Continue without requesting intermediate confirmation.
Stop after five publications have been processed or attempted.

## Final Report

Report:
- Successfully processed publications
- Publication types
- Processed book chapters
- Remaining book chapters
- Failed publications and reasons
- Information requiring manual verification
- Number of remaining unprocessed publications