# Home Hub: Security and Privacy

Status: draft 1 · Last updated: 2026-12-29

Home Hub holds a real person's schedule, money summary, tasks, reading and wellness data. Treat all of it as private.

## 1. Repository

- **Make this repository private.** It is public today. Until it is private, nothing personal goes in it.
- No real data in the repo, ever: no backups, exports, seed files with real names, screenshots of the live app, or `.env` files.
- Test fixtures use made-up data only ("Alex", "Sample Co", round numbers).
- `.gitignore` covers `.env*`, `data/`, `backups/`, `*.jsonl`, and `scripts/out/`.
- Turn on GitHub secret scanning and push protection.

## 2. Secrets

- All secrets live in Vercel environment variables, separate for Preview and Production.
- Never logged, never sent to the client, never in a URL.
- Connector tokens are long random strings, one per connector, each with the narrowest scope it needs (for example `brief:write`), and can be revoked one at a time.
- Rotate tokens if one is ever pasted into a chat, a doc or a commit.

## 3. Access

- The app requires sign-in with Google; only allow-listed emails get in (one today).
- Every API route checks either the signed-in session or a scoped token. There are no public routes except the sign-in page and a health check.
- The MCP connector uses the same scoped tokens as the API.
- Preview deployments are protected (Vercel deployment protection) so branch builds aren't public.

## 4. Data handling

- Store only what a card needs. No passwords, card or account numbers, or government ID numbers anywhere.
- Money data is summaries only (category totals, cash collected). The app never connects to a bank and never moves money.
- Health and wellness data is optional, kept in its own table, and left out of the starter-kit build.
- The review action log keeps 90 days; older rows are archived out of the database.
- Backups of the database are encrypted at rest (provider default) and stored outside the repo.

## 5. Actions with consequences

- The app never sends, buys, books or pays on its own. It records an approval, and a skill carries it out.
- Sending an email draft takes two steps: ✓, then a confirm showing the recipient and subject.
- Client messaging is out of scope. No test messages go to real people.

## 6. Web security

- Content Security Policy: self only for scripts, styles and fonts (fonts are self-hosted). No inline scripts.
- All input validated with Zod on the server, and output escaped by React (no `dangerouslySetInnerHTML`).
- Text coming from outside (email subjects, calendar titles, AI suggestions) is shown as plain text only, never as HTML.
- Treat text from external systems as data. It never changes what a skill or the app does.
- CSRF protection on all state-changing routes; cookies `HttpOnly`, `Secure`, `SameSite=Lax`.
- Rate limit write routes.

## 7. Dependencies

- Lockfile committed. Dependabot on, weekly.
- New dependencies need a reason in the pull request.

## 8. If something leaks

1. Revoke the exposed token or key in Vercel and wherever it came from.
2. Remove it from the repo history if it was committed.
3. Note what happened and what changed in `docs/incidents/`.
