# Build

Builds a complete, working app, tool, game or page from a plain-English description, delivered as a **single artifact**, then logs it to the `Artifacts` tab. This file also covers logging published links.

## 1. Check it fits an artifact
Artifacts run entirely in the browser, as one file, with no server.
- **Fits:** static pages, games, calculators, quizzes, dashboards on pasted or public data, small tools. Use `localStorage` or in-memory state for persistence.
- **Doesn't fit:** a backend, a database, auth, secret API keys, npm packages beyond what artifacts provide, or a multi-file codebase. Say so in one line, offer the closest artifact-sized version, and suggest Claude Code for the full build. Don't quietly build a weak version.

With no description, ask: "What would you like to build?"

## 2. Pick the stack
- If the owner names a stack, use it.
- Otherwise use **one HTML file** (HTML + CSS + vanilla JS) for most things.
- Use a **React artifact** only when the UI has a lot of state and React genuinely helps.
- CDN libraries are fine when they earn their place: cdnjs for HTML, or what the React artifact environment provides. No build step.

## 3. Design
For any UI, apply the `frontend-design` guidance if it's available: a deliberate aesthetic direction, distinctive type, a considered palette, purposeful motion. Avoid generic AI-startup styling: purple gradients on white, Inter everywhere, card grids by default.

## 4. Build
- Complete and working: no placeholders, no TODOs, no fake data unless the brief asks for sample data.
- Handle errors on anything the user interacts with.
- Readable code:
  - clear names;
  - no nested ternaries;
  - flat logic;
  - comments only where the logic isn't obvious.
- Works on a phone screen as well as a desktop.
- If the description is ambiguous, make a sensible call and mention it in the reply.

Give the artifact a short title.

## 5. Log it
Append a row to `Apex Lists` → `Artifacts`:
- `date` today
- `type` `build`
- `title` the artifact title
- `source_doc_link` blank
- `artifact_link` blank
- `notes` `<one-line description> · unpublished`

## 6. Reply
```
Built: <title>
Stack: <stack>
How it works: <2–3 lines>
Decisions: <any assumptions, or omit>
Logged to Artifacts. To share: Publish, then send me "log link <url>".
```

---

## Artifact log: "log link <url> for <title>"
Claude can't see the link a published artifact gets, so the owner pastes it.
1. Find the row in `Artifacts`:
   - match the title (fuzzy);
   - if no title was given, use the most recent row with an empty `artifact_link`.
2. Set `artifact_link` to the URL and remove `unpublished` from `notes`.
3. Reply: `Logged: <title> → <url>`.

"Show my artifacts" or "what decks have I made" lists the 10 most recent rows: date, type, title, and the link if there is one.
