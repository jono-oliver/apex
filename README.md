# Apex: a personal executive assistant for claude.ai

Apex turns a claude.ai Project into a personal assistant you can use from the web or the Claude mobile app, with no local machine or server running. It keeps your todo and shopping lists, gives you a morning briefing, researches topics, builds slide decks and small apps as artifacts, and can prospect local businesses and draft outreach emails, using a swappable outreach profile for each type of business.

All data lives in your own Google Drive. This repo is only instructions: there's no code to run.

## How it works

- **This repo is synced into a claude.ai Project** as project knowledge. `project/instructions.md` sets the persona and rules and routes each request to a workflow in `workflows/`.
- **Your personal details** (name, email, business, towns, timezone) go only in the Project's private custom instructions, never in this repo.
- **Connectors do the work:** Google Drive for storage, Gmail for email (drafts only, never sends), Google Calendar, and web search.

| You say | Workflow | Result |
|---|---|---|
| "add milk x2 @tesco", "remind me to call the bank by friday !high", "done 2" | `lists.md` | Rows in the `Apex Lists` Sheet |
| "morning briefing" | `briefing.md` | Calendar, important email, open lists, action list |
| "research <topic>" | `research.md` | Google Doc in `Apex/Research/` |
| "make a presentation on <topic>" | `presentation.md` | Reveal.js deck artifact, logged to the `Artifacts` tab |
| "build a pomodoro timer" | `build.md` | Working HTML/React artifact, logged |
| "/prospect-trade plasterers" | `trade-outreach.md` + profile | Rows in the `Prospects` Sheet + a run report Doc |
| "/outreach <business>" | `trade-outreach.md` | Personalised Gmail draft |

Slash-style shortcuts (`/todo`, `/shop`, `/briefing`, `/research`, `/presentation`, `/build`, `/prospect-trade`, `/outreach`, `/task-reminder`) are plain text that the routing table recognises. They aren't real commands, so natural language works just as well.

## Setup

1. **Fork or clone this repo** to your GitHub account.
2. **Create a Project** on claude.ai called "Apex".
3. **Custom instructions:** copy the block from [config.example.md](config.example.md) into the Project's custom instructions and fill in your details.
4. **Add knowledge:** in the Project, choose Add content → GitHub, pick your repo, and select the `project/` and `workflows/` folders.
5. **Connectors:** enable Google Drive, Gmail, Google Calendar and web search for the Project's chats.
6. **First run:** in a Project chat, say "add test item to my todo list". Apex creates the `Apex` folder and the `Apex Lists` Sheet. Then "done 1".

## Updating

Edit a file, push it to GitHub, then press sync on the GitHub source in the Project. New chats pick up the change.

## Repo layout

```
project/instructions.md        Persona, rules, routing table, Drive data model
workflows/
  lists.md                     Todo + shopping lists
  briefing.md                  Morning briefing
  research.md                  Research → Google Doc
  presentation.md              Research Doc → Reveal.js deck artifact
  build.md                     Description → app artifact; artifact link log
  trade-outreach.md            Outreach engine: prospect businesses, draft pitch emails
  references/
    sheets.md                  Sheet schemas (Apex Lists, Prospects)
    design-brief.md            Visual spec for decks
    outreach-profiles/         Who to target, how to qualify and what to pitch, one file per business type
      web-design.md            Websites for local trades (default)
      erp-iso.md               Cloud ERP, ISO and AI consultancy for manufacturing SMEs
config.example.md              Template for the Project custom instructions
```

## Limits

- **Only inside the Project:** Apex works only in chats started inside the Apex Project.
- **It doesn't message you first:** claude.ai chats can't start on their own. For a scheduled briefing, use a scheduled task that runs `briefing.md`.
- **Builds are single-file artifacts:** anything needing a server, a database or a multi-file codebase belongs in Claude Code.
- **Gmail:** Apex only ever creates drafts. It never sends.
