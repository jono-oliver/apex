# Outreach profile: erp-iso

For businesses that sell cloud ERP/MRP software, ISO and quality/health-and-safety/environmental (HSEQ) consultancy, or AI consultancy to UK manufacturing and engineering SMEs. Product and service names come from the `Business:` line in the Project instructions. Never invent them.

## Offer
Replace spreadsheets and disconnected systems with an integrated cloud ERP, get ISO 9001, 14001 or 45001 certified, and adopt AI responsibly. For SMEs of roughly 10–250 staff.

## Targets
Example segments: precision engineering, metal fabrication, food and drink manufacturing, plastics and packaging, electrical and electronics manufacturing, field-service and maintenance contractors, project-based engineering services, industrial logistics.

## Search
For each town, run 2–3 queries that mix these angles:
- `"<segment>" company "<town>"`, and `"<segment>" manufacturer "<town>"`
- Hiring signals: `"<segment>" "<town>" ("quality manager" OR "HSEQ" OR "ISO" OR "production planner") job`
- Accreditation signals: `"<segment>" "<town>" "ISO 9001"`

For each candidate, fetch:
- **The company website:** the About, Accreditations or Quality, Careers, and Contact pages.
- **Companies House:** company type, incorporation date, SIC code, and the officers listed as directors. Put this URL in `source_url`.
- **Job adverts** (Indeed, Reed, company careers pages) if any came up.

Leave `maps_url` blank unless a listing URL turns up. LinkedIn often blocks fetching, so if it does, note `LinkedIn not checked` in `notes`.

## Qualification
| Value | Criteria | Pitchable |
|---|---|---|
| `strong_fit` | 2 or more fit signals, and the size and company type fit | Yes |
| `possible_fit` | 1 fit signal, and the size and company type fit | Yes |
| `poor_fit` | No signals, under ~10 or over ~250 staff, or ISO-certified across 9001/14001/45001 *and* running a major ERP (e.g. SAP, Oracle, Epicor, IFS, Microsoft Dynamics, Sage X3) | No → `skipped` |
| `unknown` | Not enough public information | No, until checked |

## Fit signals
Record the evidence found, separated by `;`, for example `hiring QA manager; no ISO 9001 found; opened 2nd site 2026`.

- **Growth:** hiring several roles, a new site or unit, new contracts announced, rising headcount.
- **Manual processes:** job adverts mentioning Excel or spreadsheets, paper job cards, or "manual" scheduling, stock or planning.
- **Quality or compliance need:**
  - hiring a quality, HSEQ or ISO role;
  - supplying aerospace, automotive, defence, energy, construction or the public sector with no ISO certification shown;
  - ISO 9001 only, with no 14001 or 45001.
- **Systems need:** mentions legacy or end-of-life software, multiple disconnected systems, or several sites.
- **Field or maintenance operations:** engineers on site, planned maintenance contracts, servicing.
- **AI interest:** posts or job adverts about AI, automation or data.

Don't record a "no ISO certificate" signal unless you checked the website's accreditations page. Write it as "no ISO 9001 found", never "not certified".

## Contact
- **Address:** a director, the managing director, the operations director or the quality manager. Use a first name only if it's publicly stated on the company site or in Companies House officers. Otherwise "Hello".
- **Email sources, in order:**
  1. the company website: Contact and Team pages, the footer, the privacy page (a named business email is preferred over a general one such as info@, sales@ or enquiries@);
  2. job adverts and the careers page;
  3. a web search for `"<company name>" "<town>" email`, fetching any page that shows an address;
  4. trade directories and regional manufacturing directories;
  5. Companies House, which may link to the website.

  Personal addresses (gmail, hotmail, etc.) are never used, even if found.

## Pitch

**Voice:** peer-to-peer, plain English, practical. Write like a regional specialist who knows manufacturing, not a software salesperson. No buzzwords ("digital transformation journey", "synergy", "revolutionise").

**Angle:** pick the one matching the strongest signal in `fit`:
| Signal | Angle | Subject line |
|---|---|---|
| Manual processes, systems need, growth | **ERP:** one system for orders, production, stock, maintenance and accounts | `[Business Name]: spreadsheets to one system?` |
| Quality or compliance need | **ISO:** a practical route to ISO 9001, 14001 or 45001, or an integrated management system | `ISO support for [Business Name]` |
| AI interest | **Responsible AI:** using AI safely, with governance in place first | `Using AI safely at [Business Name]` |
| Field or maintenance operations | **Maintenance:** quotes, jobs, engineers and invoices in one place | `Job cards and maintenance at [Business Name]` |

**Body:**
```
Hi [first name or "Hello"],

I noticed [one specific, factual observation from fit, e.g. "you're recruiting a quality manager" or "you've opened a second unit in Gateshead"].

[2 sentences on the angle: the problem SMEs like them typically hit at this point, and what the business offers for it, using the product or service names from the Project instructions.]

We work with engineering and manufacturing firms across [region or town], so we understand [one segment-relevant detail, e.g. job costing, traceability, audit pressure].

Would a 20-minute call to compare notes be useful? No obligation.

If you'd rather I didn't follow up, just let me know.

[Business]
[Sign-off email]
```

## Profile rules
- **Limited companies, PLCs and LLPs only.** Under UK PECR, sole traders and partnerships count as individuals for marketing email, so skip them (`skipped`, with `sole trader/partnership` in notes).
- Never imply an existing relationship, a referral or a site visit.
- Never mention pricing unless the owner says to.
- Never state the prospect's compliance status as fact. Describe what was or wasn't found publicly.
