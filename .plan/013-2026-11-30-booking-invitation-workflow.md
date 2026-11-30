# Booking invitation workflow (create invitations now, send later)

Status: active
Owner: bennyhot4
Last updated: 2026-11-30
Builds on: `.plan/002-2026-11-16-client-contacts.md` (clients, `bookings.clientId`, consent flag),
`.plan/008-2026-11-18-distribution-list.md` (consent field is still `whatsAppConsent`).
Relation to `.plan/003-2026-11-16-booking-reminders.md`: this plan is **phase 1** of 003. It builds
the outbox and the content (`.ics` + texts), with **no sending**. Plan 003 is revised after this one
is approved so that it only adds what is left: a sender (email provider, later a WhatsApp provider),
the dispatcher and reminders (Q1).

## Goal
When a booking is created, a fixed **workflow** runs and creates three ready-to-send items for that
booking. Nothing is sent yet. There is no connection to any email or WhatsApp provider. The items
are stored so that a sender can be connected later without changing how they are created:

1. **Invitation to the booker** (calendar invite, `.ics`, channel `email`, to the booker's own
   email). If the booking is linked to a **client** (the person the user meets; "מטופל" in the
   user's words, canonical term `client`), the client's name is in the invitation title and
   description: "Meeting with {client name} · {office}".
2. **Invitation to the client** (`.ics`, channel `email`, to the client's email from the client list),
   created only when the booking has a client.
3. **WhatsApp message to the client** (channel `whatsapp`, to the client's phone), created only when
   the booking has a client. The text says the meeting was set (date, time, office, address, booker
   name). It includes an **"add to calendar" link** that serves the same invitation (`.ics`), and a
   Google Calendar link.

The user can already see and use what was created: in `/MyBookings` each booking shows its items,
can download the `.ics`, and can open the WhatsApp message in WhatsApp (`wa.me` click-to-chat with
the text filled in). The user presses Send in WhatsApp themselves, so the system still sends
nothing (Q4).

## Scope
In scope (both sides, no `stack:` marker).

### §0 decision 4
`docs/PLAN.md` §0 #4 says "no emails/messages at all". This plan **sends nothing**, so it does not
contradict §0 #4, and §0 is not edited. The change to §0 #4 stays in plan 003, where sending is added.

### Data
- **New collection `notifications`** (the outbox, same name and shape as plan 003, so plan 003 only
  adds the dispatcher). Entity `Notification` in `Models.cs`:
  ```jsonc
  { "_id": ObjectId,
    "bookingId": ObjectId, "userId": ObjectId,        // booking owner
    "clientId": ObjectId|null,                        // null = for the booker
    "recipient": "booker|client",
    "kind": "invitation|invitation_cancel",           // plan 003 adds "reminder"
    "channel": "email|whatsapp",
    "sequence": 0,                                    // .ics SEQUENCE when it was created
    "language": "he|en",                              // client → Client.language, booker → Booking.language
    "subject": "", "text": "",                        // rendered text, EncryptedSerializer (has the client name)
    "ics": "",                                        // rendered .ics for email items, EncryptedSerializer; "" for whatsapp
    "status": "ready|cancelled|skipped",              // plan 003 adds pending/sending/sent/failed (Q2)
    "skipReason": "no_email|no_phone|null",
    "createdAt": ISODate }
  ```
  **Recipient addresses and phone numbers are not stored** in the outbox. They are read from the
  user/client when the item is used (download, WhatsApp link, or a future sender), so editing or
  deleting a client applies right away. The rendered text and `.ics` contain the client's name,
  so they are encrypted with the existing `EncryptedSerializer` (`FieldEncryption:Mode`).
- **Indexes** (`EnsureIndexesAsync`): `{ bookingId: 1 }`, `{ userId: 1, createdAt: -1 }`, and a unique
  `{ bookingId: 1, recipient: 1, channel: 1, kind: 1, sequence: 1 }` so a retry never creates the
  same item twice. Plan 003 adds `{ status: 1, sendAt: 1 }`.
- **`Booking`** gets `IcsSequence` (int, 0; +1 on time change or cancel) and `Language` ("he|en",
  the booker's UI language, from the request; default `he`).
- **No change to `Client`**: the consent field stays `whatsAppConsent` (plan 008). Consent is not
  needed to *create* an item; a future sender checks it before sending (plan 003).

### Workflow (backend)
- New `Services/Invitations/BookingWorkflow.cs`: the **only** place that creates, cancels and
  re-creates items. It is called from `BookingService`, so the site and the MCP tools (which call
  `BookingService.CreateAsync`) behave the same.
  - `OnCreatedAsync(booking, user, client?)`: after the booking is inserted. Creates item 1, and when
    a client is linked, items 2 and 3. A client without an email → item 2 is `skipped` (`no_email`);
    without a phone → item 3 is `skipped` (`no_phone`).
    **The booking never fails because of the workflow.** Errors are logged (ids only) and the
    booking is still returned 201. A repair call `POST /api/bookings/{id}/invitations/rebuild`
    re-runs it for that booking (owner only).
  - `OnClientChangedAsync` (`PUT /api/bookings/{id}/client`): cancels the old client's items, creates
    `invitation_cancel` for the old client if it had an invitation, creates items 2–3 for the new
    client, and re-renders item 1 (new title, `sequence + 1`).
  - `OnCancelledAsync` (user cancel, admin cancel, office delete): `IcsSequence++`; marks `ready`
    items `cancelled`; creates `invitation_cancel` items (`.ics` `METHOD:CANCEL`, and a short WhatsApp
    "the meeting was cancelled" text) for every recipient that had an invitation.
  - `OnTimeChangedAsync` (`PUT /api/admin/bookings/{id}` with a new date/time): `IcsSequence++`,
    cancels the old items and creates new ones with the same UID and the new SEQUENCE.
  - Admin recurring bookings (`POST /api/admin/bookings/recurring`) have no client: **no workflow**
    (Q6).
- `Services/Invitations/IcsBuilder.cs` (RFC 5545, no library): `UID:booking-{bookingId}@houroffice`,
  `SEQUENCE`, `DTSTART`/`DTEND` in UTC from `Asia/Jerusalem` (`BookingRules`), `SUMMARY`, `LOCATION` =
  office name + `Office.Location`, `DESCRIPTION`, CRLF line endings, folding at 75 octets, escaping of
  `,;\` and newlines. Booker: `METHOD:PUBLISH`. Client: `METHOD:REQUEST` with
  `ORGANIZER;CN=<booker name>` and `ATTENDEE` added **when the file is served** (addresses are not
  stored). Cancel: `METHOD:CANCEL`.
- `Services/Invitations/InvitationTemplates.cs`: he + en texts (email subject/body, WhatsApp text),
  built with escaping. **Never the price or the booking notes.** WhatsApp text, Hebrew example:
  > שלום {שם הלקוח}, נקבעה לך פגישה עם {שם המזמין} ביום {יום} {תאריך} בשעה {שעה}, ב{שם המשרד}, {כתובת}.
  > להוספה ליומן: {קישור}
- **Add-to-calendar link** (inside the WhatsApp text): `{Invitations:SiteBaseUrl}/api/public/invitations/{token}.ics`
  and a Google Calendar template link (`https://calendar.google.com/calendar/render?action=TEMPLATE&...`
  with title, dates, location; no client data in the URL other than the title the client sees anyway, Q5).
  `token` = notification id + HMAC-SHA256 with `Invitations:LinkSigningKey` (**env var only**). It stops
  working when the item is cancelled or the booking has ended.
- New options class `InvitationOptions`, section `Invitations`: `Enabled` (kill switch for the
  workflow, default `true`), `SiteBaseUrl`, `LinkSigningKey` (env var only; dev placeholder in
  `appsettings.Development.json`).

### API
| Method | Path | Change |
|---|---|---|
| POST | `/api/bookings` | Accepts optional `language` (`he`/`en`, else 400 `invalid_language`). Runs `OnCreatedAsync` after insert. Response unchanged plus `invitations` (below). |
| GET | `/api/bookings/mine` | Per booking: `invitations: [{ id, recipient, channel, kind, status, skipReason }]` (owner only, no addresses). |
| GET | `/api/bookings/{id}/invitations/{nid}.ics` | New, owner only (404 `booking_not_found` / `invitation_not_found` otherwise). Returns `text/calendar`, adds ORGANIZER/ATTENDEE from current data. |
| GET | `/api/bookings/{id}/invitations/{nid}/whatsapp` | New, owner only. Returns `{ phone, text, url }`, where `url` = `https://wa.me/{E.164 without +}?text={encoded text}`. 409 `client_has_no_phone` if the phone was removed. |
| POST | `/api/bookings/{id}/invitations/rebuild` | New, owner only, future confirmed bookings only (409 `booking_not_editable`). |
| GET | `/api/public/invitations/{token}.ics` | New, no auth, `"auth"` rate-limit policy. Bad/expired token → 404 `invitation_not_found` (the same body for every failure). |
| PUT | `/api/bookings/{id}/client`, POST `/api/bookings/{id}/cancel`, PUT/POST admin booking routes, DELETE `/api/admin/offices/{id}` | Call the workflow as described above. |
| DELETE | `/api/admin/users/{id}` | Also deletes that user's `notifications`. |

Admin routes never return notification data or client data (plan 002 rule stays). MCP: `list my
bookings` returns the same `invitations` summary (no texts). No new MCP tool (Q7).

### Site
- **`/BookOffice`** (`bookOffice.tsx`): sends `language`. Under the client picker, one muted line:
  "An invitation will be prepared for you and for the client (not sent yet)".
- **`/MyBookings`** (`myBookings.tsx`): on each upcoming booking card, an "Invitations" row:
  - "Calendar invitation" → downloads the booker `.ics` (add to own calendar).
  - With a client: "Client invitation (.ics)" and a **WhatsApp** button that opens the `wa.me` link
    in a new tab; disabled with a hint when the item is `skipped` (no email / no phone).
- **i18n** (`en` + `he`): `invitations`, `calendarInvitation`, `clientInvitation`, `sendOnWhatsApp`,
  `invitationPrepared`, `invitationSkippedNoEmail`, `invitationSkippedNoPhone`, `invitationCancelled`,
  errors `invitation_not_found`, `client_has_no_phone`, `booking_not_editable`, `invalid_language`.
  The texts inside the invitation and the WhatsApp message live on the server (`InvitationTemplates.cs`).
- Icons: `calendar` (reuse if present) and a new `whatsapp` path in `src/ui/icon.tsx`.
- `src/types/api.ts`: `InvitationSummary`, the `invitations` field on `MyBooking`.

### Docs
`.doc/glossary.md`: `invitation` (calendar invite for a booking), `notification` (one outbox item,
any channel), `booking workflow`. `.doc/architecture.md`: collection, workflow, routes, `Invitations`
config. `.doc/operations.md`: the `Invitations__*` env vars. `.doc/product-definition.md`: new AC.

Out of scope:
- Any real sending (email provider, WhatsApp Business API, SMS) and the dispatcher/background worker → plan 003.
- Reminders before the booking → plan 003.
- Free-text client name on a booking without a client card (Q3).
- Reading the client's Accept/Decline.
- Editing the message text per booking or per user (templates are fixed, he/en).

## Assumptions
- "Patient" (מטופל) is the canonical term `client` (`.doc/glossary.md` lists "patient" as a synonym
  not to use). "He named the patient" = the booking is linked to a client from the user's list.
- "The existing infrastructure" = the client list (phones in E.164, emails, language, consent) from
  plans 002/008, and the outbox design from plan 003.
- The booker's address is their Google sign-in email.
- Volume is low, so creating 1–3 documents per booking in the same request costs nothing noticeable.
- Logs contain ids and codes only, never names, phones, emails or texts.

## Open Questions
All answered 2026-11-30: approved by the owner with the recommended answer for each question.
1. **Build this as phase 1 of plan 003 (same `notifications` collection and shapes) and later trim
   003 to sending + reminders?** Recommended: **yes**, so nothing is built twice.
2. **When sending is connected later, should the items created now (status `ready`) be sent
   automatically?** Recommended: **no** — the new sender sends only items created after it is
   switched on; old `ready` items stay as they are (they were already usable by hand).
3. **Allow a free-text client name on a booking (without a client card)?** Recommended: **no** — only
   a client from the list, since items 2–3 need a phone/email and the list already exists.
4. **Add the WhatsApp button now (`wa.me` link, the user presses Send in WhatsApp themselves)?**
   Recommended: **yes** — it makes the prepared message useful today, and the system itself sends nothing.
5. **Include a Google Calendar link in the WhatsApp text, next to the `.ics` link?** Recommended:
   **yes** — on Android the `.ics` link does not always open the calendar; the Google link does.
6. **Admin recurring bookings: no invitations?** Recommended: **yes, none** (no client on them).
7. **A new MCP tool to fetch the invitation / WhatsApp link?** Recommended: **not now**; only the
   summary in `list my bookings`.
8. **Should the client's items be created only if the client has `whatsAppConsent`?** Recommended:
   **create them always** (nothing is sent), and show a hint "the client has not consented" next to
   the WhatsApp button; the future sender checks consent.

## Steps
1. Get answers and approval (`Status: active`). Branch `feat/booking-invitation` from
   `claude/app-development-plan-imirl7`.
2. `Options.cs`: `InvitationOptions`; `appsettings.json` (no secrets), `appsettings.Development.json`
   (dev placeholder key, `SiteBaseUrl` = `http://localhost:5500`).
3. `Models.cs`: `Notification`, new `Booking` fields. `MongoContext.cs`: `Notifications` collection +
   3 indexes. Load the `database-schema` skill for this step.
4. `Services/Invitations/`: `IcsBuilder`, `InvitationTemplates`, `InvitationLinkToken`, `BookingWorkflow`.
   DI in `Program.cs`.
5. `BookingService`: call the workflow from create, set client, cancel, admin update/cancel; office
   delete and user delete cascade.
6. `Endpoints/InvitationEndpoints.cs`: owner routes + public `.ics`; DTOs in `Dtos.cs`; `McpDtos` summary.
7. Tests `backend/HourOffice.Tests/InvitationTests.cs` (see Validation). Load the `writing-tests` skill.
8. Site: `bookOffice.tsx`, `myBookings.tsx`, `types/api.ts`, `i18n.ts`, `icon.tsx`, CSS in `components.css`.
9. E2E step in `e2e/smoke.mjs`; docs.
10. Run Validation, then ask for approval to commit.

## Validation
- `cd backend && dotnet build` with no new warnings; `cd backend && dotnet test` passes, including:
  - `Booking_with_client_creates_three_items` — booker `.ics`, client `.ics`, client WhatsApp, all `ready`.
  - `Booking_without_client_creates_booker_item_only`.
  - `Booker_invitation_has_client_name` — `SUMMARY` contains the client's full name.
  - `Client_without_email_or_phone_is_skipped` — `no_email` / `no_phone`.
  - `Ics_is_valid` — `PUBLISH` (booker) / `REQUEST` (client), UID `booking-{id}@houroffice`,
    `SEQUENCE:0`, UTC times that match the booking including a DST date, CRLF, folding, escaping.
  - `Ics_has_no_price_or_notes`, `Whatsapp_text_has_no_price_or_notes`.
  - `Whatsapp_link_uses_current_phone` — phone edited after booking → link uses the new phone.
  - `Cancel_creates_cancel_items` — `METHOD:CANCEL`, `SEQUENCE:1`, old items `cancelled`.
  - `Change_client_moves_items` and `Admin_time_change_bumps_sequence`.
  - `Workflow_failure_does_not_fail_booking` — workflow throws → `POST /api/bookings` still 201; `rebuild` fixes it.
  - `Mcp_booking_runs_workflow` — booking created through the MCP tool has the same items.
  - `Public_ics_token` — valid token → 200 `text/calendar`; wrong signature, cancelled item, or ended
    booking → 404 with the same body.
  - `Other_user_cannot_read_items` — 404 for `.ics`, `/whatsapp`, `rebuild`.
  - `Admin_routes_hide_invitations`, `Deleting_user_deletes_notifications`.
  - `No_message_is_sent` — no outgoing HTTP client is registered for email/WhatsApp (DI check).
- `cd frontend && npm run typecheck && npm run lint && npm run build` pass.
- E2E smoke (empty DB): book with a client → `/MyBookings` shows the invitation row; the `.ics`
  download returns `BEGIN:VCALENDAR`; the WhatsApp button `href` starts with `https://wa.me/972`.
- `git grep -n "LinkSigningKey" -- backend` shows no real value outside the dev placeholder.
- Manual: import the booker and client `.ics` into Google Calendar and Outlook (correct local time,
  he and en); open the WhatsApp link on a phone (text and links correct, RTL fine); 360px and 1440px,
  no horizontal scroll, no console errors.

## Risks
- **Personal data in stored texts** — the rendered text and `.ics` are encrypted at rest; addresses
  are not stored; logs are id-only.
- **Public `.ics` link leaks meeting details** — HMAC token, no client phone/email in the file served
  publicly (ATTENDEE is added only on the owner route), the link expires when the booking ends or is
  cancelled, rate-limited.
- **Stale items** after client/time edits — every change goes through `BookingWorkflow` with tests.
- **A future sender re-sends old items** — Q2; items created now are marked so the sender ignores them.
- **Booking latency** — 1–3 inserts in the same request; on error the booking still succeeds.

## Rollout Order
1. API: options, collection + indexes, workflow, routes (additive; an old site ignores the new field).
2. Site: `/BookOffice`, `/MyBookings`, i18n, icons.
3. Production: set `Invitations__LinkSigningKey` and `Invitations__SiteBaseUrl` in Secret Manager,
   deploy the API, then the site.
4. Revise plan 003 to build on this one (sending + reminders only).

## Rollback
- Immediate: `Invitations__Enabled=false` (no new items; existing links keep working until they expire).
- Full: `git revert <sha>`. The `notifications` collection and the new booking fields stay in MongoDB
  and nothing reads them (the convention pack ignores extra fields). Drop the collection only with the
  owner's OK.
