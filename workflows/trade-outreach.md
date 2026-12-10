# Outreach: prospecting and pitch drafts

A two-pass workflow for finding and pitching local businesses:
1. **Prospect:** find businesses that fit the owner's offer and log them in the `Prospects` Sheet.
2. **Outreach:** draft one personalised pitch email per prospect in Gmail. Drafts only, never sent.

This file is the **engine**: the steps and rules that are the same for every business. A **profile** supplies the business-specific parts: who to target, where to search, what makes a good lead, and what to say. The business name, sign-off email and default towns come from the Project instructions. The Sheet schema is in `references/sheets.md`.

## Choosing the profile

Profiles are files in `references/outreach-profiles/`, named `<profile>.md`. Choose one in this order:
1. A `--profile <name>` flag on the request.
2. **Prospecting:** the `Outreach profile:` line in the Project instructions.
   **Outreach on an existing prospect:** the row's `profile` column.
3. Otherwise, `web-design`.

If the named file doesn't exist, list the available profiles and stop. Read the whole profile before searching or drafting. Wherever the profile and this file differ on targeting, qualification or copy, follow the profile. The safety rules below always apply.

### What every profile defines
| Section | Used for |
|---|---|
| **Offer** | One line: what the business sells and to whom |
| **Targets** | Segments to search for and example inputs |
| **Search** | Query patterns and sources to fetch |
| **Qualification** | Values for the `qualification` column, which are pitchable, and the criteria |
| **Fit signals** | Evidence to look for and record in `fit` |
| **Contact** | Who to address, and the ordered list of sources to check for a business email |
| **Pitch** | Voice, subject lines, body template, hooks |
| **Profile rules** | Anything extra (e.g. company types to skip) |

## Safety rules (every profile)

- **UK B2B only.** Use business contact addresses found on public pages.
- **Never guess or construct an email address.** Record one only if it's visibly on a fetched page. Never fabricate phone numbers, names or URLs.
- Every email is specific to the business, under 150 words, and includes: `If you'd rather I didn't follow up, just let me know.`
- Gmail `create_draft` only, **never send**. One draft per request.
- Never delete Sheet rows. Prospecting never sets `drafted` or `contacted`.

## Slugs

- **ID:** lowercase; `&` → `and`; remove apostrophes and punctuation except hyphens; turn everything else that isn't alphanumeric into `-`; collapse repeated hyphens and trim them from the ends.
  - `id` = slug(name) + `-` + slug(town). Example: `Smith's Plastering` + `Bristol` → `smiths-plastering-bristol`.
- **Segment slug** (run-report names only): lowercase, drop stop words (a, an, the, in, of, about, with, and, for, to), then hyphenate. Example: `painter and decorator` → `painter-decorator`.

## Status

| Status | Means |
|---|---|
| `prospect` | Pitchable, no email found yet |
| `ready` | Pitchable and has a business email |
| `drafted` | Gmail draft created |
| `skipped` | Not pitchable, or the owner said skip |
| `contacted` | The owner sent the email (set by the owner) |

---

## A. Prospect: `/prospect-trade <segment> [--limit N] [--towns "A,B"] [--profile P]`

No Gmail in this pass.

1. **Parse.**
   - `segment` = the text before the first flag (a trade or sector, e.g. "plasterers" or "precision engineering"). If it's missing, ask, using the profile's example targets.
   - `--limit` = the maximum number of **new** rows (default 15).
   - `--towns` overrides the default towns.
2. **Choose the profile** and read it.
3. **Load** the `Prospects` Sheet (create it if missing) and index rows by `id`.
4. **Search each town** using the profile's query patterns and sources. Prefer local independent businesses over national chains. Stop at `limit` new candidates across all towns.
5. **Evaluate each candidate:**
   - Fetch the profile's sources for it.
   - Extract the name, town, phone, website, listing URL and source URL.
   - Record the fit evidence in `fit` and the decision-maker in `contact` (name and role, only if publicly stated).
   - Set `qualification` using the profile's criteria.
   - **Always look for an email.** This is mandatory for every candidate, every run, whatever its qualification, and also for existing rows whose `email` is blank. Check the profile's email sources in order. Stop at the first business email that is visibly on a fetched page.
   - Record the result in `notes`: `email via <source>` when found, or `no email: checked <sources>` when not. That way `/outreach --enrich` doesn't repeat the same sources.
   - Set the status:
     - pitchable with an email → `ready`;
     - pitchable without one → `prospect`;
     - not pitchable → `skipped` (keep any email found).
   - If a source can't be reached, note it in `notes` and carry on.
