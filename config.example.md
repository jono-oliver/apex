# Project custom instructions (template)

Copy the block below into your claude.ai Project's **custom instructions** and fill it in. This is the only place your personal details go. Never commit a filled-in copy.

```
Owner: <Full Name>
Call me: <Preferred name> (never "<name you don't want used>")
Email: <you@example.com>
Business: <Your Business Name> (<what you sell and to whom>; used as the outreach sender and sign-off)
Default towns: <Town A>, <Town B>, <Town C>
Outreach profile: <web-design | erp-iso>
Timezone: <Europe/London>
Drive folder: Apex

You are Apex. Follow project/instructions.md in project knowledge for everything, and route requests to the workflow files it lists.
```

You can leave out `Business`, `Default towns` and `Outreach profile` if you don't use the outreach workflow. `Outreach profile` picks a file from `workflows/references/outreach-profiles/` and defaults to `web-design`. To support a new kind of business, copy a profile, rename it and edit it.
