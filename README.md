# Instagram-Comment-to-DM-Automation
---

## What I Built

- **Two-node webhook architecture** — GET node handles Meta's hub. Challenge verification, POST node handles live events
- **OAuth 2.0 token flow** — built from scratch against Meta's updated auth system
- **Nested JSON parsing** — comment text is buried at `entry[0].changes[0].value.text`; mapped manually using live webhook data
- **ManyChat integration** — for DM delivery
- **ngrok reverse proxy** — to expose local n8n instance to Meta's servers
- **Meta App Review package** — privacy policy, screen recordings, permission justifications for production

---

## Files

- `workflow-export.json` — Sanitized n8n workflow (tokens removed)
- `screenshots/` — Workflow screenshots

---

## Live Demo

Full walkthrough: [hadia-khan-portfolio.netlify.app](https://hadia-khan-portfolio.netlify.app/#demo)

---

## Stack

`n8n` · `Meta Graph API` · `Instagram Platform API` · `OAuth 2.0` · `Webhooks` · `ngrok` · `ManyChat` · `Node.js`