6. **Write to the Sheet.**
   - **New `id`:** append it with `prospected_at` = today and `profile` = the profile name.
   - **Existing `id`:** update it in place, but keep `status`, `drafted_at` and `draft_thread_id` when the status is `drafted` or `contacted`.
   - Never overwrite an existing `email` with a blank. If a new email is found for a `prospect` row, move it to `ready`.
7. **Run report.** Create a Doc in `Apex/Outreach/` named `YYYY-MM-DD - Prospect run - <Segment>`:
   ```
   Prospect run: <Segment>
   Date · Profile · Towns searched

   Summary: N new, M updated, R ready, P need email, S skipped, U unknown. Emails found: E of N+M.

   Ready for outreach: table # | id | Name | Town | Fit | Email
   Needs email: table # | id | Name | Town | Fit | Phone | Sources checked
   Skipped: table # | Name | Town | Reason
   Unknown: table # | Name | Town | Notes
   Sources consulted: list
   ```
   Number the rows from 1 within each section.
8. **Reply.**
   ```
   Prospected: <segment> (profile: <name>)
   New N · Updated M · Ready R · Needs email P · Skipped S · Emails found E
   Ready: <name, one-line fit> (or "none")
   Report: <Doc link> · Sheet: <link>
   Next: "/outreach <name>" for a ready prospect
   ```

---

## B. Outreach: `/outreach <prospect> [--trade T] [--enrich] [--force]`

1. **Parse.** The prospect is the text before the first `--`. If there isn't one, ask "Which prospect?"
2. **Resolve** against the `Prospects` Sheet, in this order:
   1. exact `id`;
   2. exact name;
   3. fuzzy match: +2 for each word in `name`, +1 for each word in `town`;
   4. a number with `--trade`: the Nth row in "Ready for outreach" in the newest run report for that segment.

   If nothing matches, say so. If the top scores tie, list the top 3 (id, name, town) and ask.
3. **Choose the profile:** the row's `profile`, or `web-design` if it's blank. Read it.
4. **Pre-flight checks.**
   - `qualification` must be pitchable under the profile. If it isn't, reply `Skipped: <name>: <reason>.`
   - If the status is `drafted` or `contacted` and there's no `--force`, reply `Already drafted/contacted: <name>. Add --force to redraft.`
   - If there's no email:
     - **With `--enrich`:** try the profile's email sources that `notes` doesn't list as already checked, plus `source_url`, `website` and any links in `notes`. If an email turns up, write it to the Sheet. If not, stop: "No email found. Phone or add a source URL to the notes."
     - **Without `--enrich`:** reply `No email on file for <name>. Add --enrich to look for one.`
5. **Duplicate check.** Run Gmail `search_threads` for `to:<email>`. If there's a pitch from the last 30 days and no `--force`, warn and stop.
6. **Compose** from the profile's **Pitch** section.
   - Personalise it with the business name, town, the strongest evidence from `fit`, and the matching hook.
   - Address `contact` by first name only if the name is publicly stated.
   - Sign off with the business name and sign-off email from the Project instructions.
7. **Create the draft** with Gmail `create_draft` (to, subject, plain-text body). **Never send.**
8. **Update the row:** `status` → `drafted`, `drafted_at` → today, `draft_thread_id` → from the draft response, plus `email` if newly found.
9. **Reply.**
   ```
   Outreach: <name> (<town>) · profile: <name>
   To: <email> · Subject: <subject>
   Angle: <hook used>
   Status: <previous> → drafted · Draft is in Gmail, not sent
   ```

---

## C. Snapshot (read-only): "show ready prospects", "who's on the outreach list"

Read the `Prospects` Sheet and change nothing.
- **Default filter:** `status = ready` and `profile` = the current profile (blank counts as `web-design`).
- Filter by segment, status or profile if asked.

```
Ready prospects (N) · profile: <name>
| # | Name | Segment | Town | Fit | Email |
```
Numbering counts from 1 within the filtered list.
