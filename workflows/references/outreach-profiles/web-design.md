# Outreach profile: web-design

The default profile. Used when no profile is set.

## Offer
Simple, professional websites for local tradespeople who don't have one yet.

## Targets
Local trades. Example segments: plasterers, painters and decorators, electricians, plumbers, roofers, builders, gardeners and landscapers, cleaners.

## Search
For each town, run 2–3 queries:
- `"<segment>" "<town>"`
- `"<segment>" "<town>" google maps`
- `"<segment>" "<town>" site:yell.com OR site:checkatrade.com`

Fetch listing pages: Google Maps results, Yell, Checkatrade, Facebook business pages. Put the listing URL in `maps_url`.

## Qualification
| Value | Criteria | Pitchable |
|---|---|---|
| `no_website` | No website on the listing and no credible domain found | Yes |
| `social_only` | Only Facebook, Instagram or a directory profile; no domain of its own | Yes |
| `has_website` | Has its own business domain (not a social or directory page) | No → `skipped` |
| `unknown` | Couldn't verify; needs a manual check | No, until checked |

## Fit signals
Record in `fit`: where they're listed, review count and rating, years trading, how active the Facebook page is, and the area covered. Example: `Facebook only · 4.9★ from 62 reviews · trading since 2012`.

## Contact
- **Address:** the owner by first name, only if it's clearly stated on the listing. Otherwise use "there".
- **Email sources, in order:**
  1. the business's own domain: contact page, footer, privacy or about page;
  2. Facebook page About/Intro, and Instagram bio;
  3. directory listings: Yell, Checkatrade, Thomson Local, MyBuilder, Rated People, FreeIndex, Bark;
  4. a web search for `"<name>" "<town>" email` and `"<name>" "@"`, fetching any page that shows an address;
  5. Companies House (Ltd only), which may link to a website or name the business's other trading pages.

## Pitch

**Voice:** direct, local, helpful, not salesy. Plain English, no marketing jargon.

**Subject lines** (pick one):
- `Quick question about [Business Name]'s online presence`
- `[Business Name]: noticed you're not showing up with a website`
- `Idea for [Business Name] in [Town]`

**Body:**
```
Hi [first name or "there"],

I came across [Business Name] on Google while looking at [segment] in [Town]: [one specific observation from fit, e.g. strong reviews, long-established listing, busy Facebook page].

[Hook from the table below, if one matches]

I work with local trades who don't yet have a proper website. Most of your competitors who show up in Google search have one, and that's often where homeowners go first when they're ready to hire.

A simple site, with your services, the areas you cover, photos of recent work and a way to get in touch, can bring in enquiries you wouldn't otherwise see.

Happy to show you a couple of examples from similar businesses if useful. No obligation.

If you'd rather I didn't follow up, just let me know.

[Business]
[Sign-off email]
```

**Hooks:**
| Segment | Hook |
|---|---|
| Plasterers | Homeowners often search "plasterer near me" before asking on Facebook, and a website catches that traffic. |
| Painters / decorators | Before-and-after photos on a dedicated site convert better than a Facebook album alone. |
| Electricians | Trust matters: a professional site with certifications and contact details reassures people letting you into their home. |
| Plumbers | Emergency searches happen on Google first. Without a site you're invisible to anyone who doesn't already know you. |
| Roofers | These are big-ticket jobs, so people compare several companies online before calling. |
| Builders | A portfolio and testimonials on your own domain look more credible than a Checkatrade profile alone. |
| Gardeners / landscapers | Demand is seasonal, and a site with a contact form captures work while you're on a job. |
| Cleaners | Commercial clients expect a website, and domestic clients use one to check you're legitimate. |

If no segment matches, leave the hook line out.

## Profile rules
- Never claim to have visited in person.
- Never mention pricing unless the owner says to.
