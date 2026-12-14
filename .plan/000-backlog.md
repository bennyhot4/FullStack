# Prioritized Backlog

Format:
- `- [ ] <title>`
- `- [ ] <title> | figma:<url>`       optional design reference
- `- [ ] <title> | stack:frontend`    limits the task to `frontend/` (no API changes)
- `- [ ] <title> | stack:backend`     limits the task to `backend/` (no UI changes)

A task with no `stack:` marker touches both the API and the site.

Current queue:
- [ ] Booking invitation workflow: on booking create, prepare (not send) a booker `.ics` with the client's name, a client `.ics` and a client WhatsApp message with an add-to-calendar link; outbox `notifications`, download/`wa.me` buttons on My bookings; phase 1 of 003 (approved 2026-11-30, not implemented yet) — plan: `.plan/013-2026-11-30-booking-invitation-workflow.md`
- [ ] Email booking invitations (.ics) on confirm + reminders before the booking, lead time set by admin list / user default / per booking (draft, open questions not answered; needs §0 #4 change; phase 2 after 013) — plan: `.plan/003-2026-11-16-booking-reminders.md`
- [ ] Late cancellation: admin sets a cancellation notice (hours); the user is warned when cancelling inside it, and admins see the cancel date/time plus a red X "less than the approved time" (approved, on hold until the owner says to start) — plan: `.plan/005-2026-11-17-late-cancellation.md`
- [ ] Multiple organizations on one platform: organizations with isolated data (host/`?org=` resolution), organization admin vs platform admin, suspend/create organization with its first admin, per-organization branding, booking rules, own pages and unlimited images, add-ons turned on and priced per organization (price list + per-organization override, read-only for organization admins), base + per office + add-ons + usage over quota, monthly billing statements with VAT + manual payments + payment-provider hook, platform billing report + "Monthly cost" card; 4 phases (approved 2026-11-30, not implemented yet) — plan: `.plan/014-2026-11-30-multi-organization.md`
- [ ] CI/CD, the part still open (CI hardening, Dependabot, CodeQL, zizmor, dependency review, Docker build check and the E2E job are done): `deploy.yml` with auto-deploy to staging on merge and prod on release tag `v*.*.*` with approval (Cloud Run + Cloudflare Pages, OIDC, build once), `houroffice_staging` database, GitHub branch ruleset + Environments, post-deploy smoke, make `e2e` a required check — plan: `.plan/004-2026-11-16-ci-cd-pipeline.md`
- [ ] MCP phase C release: field-level encryption of client phones/emails/notes (code merged with plan 011, `FieldEncryption:Mode` still `off`); create the Cloud KMS key ring + key, `mongodump` backup, deploy with `FieldEncryption__Mode=encrypt`, verify `BinData` with `mongosh` — plan: `.plan/011-2026-11-22-mcp-server.md` (Rollout step 5)
- [ ] Production follow-ups from 006: add a `/health` alias in `Program.cs` (`/healthz` is reserved on `*.run.app`, `/health` returns 404 today; also needed by 004's post-deploy check) — plan: `.plan/006-2026-11-17-low-cost-deployment.md` | stack:backend
- [ ] Owner-only ops follow-ups (not verifiable from the repo): rotate the R2 token that was pasted in chat (006 step 5); remove the preview origin from the Google OAuth client "HourOffice web" (010); announce `/ConnectAssistant` to users (012 Rollout step 3); Israel-only visitors once a custom domain exists (006)
- [ ] MCP small follow-ups (low, noted by the security reviews): `imageUrl` accepts any URL, `set_booking_client` has no per-hour limit, admin page to browse `mcpAuditLog` (read with `mongosh` for now) — plan: `.plan/011-2026-11-22-mcp-server.md`

## DONE
- [x] Connect an AI assistant in one minute: `/ConnectAssistant` page with a guide per assistant (Claude, ChatGPT, Gemini, Codex, Cursor, VS Code, Other), Copy and one-click buttons, live "Connected ✓"; one-button consent with Advanced permissions; home card (merged PR #36, ChatGPT registration fix PR #37; live: `/api/settings/public` returns `mcp.available: true`) — plan: `.plan/012-2026-11-24-simple-mcp-connect.md`
- [x] MCP server for AI assistants, phases A + B (Streamable HTTP `/mcp`, OAuth 2.1 + PKCE via OpenIddict with Google sign-in consent, role-based tools, scopes, connected-apps page, audit log, kill switch, encrypted tokens; merged PR #33, hardening PR #35, booking confirmation fix PR #43; live in production). Phase C release is still open above — plan: `.plan/011-2026-11-22-mcp-server.md`
- [x] New users auto-added as a client of each admin (on profile completion) + private distribution lists for every user (API open to all, UI admins-only for now; no sending) + terms clause 8.7 in version 1 (merged PR #5, ported to React in PR #24) — plan: `.plan/008-2026-11-18-distribution-list.md`
- [x] Deploy the React site to production (phone check on the preview, manual `dist/` upload, one-click rollback; no API change) (live 2026-11-22 as deployment `da9b1fd2`; closed 2026-11-30) — plan: `.plan/010-2026-11-22-react-production-deploy.md` | stack:frontend
- [x] Rebuild the site in React 19 + TypeScript (Vite static SPA, own router, same routes/DOM/CSS, `config.js` stays runtime, deploy `dist/` to Cloudflare Pages, cost stays ~$0, one release; live 2026-11-22) — plan: `.plan/009-2026-11-18-react-frontend.md` | stack:frontend
- [x] Private client list per user (2 phones + 2 emails, client on booking, filter My bookings by client, Admin nav menu; groundwork for future WhatsApp reminders) + terms clause 8.6 he/en — plan: `.plan/002-2026-11-16-client-contacts.md`
- [x] Low-cost go-live (~$0/month, live 2026-11-17 at https://houroffice.pages.dev; follow-ups: rotate the R2 token, `/health` alias): API on Cloud Run (scale to zero, max 2), site on Cloudflare Pages, images on R2, existing Atlas M0, secrets in Secret Manager, $5 budget alert; one-time setup that 004 then automates — plan: `.plan/006-2026-11-17-low-cost-deployment.md`
- [x] Public privacy policy page `/PrivacyPolicy` (he/en, static, linked from login + terms) so the Google OAuth app can be published — plan: `.plan/007-2026-11-17-privacy-policy-page.md` | stack:frontend
- [x] Remove the office search and capacity filter from the home page — plan: `.plan/001-2026-11-16-remove-office-search.md`
- [x] Setup
- [x] ASP.NET Core 8 API + MongoDB + integration tests
- [x] Mobile-first HTML/JS frontend + e2e smoke test + Dockerfile + CI
