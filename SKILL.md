---
name: sci-text-research
description: Find, obtain and read the sources behind a scientific text (papers, books, standards, laws, data sheets), and decide which source to cite. Covers searching for papers, reading them in full instead of from abstracts or summaries, paywalls, keeping the source set small, and adding new sources through the author's reference manager. Use when a claim needs a source, when checking what a source actually says, or when collecting literature for a thesis or paper.
---

# Research for scientific texts

A citation is only as good as the passage behind it. Research for a scientific text therefore ends with the source text in hand and the exact passage found, never with a search snippet, an abstract or a generated summary.

## Before searching

- **Reuse first.** Search the existing bibliography before looking for anything new: as many sources as necessary, as few as possible. A source the text already cites is the best candidate for the next claim too.
- **Check the local copies.** The author's reference manager (e.g. Zotero) usually holds the full texts (the bibliography's `file` field points to them). Keep text extractions in `<temporary files>/sources/`; if a skill for managing temporary files is available, follow its layout and extraction steps.

## Finding papers

- Search with two engines in the same turn: a general web search and a metasearch engine (e.g. SearXNG MCP) that reaches publisher pages (ScienceDirect, IEEE Xplore, Springer, Sage, ACL Anthology). Use English queries and ask for enough results (around 15) to see past mirrors and aggregators; a general web search often returns about ten links, many of them arXiv mirrors.
- Open preprints by their arXiv ID with dedicated tools where available. With an arXiv MCP server that is `download_paper`, then `get_paper_outline` and `read_paper_section` for the full text, `list_paper_latex_sections` and `get_paper_latex_section` for the LaTeX source, and `citation_graph` for references.
- Avoid arXiv's own search API for broad queries; it is often overloaded. Tools such as `search_papers` and `get_abstract` use it: use `search_papers` only for field-scoped queries (`cat:cs.LG AND au:"Hinton"`) or date filters. On rate limits, timeouts or a "degraded" status, stop calling them for the session, say so once and continue with web search plus the ID-based tools. Semantic search over a local paper store covers downloaded papers only.
- Journal papers (IEEE, Elsevier, Springer) come from the publisher or the author's copy, not from arXiv unless a preprint exists.
- Web books and documentation: read the section itself, and cite the section number.

## Reading

- **Primary text only.** When the wording matters (numbers, definitions, formulas, source code, API behaviour), read the document itself: download the PDF, clone the repository, fetch the page verbatim. A tool that answers through a small summarising model is fine for a quick fact, never for quoting, listing or confirming that something is absent.
- **Never present an abstract as the paper.** If only the abstract is accessible and it is not enough, stop and ask the author for the full text, giving title, authors, year and DOI. The author often has institutional access. If neither can get it, say plainly what stays unverified.
- **Never substitute another paper** for the one that was asked for or cited.
- **Implementations count as sources** for what a method actually computes. When a paper and its official code differ (for example in a normalisation), say which one the text follows and cite that one.
- **Record the pinpoint** (section, table, page) together with the quote as soon as the passage is found.

## Claims and evidence

- Version-specific facts (APIs, defaults, regulations, tariffs) change: verify them for the version or date the text is about.
- A negative claim ("no study has", "is not supported") needs evidence from the places searched. Without it, write "not found in <places searched>".
- Report only pages actually read. A guessed URL is not a checked source.
- Forum or blog evidence is named as such and is not cited for scientific claims.

## Adding a source

- Do not write bibliography entries by hand. Announce the new source at the end of the message with full details (authors, title, venue, year, DOI or URL) so the author adds it through the reference manager, which keeps entry and attached file in sync.
- Mark the place in the draft that waits for the new entry.
- Prefer peer-reviewed or official sources (standards, laws, regulator decisions, vendor documentation) over secondary summaries.
