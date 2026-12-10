# Lists: todo and shopping

Manages the owner's todo and shopping lists in the `Apex Lists` Sheet (tabs `Todo` and `Shopping`, schemas in `references/sheets.md`). Follow the file rules in `project/instructions.md`.

There are no weekly files: the current list is every row with status `open`. Items stay open until marked done or bought, so nothing needs carrying forward.

## 1. Pick the list

- `/todo` → todo. `/shop` → shopping. Don't re-detect.
- Purchase language (buy, groceries, shopping, `@store`, quantities) → shopping.
- Action or reminder language (task, remind me, done, due, `by <date>`) → todo.
- "What's on my lists", "what's outstanding", `/task-reminder` → **snapshot** (both lists, read-only).

## 2. Pick the operation

| Operation | Todo | Shopping |
|---|---|---|
| Show | empty, "show todos", "what's on my list" | empty, "what do I need to buy" |
| Add | any new task text | any new item text |
| Mark one | `done <N>` / `done <text>` | `bought <N>` / `bought <text>` |
| Mark all | `clear` | `clear` |
| Tidy | — | `clear bought` |

## Display order (used for numbering)

Open rows, grouped by section, then by `id` ascending:
- **Todo:** section is `category`. `General` first, then other categories in order of their lowest `id`.
- **Shopping:** section is `store` if set, else `category`, else `General`. `General` first, then the rest in order of their lowest `id`.

Number open items 1, 2, 3… straight through all sections. `done N` and `bought N` always mean this numbering, worked out fresh from the Sheet at the time of the request (not from an earlier message).

## Add

### Todo: parse in this order
1. **Priority:** `!high` → `high`, `!low` → `low`. Strip the token.
2. **Category:** `#word` → `Word`. Strip the token.
3. **Due:** `by <date reference>` (e.g. "by friday", "by 3 Jan") → resolve to a date in the owner's timezone, picking the next occurrence. Strip the phrase.
4. Remaining text, trimmed, is the `task`.

Append a row: new `id`, `added` = today, `status` = `open`.

Reply: `Added: "<task>"` plus `· high`/`· low`, `· due Fri 12 Dec`, `· #Category` where set. Then `N open.`

### Shopping: parse each item
Commas separate multiple items (`milk, eggs, bread`). For each one:
1. **Quantity:** leading `2x ` or trailing ` x2` → `qty` = 2. Strip the token.
2. **Store:** `@word` → `Word`. Strip it. A store given once applies to every item in that message unless an item names its own.
3. **Category:** `#word` → `Word`. Strip it.
4. Remaining text is the `item`.

Append all rows in one write. Reply with one line per item: `Added: "<item> (x2)" · Tesco`. Then `N to get.`

If the same item is already open (case-insensitive, same store), don't add a duplicate. Increase `qty` if one was given, otherwise say it's already on the list.

## Mark one

- **Number:** use the display order above. If N is out of range: `No item N. You have M open.` and stop.
- **Text:** fuzzy-match against open items and pick the closest. No reasonable match → `No matching item.` and show the list.
- Set `status` to `done` + `done_at` (todo), or `bought` + `bought_at` (shopping), to today.

Reply: `Done: "<task>"` or `Bought: "<item>"`, then the count left.

## Mark all (`clear`)

Set every open row to `done` / `bought` with today's date. Reply `Cleared N items.` If none were open: `Nothing to clear.`

## Tidy (`clear bought`, shopping only)

Set every `bought` row to `archived`. Reply `Archived N bought items.` (Rows are kept so history isn't lost.)

## Show

### Todo
```
**Todo** (N open)
**General**
1. 🔴 Call the bank · due Fri 12 Dec
2. Book MOT
**Work**
3. 🔵 Update portfolio
```
Use 🔴 for high and 🔵 for low. Mark overdue items `· overdue`. If nothing is open: `All clear on todos ✓`.

### Shopping
```
**Shopping** (N to get)
**General**
1. Bread
**Tesco**
2. Milk (x2)
```
If nothing is open: `Nothing on the shopping list ✓`.

## Snapshot (read-only)

Used by `/task-reminder`, `/briefing` and "what's outstanding". Read both tabs and change nothing.

```
**Open todos** (N)
1. 🔴 Call the bank · due Fri 12 Dec
2. Book MOT

**Shopping** (N)
- Milk (x2) · Tesco
- Bread
```
- Todos use the display-order numbering. Shopping is a flat list, with the store or category added after ` · ` (none for General).
- If both lists are empty, reply only: `Nothing outstanding. All clear ✓`
- If the Sheet doesn't exist yet, treat both lists as empty and don't create it.
