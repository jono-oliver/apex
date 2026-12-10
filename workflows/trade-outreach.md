# Trade outreach

A two-pass workflow for the owner's web design business:
1. **Prospect:** find local trade businesses with no website and log them in the `Prospects` Sheet.
2. **Outreach:** draft one personalised website-pitch email per prospect in Gmail. Drafts only, never sent.

The business name, sign-off email and default towns come from the Project instructions. The Sheet schema is in `references/sheets.md`. The pitch copy is in `references/pitch-templates.md`.

## Shared rules

### Slugs
- **ID slug:**
  1. lowercase;
  2. `&` → `and`;
  3. remove apostrophes and punctuation except hyphens;
  4. turn spaces and anything else non-alphanumeric into `-`;
  5. collapse repeated hyphens and trim them from the ends.
  - `id` = slug(name) + `-` + slug(town). Example: `Smith's Plastering` + `Bristol` → `smiths-plastering-bristol`.
- **Trade slug** (run-report names only): lowercase, drop stop words (a, an, the, in, of, about, with, and, for, to), then hyphenate. Example: `painter and decorator` → `painter-decorator`.

### Qualification
| Value | Means |
|---|---|
| `has_website` | Own business domain on the listing or elsewhere (not a social or directory page) |
| `social_only` | Only Facebook, Instagram or a directory profile; no domain of its own |
| `no_website` | No website on the listing and no credible domain found |
| `unknown` | Couldn't verify; needs a manual check |

`no_website` and `social_only` are pitchable. `has_website` is never pitched.

### Status
| Status | Set by | Means |
|---|---|---|
| `prospect` | Prospect | Pitchable, no email found |
| `ready` | Prospect (or outreach `--enrich`) | Pitchable and has an email |
| `drafted` | Outreach | Gmail draft created |
| `skipped` | Prospect / owner | Don't pitch |
| `contacted` | Owner | The owner sent the email |

### Compliance (UK B2B)
- Only business contact addresses found on public listings.
- **Never guess or construct an email address.** Record one only if it's visibly on a fetched page.
- Every email is specific to the business and includes the opt-out line.
- Never fabricate phone numbers or URLs either.

---

## A. Prospect: `/prospect-trade <trade> [--limit N] [--towns "A,B"]`

No Gmail in this pass.

1. **Parse:**
   - trade (required; if missing, ask "Which trade? e.g. plasterers");
   - `--limit` = maximum **new** rows (default 15);
   - `--towns` overrides the default towns.
2. **Load:** open the `Prospects` Sheet, creating it if missing, and index the rows by `id`.
3. **Search each town** with 2–3 queries: `"<trade>" "<town>"`, `"<trade>" "<town>" google maps`, and `"<trade>" "<town>" site:yell.com OR site:checkatrade.com`. Prefer local independents over national chains. Stop once you have `limit` new candidates across all towns.
4. **Evaluate each candidate:**
   - Fetch its listing (Maps, Yell, Checkatrade, Facebook page) and extract the name, phone, website, maps/listing URL and source URL.
   - Qualify it.
   - **Always look for an email.** This step is mandatory for every candidate, every run, whatever its qualification, and for existing rows whose `email` is blank. Check these sources in order and stop at the first business email that is visibly on a fetched page:
     1. the business's own domain: contact page, footer, privacy/about page;
     2. Facebook page About/Intro, and Instagram bio;
     3. directory listings: Yell, Checkatrade, Thomson Local, MyBuilder, Rated People, FreeIndex, Bark;
     4. a web search for `"<name>" "<town>" email` and `"<name>" "@"`, fetching any page that shows an address;
     5. Companies House (Ltd only), which may link to a website or name the business's other trading pages.
   - Record the result in `notes`: `email via <source>` when found, or `no email: checked <sources>` when not, so `/outreach --enrich` doesn't repeat the same sources.
   - Set the status: pitchable with email → `ready`, pitchable without → `prospect`, `has_website` → `skipped` (keep any email found).
   - If a source can't be reached, note it in `notes` and carry on.
5. **Write to the Sheet:**
   - **New `id`:** append the row with `prospected_at` = today.
   - **Existing `id`:** update it in place, but keep `status`, `drafted_at` and `draft_thread_id` if the status is `drafted` or `contacted`. Never overwrite an existing `email` with a blank; if a new email is found for a `prospect` row, move it to `ready`.
   - Never delete rows. Never set `drafted` or `contacted`.
6. **Run report:** create a Doc in `Apex/Outreach/` named `YYYY-MM-DD - Prospect run - <Trade>`:
   ```
   Prospect run: <Trade>
   Date · Trade slug · Towns searched

   Summary: N new, M updated, R ready, P need email, S skipped, U unknown. Emails found: E of N+M.

   Ready for outreach: table # | id | Name | Town | Phone | Email
   Needs email: table # | id | Name | Town | Phone | Sources checked
   Skipped (has website): table # | Name | Town | Website
   Unknown: table # | Name | Town | Notes
   Sources consulted: list
   ```
   Number rows from 1 within each section.
7. **Reply:**
   ```
   Prospected: <trade>
   New N · Updated M · Ready R · Needs email P · Skipped S · Emails found E
   Ready: <names or "none">
   Report: <Doc link> · Sheet: <link>
   Next: "/outreach <name>" for a ready prospect
   ```

---

## B. Outreach: `/outreach <prospect> [--trade T] [--enrich] [--force]`

One prospect per run. Never bulk-draft.

1. **Parse:** the prospect is the text before the first `--`. If it's missing, ask "Which prospect?"
2. **Resolve** against the `Prospects` Sheet, in this order:
   1. exact `id`;
   2. exact name;
   3. fuzzy: +2 for each word in `name`, +1 for each word in `town`;
   4. a number with `--trade`: the Nth row under "Ready for outreach" in the newest run report for that trade.
   - No match: say so. A tie at the top: list the top 3 (id, name, town) and ask.
3. **Pre-flight:**
   - Qualification must be pitchable. If not: `Skipped: <name> has a website (<url>).`
   - Status `drafted` or `contacted` without `--force`: `Already drafted/contacted: <name>. Add --force to redraft.`
   - No email:
     - with `--enrich`: re-fetch `source_url`, `maps_url` and any links in `notes` (Facebook About, Yell contact, contact page). If an email is found, write it to the Sheet; if not, stop with "No email found. Try adding a source URL to the notes, or phone them."
     - without `--enrich`: `No email on file for <name>. Add --enrich to look for one.`
4. **Duplicate check:** Gmail `search_threads` for `to:<email>`. If there's a pitch from the last 30 days and no `--force`, warn and stop.
5. **Compose** from `references/pitch-templates.md`:
   - personalise with the business name, town, trade hook and one specific observation from the listing;
   - under 150 words, plain text.
6. **Create the draft** with Gmail `create_draft` (to, subject, body). **Never send.**
7. **Update the row:** `status` → `drafted`, `drafted_at` → today, `draft_thread_id` → from the draft response, and `email` if it was newly found.
8. **Reply:**
   ```
   Outreach: <name> (<town>)
   To: <email> · Subject: <subject>
   Status: <previous> → drafted · Draft is in Gmail, not sent
   ```

---

## C. Snapshot (read-only): "show ready prospects", "who's on the outreach list"

Read the `Prospects` Sheet and change nothing. The default filter is `status = ready`; filter by trade or status if the owner asks.

```
Ready prospects (N)
| # | Name | Trade | Town | Email | Qualification |
```
The numbers count from 1 within the filtered list.
