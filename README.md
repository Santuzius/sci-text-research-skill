# sci-text-research

An agent skill for finding, obtaining and reading the sources behind a scientific text. The agent reuses the existing bibliography first, searches papers with a general and a metasearch engine, opens preprints by their arXiv ID, reads full texts instead of abstracts or generated summaries, asks you for paywalled papers, and announces new sources for your reference manager instead of editing the bibliography by hand.

Written for Claude Code; the `SKILL.md` format is also read by other agents.

Companion skills: [sci-text-writing](https://github.com/Santuzius/sci-text-writing-skill) checks the text against the sources, [temp-files-management](https://github.com/Santuzius/temp-files-management-skill) defines where downloaded papers and text extractions go.

## Tools and first use

On its first use the skill asks which tools you want, helps install them and records the choice with the purpose of each tool in your global agent instructions (`~/.claude/CLAUDE.md`), so it does not ask again; see [setup.md](setup.md). The tools and their installation for Linux, macOS and Windows are in [sci-text-tools](https://github.com/Santuzius/sci-text-tools): SearXNG and arXiv MCP servers, web-renderer for pages that need JavaScript, and Zotero. Without them the skill falls back to the agent's built-in web search and fetch.

## Installation

Clone the repository into the skills folder of your agent, under the skill's name:

```sh
git clone https://github.com/Santuzius/sci-text-research-skill.git ~/.claude/skills/sci-text-research
```

For a single project, use `<project>/.claude/skills/sci-text-research` instead. Start a new session and check that `sci-text-research` appears in `/skills`.

A symbolic link from `~/.claude/skills/sci-text-research` to a clone elsewhere also works in recent Claude Code CLI versions, but discovery of linked skills has varied between versions and is reported not to work in the desktop app. If the skill does not appear, clone or copy it instead.

## License

MIT, see [LICENSE](LICENSE).
