# Sheet schemas

All Sheets live in the Apex Drive folder. Row 1 is always the header row, in exactly this column order. Leave empty cells blank (no `N/A`). Dates are `YYYY-MM-DD`.

## Apex Lists → tab `Todo`

```
id | added | task | category | priority | due | status | done_at
```

| Column | Values |
|---|---|
| `id` | Integer: one more than the highest existing `id`. Never reused. |
| `added` | Date added |
| `task` | Task text with modifiers stripped |
| `category` | Capitalised category from `#word`, else `General` |
| `priority` | `high`, `low` or blank |
| `due` | Date from `by <date>`, or blank |
| `status` | `open`, `done`, `archived` |
| `done_at` | Date marked done, or blank |

## Apex Lists → tab `Shopping`

```
id | added | item | qty | store | category | status | bought_at
```

| Column | Values |
|---|---|
| `id` | Integer, as for Todo |
| `added` | Date added |
| `item` | Item text with modifiers stripped |
| `qty` | Integer from `2x` / `x2`, or blank |
| `store` | Capitalised store from `@word`, or blank |
| `category` | Capitalised category from `#word`, or blank |
| `status` | `open`, `bought`, `archived` |
| `bought_at` | Date marked bought, or blank |

## Apex Lists → tab `Artifacts`

```
date | type | title | source_doc_link | artifact_link | notes
```

| Column | Values |
|---|---|
| `date` | Date created |
| `type` | `presentation` or `build` |
| `title` | Artifact title, exactly as shown in the chat |
| `source_doc_link` | Research Doc link (presentations), else blank |
| `artifact_link` | Published link once the owner provides it, else blank |
| `notes` | One line: what it is. Add `unpublished` until a link is logged. |

## Prospects → tab `Prospects`

```
id | name | trade | town | phone | email | website | maps_url | source_url | qualification | status | notes | prospected_at | drafted_at | draft_thread_id
```

| Column | Values |
|---|---|
| `id` | `slug(name)-slug(town)`, e.g. `smiths-plastering-bristol` (see slug rules in `trade-outreach.md`) |
| `qualification` | `no_website`, `social_only`, `has_website`, `unknown` |
| `status` | `prospect`, `ready`, `drafted`, `skipped`, `contacted` |
| `prospected_at` | Date first found |
| `drafted_at` | Date a Gmail draft was created, or blank |
| `draft_thread_id` | Gmail thread ID of the draft, or blank |

Rows are updated in place by matching `id`. Never delete a row.

## Fallback if the Drive connector can't edit Sheets

If cells can't be written, keep the same columns as a Markdown table in a Google Doc of the same name (`Apex Lists`, `Prospects`), one heading per tab, and rewrite the table on each change. Tell the owner once that the fallback is in use.
