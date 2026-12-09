# First-use setup

Run this once per user before the first task, when the global agent instructions (Claude Code: `~/.claude/CLAUDE.md`, on Windows `%USERPROFILE%\.claude\CLAUDE.md`) have no section `## sci-text tools`, or have one whose "Set up for" line does not name `sci-text-research`. The skill sci-text-writing writes to the same section; ask only about tools that section does not list yet.

## Steps

1. **Find what is there.** Note the operating system. Check which tools below already work: their MCP tools in this session, `docker`, `uv` and `git` on the path, a Zotero data folder (`~/Zotero`, on Windows `%USERPROFILE%\Zotero`).
2. **Ask once.** Show the table below with a column "found", say what each tool is for, and ask in one question which to install. Recommended ones are preselected; the user can take all, some or none.
3. **Install** the chosen ones by the instructions in [sci-text-tools](https://github.com/Santuzius/sci-text-tools), for the detected operating system. Run the commands yourself where you can; name the steps the user must do (installers, the Zotero plugin dialog). New MCP servers appear only in a new session: say so at the end.
4. **Companion skills.** Show the second table and ask which to install, and which of them to import. Say in the question what importing means: an installed skill loads only when a task matches its description, an imported one is loaded in every session (one `@` line in the global instructions), at the cost of a little context in each session.
5. **Record.** Show the full text of the section (template below) in the question that asks for approval, since the question dialog may be all the user sees, and write it to the global instructions file after the user agrees; extend an existing `## sci-text tools` section instead of adding a second one. Then continue with the task the user asked for.

The user can edit the section at any time; deleting it repeats the setup. Never ask again about a tool listed under "Declined".

## Tools for this skill

| Tool | What for | Recommendation |
|---|---|---|
| SearXNG MCP (`searxng_web_search`, `web_url_read`) | Second search engine that reaches publisher pages; `site:` queries; reading static pages and PDFs verbatim | recommended |
| arXiv MCP (`download_paper`, `read_paper_section`, `get_paper_latex_section`, `citation_graph`) | Preprints by arXiv ID: full text, LaTeX source by section, references | recommended |
| web-renderer (`render_page`) | Publisher and documentation pages that need JavaScript, pagination or a click; PDFs behind links | recommended |
| Zotero | Holds the PDFs; its `.bib` export leads to them; takes new sources | recommended |
| Zotero MCP plugin | Search the Zotero library from the agent, also for sources not yet in the project's `.bib` | optional; searching the storage folder works without it |
| fetcher MCP (`fetch_url`) | Quick read of a single JavaScript page | optional; web-renderer covers more |

SearXNG, arXiv and fetcher need Docker; web-renderer needs uv and git. web-renderer passes bot checks (Cloudflare) only on Linux, through its agent browser.

## Companion skills

| Skill | What for | Recommendation |
|---|---|---|
| temp-files-management | Where downloaded papers and text extractions go | recommended, import |
| do-not-reinvent-the-wheel | Verify facts about versions and tools; negative claims need evidence | recommended, import |
| common-sense-communication | Short answers, one question at a time | recommended, import |
| sci-text-writing | Checking the text against the sources found here | recommended as a skill |

Install: `git clone https://github.com/Santuzius/<name>-skill.git ~/.claude/skills/<name>`. Import: a heading and the import line in the global instructions, for example `## Scratch files` followed by `@~/.claude/skills/temp-files-management/SKILL.md`.

## Section to write

```markdown
## sci-text tools
Set up for: sci-text-research (2026-12-09). Edit freely; delete this section to run the setup again.
- SearXNG MCP: second search engine beside the built-in one; publisher pages, `site:` queries, `web_url_read` for static pages and PDFs.
- arXiv MCP: preprints by ID; full text, LaTeX by section, citation graph.
- web-renderer (`render_page`): pages that need JavaScript, pagination or clicks. No agent browser on this machine: when it returns a bot-check page, tell the user to open the URL in their own browser.
- Zotero: PDFs in `C:\Users\…\Zotero\storage`; project bibliographies carry the paths in their `file` fields.
Declined: Zotero MCP plugin, fetcher MCP.
```

Write one line per installed tool with what it is for, the actual paths found, and the bot-check line only where web-renderer has no agent browser (anywhere but Linux with agent-browser).
