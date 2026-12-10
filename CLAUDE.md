# Apex repo: maintenance notes

This repo is the source for a claude.ai Project. It's synced into the Project as knowledge. Nothing here runs locally.

- `project/instructions.md` is loaded by the Project and routes requests to `workflows/*.md`. When you add a workflow, add a row to its routing table and to the README table.
- Outreach is profile-driven: `workflows/trade-outreach.md` is the generic engine, and each business type gets a file in `workflows/references/outreach-profiles/` with the same sections (Offer, Targets, Search, Qualification, Fit signals, Contact, Pitch, Profile rules). A new client means a new profile, not changes to the engine.
- Keep the Sheet schemas in `workflows/references/sheets.md` as the single source of truth. Workflows link to it rather than repeating columns.
- **No personal data in tracked files.** No names, emails, business names, towns, phone numbers or real prospect data. Refer to "the owner", "the business" and "the default towns": the real values live in the Project's custom instructions (template: `config.example.md`).
- `private/` is gitignored. It holds the archived Obsidian vault and the legacy Claude Code setup (agents, commands, skills).
- Keep knowledge files lean so the whole Project fits in context. No sample data, no vendored skills.
- Before committing, check the tracked files for personal strings:
  `git ls-files | xargs grep -inE "<your name>|<your email>|<your business>|<your towns>"`
