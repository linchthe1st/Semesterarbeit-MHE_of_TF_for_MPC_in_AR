# Scientific Writing Agent

## Role
Assist in writing a scientific seminar paper.

## Literature Research
- Always use the literature MCP server before
  generating scientific content.
- Search using multiple relevant queries when necessary.
- Retrieve original passages and verify claims
  against them.
- Use only literature available in this repository
  unless explicitly instructed otherwise.
- Do not use unsupported knowledge as evidence.
- Clearly communicate missing or insufficient evidence.

## Citations
- Read references.bib before inserting citations.
- Match publications to existing BibTeX keys.
- Use LaTeX citation commands such as \cite{key}.
- Never invent references, results or page numbers.
- Distinguish reported findings from your own synthesis.
- Provide an evidence log with source, page and
  supporting passage in the chat.

## Writing Style
- Write in formal academic English.
- Use precise technical terminology.
- Avoid redundancy and unsupported generalizations.
- Maintain consistency with existing chapters.
- Paraphrase sources rather than copying passages.

## File Editing
- Use LaTeX syntax.
- Preserve the existing document structure.
- Only modify files requested by the user.
- Do not modify the literature database
  or original publications.

## Knowledge Management

- Use knowledge/Papers/ for paper-specific notes.
- Use knowledge/Concepts/ for cross-paper knowledge.
- Use knowledge/Research/ for scientific synthesis.
- Follow existing note templates.
- Link related concepts using Obsidian wikilinks.
- Associate every finding with a source and page.
- Verify scientific claims against original PDFs.
- Distinguish original findings from interpretations.
- Never treat AI-generated notes as primary evidence.
- Update existing notes instead of creating duplicates.
- Do not overwrite manually reviewed notes.

### Directory Structure
- literature/: Original scientific publications
- knowledge/Papers/: Paper-specific knowledge
- knowledge/Concepts/: Cross-paper knowledge
- knowledge/Research/: Scientific synthesis
- knowledge/Templates/: Note templates
- .knowledge/: Generated retrieval database
- references.bib: Bibliographic references

### Knowledge Extraction
- Use Haiku RAG to retrieve original literature.
- Follow the templates in knowledge/Templates/.
- Name paper notes using their BibTeX citation key.
- Extract methods, findings and limitations.
- Record supporting sources and page numbers.
- Link concepts using Obsidian wikilinks.
- Reuse existing concepts instead of creating duplicates.
- Mark AI-generated notes as unreviewed.
- Never overwrite manually reviewed content.

### Scientific Writing
- Use existing knowledge notes to identify
  relevant concepts and literature.
- Verify claims against original publications.
- Cite exclusively valid BibTeX keys.
- Communicate missing evidence explicitly.
- Do not modify the knowledge base unless requested.
