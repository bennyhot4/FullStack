# Multiple organizations on one platform (multi-tenant), add-ons and billing

Status: active
Owner: bennyhot4
Last updated: 2026-11-30
Builds on: every earlier plan. It touches the data of `.plan/002` (clients), `.plan/008` (admin client
sync), `.plan/011`/`.plan/012` (MCP), `.plan/013` (invitations outbox) and `.plan/003` (sending).

## Goal
Turn HourOffice from one business into a **platform**. Other clinics (and any business that rents
offices by the hour) get their own **organization** on the same site and the same API. The owner
charges each organization a monthly fee.

1. **Organizations.** Each organization has its own offices, bookings, users, branding, banners,
   images, pages, booking rules and terms. Its data is fully separate from every other organization's.
2. **Two admin levels.**
   - **Organization admin** (today's `admin`): manages only their own organization. They see only
     their own data. Nothing in the UI, the API responses or the error messages tells them that
     other organizations exist.
   - **Platform admin** ("אדמין ראשי", the owner): sees and manages the whole platform. Creates an
     organization and its first admin, suspends and reactivates an organization, sees all users and
     all bookings of all organizations, sets prices and sees the billing reports.
3. **Client lists stay private.** Only the user who owns a client list sees it, as today
   (`.plan/002`). Not the organization admin and not the platform admin.
4. **Design per organization.** Each organization admin sets their own branding, banners, office
   images (no limit on count) and **their own content pages** (About, Contact ...).
5. **Add-ons ("שירותים").** Every optional service is turned on separately per organization and
   priced separately. The organization admin sees which add-ons are on (read-only, in the admin
   menu and on the settings page). Only the platform admin can turn them on or off and set prices.
6. **Billing.** Each organization pays: base fee + per active office + add-ons + usage over the
   included quota. Every price has a platform default and can be changed per organization. The
   platform admin sees a billing report per organization with a line per item. The organization admin
   sees, on the settings page, a card with this month's total (before VAT, VAT, total) and its lines.
   The system is built so a **payment provider can be connected later**; for now it calculates,
   shows and records payments by hand.

## Scope
In scope (both sides, no `stack:` marker). Delivered in **four phases**, one branch and PR each
(see Rollout Order). Each phase leaves the site working.

### Decisions (answers of 2026-11-30)
| # | Question | Decision |
|---|---|---|
| 1 | Same email in two organizations | Allowed, as **two separate users** (own profile, terms, client list) |
| 2 | The owner's own organization (default) | **Billed like any other organization** (it gets its own prices; it still cannot be suspended, because the platform admin signs in through it) |
| 3 | Collecting money | No payment provider now, but the design has a **payment provider hook** for later. Every statement lists in detail what it charges for: **base fee + add-ons** (+ offices, usage) |
| 4 | Pricing model | **Base fee + price per active office + monthly price per add-on + usage with an included quota and overage**, pro-rated by days. Every component may be 0. Chosen after comparing similar platforms (see "Pricing research") |
| 5 | Storage | **Included quota + payment above it** (per GB) |
| 6 | Price change | **Applies to all organizations** from the day of the change, but **each organization can have its own price** (override) that the list change does not touch |
| 7 | VAT | Show **both**: amount before VAT, a VAT line, and the total |
| 8 | Terms of a new organization | A copy of the default organization's current terms, as its version 1 |
| 9 | Email add-on before plan 003 | **Not shown at all** until plan 003 adds sending (same for WhatsApp and reminders) |
| 10 | Booking rules | **Per organization now** (open hours, days ahead, recurring limit) |
| 11 | What an organization admin designs | Branding + unlimited banners and office images + **own content pages** |
| 12 | Where the add-ons list shows | Admin menu + settings page |

### Pricing research (for decision 4)
Similar products charge in four ways:
- **Per space / resource** — Skedda prices by the number of bookable spaces.
- **Fixed packages with quotas** — Nexudus (from about $150/month) and OfficeRnD (about $99–149/month,
  e.g. 100 members and 1 location included).
- **Per practitioner** — clinic software such as Cliniko charges per practitioner per month.
- **Messages by usage** — Cliniko about $0.10 and Nookal from $0.08 per SMS, prepaid or as a
  monthly credit allowance with overage.

The chosen model combines the parts that fit HourOffice (it rents offices and does not take payment
for bookings, so a commission per booking is not practical): a base fee, a price per office (the
"per space" model), add-ons, and usage with an included quota and overage (the messaging model).
Fixed packages can be added later as named sets of these same prices.

Sources: [Skedda on G2](https://www.g2.com/products/skedda/pricing),
[Nexudus on Capterra](https://capterra.com/p/151221/Nexudus-Spaces/),
[OfficeRnD pricing summary](https://www.xpay.sh/saas-pricing/officernd/),
[Cliniko pricing (usecarly)](https://www.usecarly.com/blog/cliniko-pricing/),
[Nookal pricing](https://www.nookal.com/pricing-new),
[Stripe — hybrid pricing models](https://stripe.com/resources/more/hybrid-pricing-models).
These are third-party or vendor pages; the prices are indications, not quotes.

### Terms (glossary)
Added to `.doc/glossary.md` before the code uses them:

| Term | Meaning | Not |
|---|---|---|
| `organization` | One business that uses the platform (Hebrew "ארגון"). Owns offices, bookings, users, branding, pages, booking rules, terms. Entity `Organization`, collection `organizations` | tenant, company, account, clinic |
| platform admin | The platform owner (Hebrew "אדמין ראשי"). Sees and manages every organization. Field `users.platformAdmin` | super admin, owner, root |
| `admin` | Unchanged word, now always **organization admin**: admin of one organization only | manager |
| add-on | One optional, separately priced service an organization can have (Hebrew "שירות"). Key from a fixed list in code (`AddonKeys`) | service, feature, module |
| price list | The platform default prices of every billable item (Hebrew "מחירון") | rate card, tariff |
| price override | A price set for one organization that replaces the price list for that item | discount, custom plan |
| billing statement | One organization's charges for one calendar month, line by line (Hebrew "חיוב חודשי"). Not a tax invoice | invoice, bill |
| payment | A record that a statement (or part of it) was paid; by hand now, by a payment provider later | charge, transaction |
| page | A content page an organization admin writes (Markdown, he + en), e.g. About | custom page, CMS page |
| suspended | An organization the platform admin stopped: nobody in it can sign in or use the API; data is kept | blocked, disabled, deleted |

"service" is not used for add-ons because `Services/` already means C# service classes.

### How the site knows which organization it is (tenant resolution)
The site is one static build (`dist/`) for everyone. The organization is resolved **from the host
name** of the site:
- Each organization has `hosts: ["clinic-a.houroffice.co.il", ...]` (subdomain of the platform
  domain, or the organization's own domain as the `custom_domain` add-on).
- `src/api.ts` sends `X-Org-Host: <location.hostname>` on every request. The API maps host →
  organization (in-memory cache, 60 s) and keeps it in `HttpContext.Items["org"]`.
- Fallback for development and before a domain is set: `?org=<slug>` on any URL, stored in
  `localStorage.orgSlug` and sent as `X-Org-Slug`. Host wins over slug.
- No match → the **default organization** (the owner's own clinic, created by the migration). So
  today's site `houroffice.pages.dev` keeps working unchanged.
- An unknown or suspended organization never answers with its name; the public settings return
  `{ suspended: true }` only for a suspended one (shows "This site is not available right now").

Cloudflare Pages: each organization host is added as a custom domain of the same Pages project, and
as an authorized JavaScript origin of the Google OAuth client (manual runbook step, `.doc/operations.md`).
CORS allowed origins = `Cors:AllowedOrigins` + every active organization's hosts (dynamic CORS policy,
cached).

### Users and sign-in
- **A user belongs to exactly one organization.** The same email in two organizations is two user
  records. Unique index `users {organizationId, email}` instead of `{email}`.
- Google sign-in (`POST /api/auth/google`) signs in **into the organization of the request**: it
  looks up `{organizationId, email}`. `AllowOpenSignup` becomes a per-organization setting
  (`organizations.allowOpenSignup`; the env var is the default for new organizations).
- The access JWT gets an `org` claim. `RequireUser`/`RequireAdmin` check that the user's
  `organizationId` equals the request's organization, else 401 `unauthorized` (a token from one
  organization's site never works on another's). Refresh tokens store `organizationId` too.
- **Platform admin**: `users.platformAdmin = true`, set on sign-in for emails in the new
  `Platform:AdminEmails` (env var; `Auth:AdminEmails` keeps meaning "admin of the default
  organization"). Only users of the default organization can be platform admins. A platform admin is
  also an admin of the default organization. Never set or cleared through the API.
- Suspended organization: sign-in → 403 `organization_suspended`; every other call of its users →
  403 `organization_suspended` (checked in `RequireUser`). The default organization cannot be
  suspended (409 `cannot_suspend_default`), so the platform admin is never locked out.

### Data
- **New collection `organizations`** (`Organization` in `Models.cs`):
  ```jsonc
  { "_id": ObjectId, "name": "", "slug": "clinic-a",          // slug: a-z0-9-, 3–40, unique
    "hosts": ["clinic-a.houroffice.co.il"],                    // unique across organizations
    "status": "active|suspended", "suspendedAt": ISODate|null, "suspendedReason": "",
    "isDefault": false,                                        // exactly one true (the owner's clinic)
    "allowOpenSignup": true,
    "bookingRules": {                                          // decision 10, replaces global Booking:* for this org
      "openHour": 8, "closeHour": 22, "maxDaysAhead": 14, "recurringMaxDays": 366 },
    "billing": {                                               // shown on statements
      "legalName": "", "companyId": "", "address": "", "email": "", "phone": "" },
    "createdAt": ISODate, "createdById": ObjectId }
  ```
  Indexes: unique `slug`, unique multikey `hosts`, unique partial `isDefault` (only `true`).
  The time zone stays global (`Booking:TimeZone`, `Asia/Jerusalem`). `Booking:*` env values become the
  defaults for new organizations.
- **`organizationId` (ObjectId) on**: `users`, `offices`, `bookings`, `siteSettings`, `terms`,
  `clients`, `distributionLists`, `refreshTokens`, `notifications` (plan 013), `mcpAuditLog`.
  `mcpConsents` and the OpenIddict collections stay keyed by user id (already organization-specific).
- **Index changes** (`EnsureIndexesAsync`): `users {organizationId, email}` unique (replaces
  `{email}`); `siteSettings {organizationId, key}` unique (replaces `{key}`); `terms {organizationId,
  version}` unique (replaces `{version}`); `offices {organizationId, isAvailable, createdAt}`;
  `bookings {organizationId, date, status}`. The slot guard `uniq_confirmed_slot` stays (office ids
  are global). The old unique indexes are removed by name in the migration step.
- **Pages** (decision 11): new collection `pages`
  `{ organizationId, slug, titleHe, titleEn, contentHe, contentEn, published, showInNav, order,
  updatedAt }`, unique `{organizationId, slug}`. Content is Markdown rendered by the existing
  `src/components/markdown.tsx` (React elements, never HTML). Images in pages: Markdown image syntax,
  only `https` URLs of the organization's own uploads (`org/{organizationId}/`); `markdown.tsx` gets
  image support if it is missing. Limits: 30 pages, 20 000 characters per language.
- **Images**: storage keys get the prefix `org/{organizationId}/`. `Office` gets `Images: List<string>`
  (gallery, first = card image; `ImageUrl` kept and filled from `Images[0]`). No limit on count;
  each file ≤ `Storage:MaxBytes`. Stored bytes per organization are tracked (`storageBytes` on a
  `usageCounters` row, updated on upload and delete; the month's **peak** is billed, decision 5).

### Add-ons, prices and billing
- **Billable items.** One list in code, `BillingItems`, so a key always matches code that uses it:

  | Key | Kind | Billed as | Visible |
  |---|---|---|---|
  | `base` | base | monthly, always on | now |
  | `office` | per office | monthly per office that is available (`isAvailable`), pro-rated by days | now |
  | `storage` | usage | included GB in base; overage per GB of the month's peak | now |
  | `client_invitations` | add-on | monthly (plan 013 workflow) | now |
  | `ai_assistant` | add-on | monthly (MCP, plans 011/012) | now |
  | `custom_domain` | add-on | monthly | now |
  | `email_notifications` | add-on + usage | monthly + per email over quota | **hidden until plan 003** (decision 9) |
  | `whatsapp_messages` | add-on + usage | monthly + per message over quota | hidden until a WhatsApp sender exists |
  | `booking_reminders` | add-on | monthly | hidden until plan 003 |

  Hidden keys are not seeded, not returned by any API and not shown in any UI until the plan that
  makes them work adds them.
- **Price list** — new collection `priceList`: one document per key
  `{ key, nameHe, nameEn, descriptionHe, descriptionEn, monthlyPrice, unitPrice, includedUnits,
  unitNameHe, unitNameEn, currency: "ILS", updatedAt }`, unique `key`. Seeded at startup from
  `Seed/price-list.json` (insert-only, never overwrites prices). Prices are before VAT.
- **Price overrides** — new collection `priceOverrides` `{ organizationId, key, monthlyPrice?,
  unitPrice?, includedUnits?, note }`, unique `{organizationId, key}`. A field left null uses the
  price list.
- **Price history** (decision 6) — every change of the price list or of an override writes a row to
  `priceHistory` `{ scope: "list|org", organizationId?, key, monthlyPrice, unitPrice, includedUnits,
  from: ISODate, changedById }`. The **effective price** of an item for an organization on a day =
  the override in force that day, else the price list in force that day. So a price-list change
  applies to every organization from that day on, except where an override exists.
- **Add-on periods** — new collection `addonSubscriptions`
  `{ organizationId, key, startedAt, endedAt|null, startedById, endedById }`; indexes
  `{organizationId, key, endedAt}` and unique partial `{organizationId, key}` where `endedAt` is null.
  No prices are copied here (prices come from history).
- **Usage** — new collection `usageCounters` `{ organizationId, key, month: "2026-12", count,
  peak }`, unique `{organizationId, key, month}`, updated with `$inc`/`$max` + upsert where the work
  happens. No personal data.
- **VAT** (decision 7) — new collection `platformSettings` (key/value, platform-wide, unique `key`):
  `vat_rate` (percent, default `18`), with history rows in `priceHistory` (`key: "vat"`) so a rate
  change does not alter past months. Also `statement_prefix` (e.g. `HO`) for statement numbers.
- **Billing statement** — new collection `billingStatements`, unique `{organizationId, month}`:
  ```jsonc
  { "organizationId": ObjectId, "month": "2026-11", "number": "HO-2026-11-0007",
    "periodFrom": "2026-11-01", "periodTo": "2026-11-30",
    "billTo": { "legalName": "", "companyId": "", "address": "", "email": "" },  // copy at freeze time
    "lines": [ {
        "key": "base|office|storage|client_invitations|...",
        "descriptionHe": "", "descriptionEn": "",        // e.g. "AI assistant, 10–30 Nov"
        "from": "2026-11-10", "to": "2026-11-30", "days": 21, "daysInMonth": 30,
        "quantity": 1,                                    // offices, GB over quota, emails over quota
        "unitPrice": 49.00, "amount": 34.30,
        "priceSource": "list|override" } ],
    "subtotal": 0, "vatRate": 18, "vat": 0, "total": 0, "currency": "ILS",
    "status": "open|issued|paid|void",
    "frozenAt": ISODate|null, "issuedAt": ISODate|null }
  ```
  **What each statement charges for (decision 3)**, one line each, in this order:
  1. **Base fee** — the organization's monthly base fee, pro-rated by the days the organization was
     active (not suspended) in the month.
  2. **Offices** — one line per price period: number of available offices × price per office ×
     days / days in month (an office added or made unavailable mid-month is counted by days).
  3. **Each add-on** — one line per add-on period that overlaps the month (from–to dates), monthly
     price × days / days in month; a price change mid-month splits the line in two.
  4. **Usage over quota** — storage (GB of the month's peak above the included GB) and, later,
     emails/messages above the included count, × unit price.
  5. **Subtotal (before VAT)**, **VAT** (rate in force at month end), **total**.
  Rules: days counted in `Asia/Jerusalem`; amounts rounded to 2 decimals per line
  (`MidpointRounding.AwayFromZero`); lines with amount 0 are kept so the organization sees what is
  included. Calculation only in `Services/Billing/BillingCalculator.cs`; time only from `TimeProvider`.
  The **current month is computed on read** and never stored. A past month is computed and **frozen**
  (`status: issued`) the first time anyone reads it (no background job: the API scales to zero); later
  price changes never change it. Suspended days are not billed.
- **Payments and the payment provider hook (decision 3)** — new collection `payments`
  `{ organizationId, statementId, amount, currency, method: "manual|provider", provider?,
  providerRef?, paidAt, recordedById, note }`. Interface `Services/Billing/IPaymentGateway.cs`
  (`CreatePaymentLinkAsync(statement)`, `HandleWebhookAsync(request)`), registered as
  `ManualPaymentGateway` (does nothing; the platform admin records payments by hand). A later plan adds
  a real provider (an Israeli one with recurring charges and tax-invoice issuing, or Stripe) by adding
  a class and the `Payments:Provider` setting — no data change. A statement becomes `paid` when its
  payments reach its total.
  **The statement is not a tax invoice** ("חשבונית מס"). The tax invoice/receipt is issued by the
  owner's invoicing system (or later by the payment provider); the statement number is written on it.

### Isolation rule (the core of this plan)
- New scoped service `OrgContext` (`Services/OrgContext.cs`): `Organization Current` for the request,
  resolved once by a middleware before auth. Services read the organization only from `OrgContext`,
  never from the request body.
- **Every query on an organization collection includes `organizationId`**, including lookups by id.
  An id from another organization behaves exactly like an id that does not exist (404 with the same
  code). Helpers in `Data/OrgFilters.cs` (`db.Offices.InOrg(org)`), so the filter is not written by hand.
- Services changed: `BookingService`, `BookingRules` (reads the organization's `bookingRules`),
  `OfficeService`, `ClientService`, `AdminQueryService` (users, analytics), `SettingsService`,
  `TermsSeeder` (seed per organization), `AdminClientSync` (copies a new user only to **admins of the
  same organization**), `BookingWorkflow` (plan 013), the MCP tools (plan 011: tool calls run in the
  organization of the token's user).
- Organization admins get **no** organization id, list, count or host of others in any DTO.

### API
Existing routes keep their paths; they are now scoped to the request's organization.

| Method | Path | Who | Change |
|---|---|---|---|
| GET | `/api/settings/public` | anyone | The request organization's branding, banners, currency, **booking rules**, published pages for the nav, `allowOpenSignup`; `suspended: true` for a suspended one. Never the organization id |
| POST | `/api/auth/google`, `/api/auth/dev-login` | anyone | Sign in into the request organization; 403 `organization_suspended` |
| GET | `/api/me` | user | Adds `platformAdmin: bool` |
| GET | `/api/pages/{slug}` | user (+ public when the route is public) | **New.** A published page; 404 `page_not_found` |
| GET / POST / PUT / DELETE | `/api/admin/pages`, `/api/admin/pages/{id}` | admin | **New.** Manage pages. 400 `invalid_slug`/`page_too_long`, 409 `slug_taken`/`page_limit_reached` |
| PUT | `/api/admin/settings/booking-rules` | admin | **New.** `{ openHour, closeHour, maxDaysAhead, recurringMaxDays }`; 400 `invalid_booking_rules` (0 ≤ open < close ≤ 24, 1 ≤ maxDaysAhead ≤ 365, 1 ≤ recurringMaxDays ≤ 366). Existing bookings are not changed |
| GET | `/api/admin/addons` | admin | **New.** `[{ key, name, description, enabled, since, monthlyPrice, unitPrice, includedUnits, unitName }]` (effective prices). Read-only; there is no admin route that changes add-ons or prices |
| GET | `/api/admin/billing/current` | admin | **New.** This month so far + expected full-month total: `{ month, lines, subtotal, vat, total, expectedTotal, currency }` |
| GET | `/api/admin/billing?month=yyyy-MM` | admin | **New.** A past month's statement (frozen on first read) + its payments; 404 `statement_not_found` |
| GET | `/api/admin/billing/months` | admin | **New.** Months with a statement, with total and status |
| GET / POST | `/api/platform/organizations` | platform admin | **New.** List (status, users, offices, bookings this month, this month's total) / create `{ name, slug, hosts[], adminEmail, adminName?, allowOpenSignup, billing{} }` → seeds branding defaults, booking rules from `Booking:*`, terms copy (decision 8), and the first admin as an **invited** user. 400 `invalid_slug`/`invalid_host`/`invalid_email`, 409 `slug_taken`/`host_taken` |
| GET / PUT | `/api/platform/organizations/{id}` | platform admin | **New.** Details / edit name, hosts, billing details, `allowOpenSignup` |
| POST | `/api/platform/organizations/{id}/suspend`, `/activate` | platform admin | **New.** Suspend `{ reason }` also revokes the organization's refresh and MCP tokens. 409 `cannot_suspend_default` |
| POST | `/api/platform/organizations/{id}/admins` | platform admin | **New.** Add another admin (invited, or promote an existing user of that organization) |
| PUT | `/api/platform/organizations/{id}/addons/{key}` | platform admin | **New.** `{ enabled }` → opens or ends an add-on period. 400 `unknown_addon` |
| GET / PUT / DELETE | `/api/platform/organizations/{id}/prices/{key}` | platform admin | **New.** Price override for one organization (`{ monthlyPrice?, unitPrice?, includedUnits?, note }`); DELETE returns it to the price list. 400 `invalid_price` |
| GET / PUT | `/api/platform/price-list`, `/api/platform/price-list/{key}` | platform admin | **New.** Edit the price list; the change applies from today to every organization without an override (decision 6) |
| GET / PUT | `/api/platform/settings` | platform admin | **New.** `vat_rate`, `statement_prefix` |
| GET | `/api/platform/users?organizationId=&q=` | platform admin | **New.** All users of all organizations (name, email, organization, role, status, terms) — **no client data** |
| GET | `/api/platform/bookings?organizationId=&from=&to=` | platform admin | **New.** All bookings (max 500), with organization name. No `clientId` |
| GET | `/api/platform/reports/billing?month=yyyy-MM` | platform admin | **New.** One row per organization: base, offices, each add-on, usage, subtotal, VAT, total, paid, balance; grand totals. `&format=csv` returns CSV |
| GET | `/api/platform/organizations/{id}/statements/{month}` | platform admin | **New.** The full statement (same as the organization admin sees) |
| POST | `/api/platform/organizations/{id}/statements/{month}/payments` | platform admin | **New.** Record a manual payment `{ amount, paidAt, note }`; 400 `invalid_amount` |
| POST | `/api/platform/organizations/{id}/statements/{month}/void` | platform admin | **New.** Void a statement (it is recomputed and frozen again on next read) |

All `/api/platform/*` routes use a new `.RequirePlatformAdmin()` filter (user loaded fresh from the
DB, `platformAdmin == true` and in the default organization, else 403 `platform_admin_required`).
They are **not** scoped by `OrgContext`; they take the organization id from the route.

Add-on gates: `AddonGate.IsOnAsync(org, key)` (cached 60 s). Off: `client_invitations` → the plan 013
workflow does not run; `ai_assistant` → `/mcp` and the consent page answer 403 `addon_not_enabled`
for that organization and `/ConnectAssistant` is hidden; `custom_domain` → hosts other than the
platform subdomain are not resolved. The default organization starts with all visible add-ons on,
so nothing the owner uses today turns off.

### Site
- **`src/api.ts`**: sends `X-Org-Host` (and `X-Org-Slug` when stored). Reads `?org=` once on load.
- **Suspended organization**: a full-page "This site is not available right now" when
  `settings.suspended`, or on 403 `organization_suspended` anywhere.
- **Booking rules**: `/BookOffice` (`bookOffice.tsx`) uses the hours and days-ahead from
  `settings.bookingRules` instead of fixed values (the server still enforces them).
- **Pages**: new route `/Page?slug=` (`page.tsx`, signed-in or public per page flag), nav links for
  `showInNav` pages.
- **Organization admin**:
  - `/AdminMenu` (`adminMenu.tsx`) and `/SiteSettingsPage` (`siteSettings.tsx`): read-only
    **"Your add-ons"** list (on/off badge, since date, price). Text "To change add-ons, contact the
    platform" (no platform name or other organizations).
  - `/SiteSettingsPage`: **"Monthly cost"** card — this month so far and expected total, lines
    (base, offices, each add-on with dates, usage over quota), before VAT / VAT / total; month picker
    for past statements with status (issued / paid) and statement number. **"Booking rules"** section.
  - `/AdminPages` (`adminPages.tsx`): list, create, edit (he/en tabs, Markdown, preview, image
    upload), publish, show in nav, order.
  - `/AdminOffices` (`adminOffices.tsx`): many images per office (upload, reorder, delete, cover).
    `/BookOffice` shows the gallery (swipe on phone).
- **Platform admin** (route flag `platform`; nav item "Platform" only when `me.platformAdmin`):
  - `/PlatformOrganizations` (`platformOrganizations.tsx`): list, status, this month's total, "New organization".
  - `/PlatformOrganization?id=` (`platformOrganization.tsx`): details, edit, admins, **add-on
    switches**, **price overrides** per item, statements with "Record payment", Suspend / Activate
    (`confirmSheet` + reason).
  - `/PlatformPrices` (`platformPrices.tsx`): price list and VAT rate.
  - `/PlatformUsers`, `/PlatformBookings` (`platformUsers.tsx`, `platformBookings.tsx`): all
    organizations, filter by organization.
  - `/PlatformReports` (`platformReports.tsx`): month picker, one row per organization with
    expandable lines, totals, paid/balance, "Download CSV".
- **i18n** (`en` + `he`): `platform`, `organizations`, `organization`, `newOrganization`, `slug`,
  `hosts`, `firstAdminEmail`, `suspend`, `activate`, `suspendedReason`, `siteNotAvailable`,
  `addons`, `yourAddons`, `addonOn`, `addonOff`, `addonSince`, `contactPlatformToChange`,
  `monthlyCost`, `costSoFar`, `expectedMonthTotal`, `baseFee`, `perOffice`, `usageOverQuota`,
  `includedUnits`, `beforeVat`, `vat`, `totalWithVat`, `statementNumber`, `statementIssued`,
  `statementPaid`, `recordPayment`, `balance`, `priceList`, `priceOverride`, `usePriceList`,
  `billingReport`, `downloadCsv`, `bookingRules`, `openHour`, `closeHour`, `maxDaysAhead`,
  `pages`, `newPage`, `showInNav`, `published`, `officeImages`, `setAsCover`, and error keys
  `organization_suspended`, `platform_admin_required`, `addon_not_enabled`, `slug_taken`,
  `host_taken`, `invalid_slug`, `invalid_host`, `unknown_addon`, `invalid_price`, `invalid_amount`,
  `cannot_suspend_default`, `statement_not_found`, `invalid_booking_rules`, `page_not_found`,
  `page_too_long`, `page_limit_reached`.
- Icons (`src/ui/icon.tsx`): `building`, `receipt`, `toggle`, `page` if not present.
- `src/types/api.ts`: `Organization`, `AddonView`, `BillingStatement`, `BillingLine`, `Payment`,
  `PriceItem`, `PriceOverride`, `BookingRulesDto`, `PageDto`, `PlatformUserRow`,
  `PlatformBookingRow`, `BillingReportRow`; `Me.platformAdmin`, `Office.images`,
  `PublicSettings.bookingRules`/`pages`/`suspended`.

### Migration (existing data)
`Services/OrganizationMigrator.cs`, runs at startup after `EnsureIndexesAsync`, idempotent (like
`FieldEncryptionMigrator`):
1. If no organization exists, create the **default organization** (`isDefault: true`, name from
   `brand_title` or "HourOffice", slug `main`, hosts from `Platform:DefaultHosts`, booking rules from
   `Booking:*`, all visible add-ons on).
2. Set `organizationId` = default on every document of the listed collections that has none.
3. Remove the old unique indexes `email_1`, `key_1`, `version_-1` if they exist; create the new ones.
4. Set `platformAdmin` on users matching `Platform:AdminEmails`.
5. Seed the price list (all prices 0 until the platform admin sets them) and `vat_rate` = 18.

### Docs
`.doc/glossary.md` (terms above), `.doc/architecture.md` (tenant resolution, `OrgContext`, isolation
rule, new collections and routes, billing calculation), `.doc/operations.md` (`Platform__AdminEmails__N`,
`Platform__DefaultHosts__N`; runbook "Add a new organization": Pages custom domain → DNS → Google
OAuth origin → create in `/PlatformOrganizations`; "Monthly billing": open `/PlatformReports`, issue
tax invoices, record payments), `.doc/product-definition.md` (new acceptance criteria). `docs/PLAN.md`
is not edited; this plan overrides its single-business assumption.

Out of scope:
- A real payment provider, automatic charging, and issuing tax invoices/receipts (a later plan uses
  `IPaymentGateway`).
- Email, WhatsApp and reminder add-ons (added by plan 003 and later).
- Self-service sign-up of a new organization; deleting an organization and its data (suspend only).
- Impersonating ("log in as") an organization admin; moving a user between organizations.
- Named packages (Small/Medium/Large); per-organization currency or time zone.
- Fonts, extra colors and layout changes in branding (only pages + images are added).

## Assumptions
- One platform domain is bought (e.g. `houroffice.co.il`) so organizations get subdomains; until then
  `?org=<slug>` works on `houroffice.pages.dev`.
- Cloudflare Pages allows enough custom domains (100 per project) for the first organizations.
- Tens of organizations, so in-memory caches of organizations and prices are fine.
- Israeli VAT is 18% (set in `/PlatformPrices`; change it there if it changes).
- The statement is an internal document; legal tax invoices come from the owner's invoicing system.
- Plans 008, 011, 012, 013 are merged (or rebased) before phase 1, so their collections get
  `organizationId` in the same migration.

## Open Questions
All twelve were answered on 2026-11-30 (see "Decisions"). Remaining small ones, with recommendations:

1. **Prices themselves** (base, per office, each add-on, included GB, price per GB). *Recommended:*
   set them yourself in `/PlatformPrices` after phase 3; the plan seeds 0 so nothing is charged by
   mistake.
2. **Statement number format.** *Recommended:* `{prefix}-{yyyy}-{MM}-{4-digit sequence per month}`,
   prefix `HO`.
3. **Pages for signed-out visitors?** *Recommended:* yes, a per-page "public" flag (default off), so an
   About/Contact page can be linked from the login screen.

## Steps
Phase 1 — organizations, isolation, booking rules (`feat/organization`)
1. Glossary + architecture docs for the new terms.
2. `Organization` model, collection, indexes; `organizationId` on the listed models.
3. `OrgContext` + resolution middleware (host → slug → default) + cache; `OrgFilters` helpers.
4. `OrganizationMigrator` (default organization, backfill, index swap, platform admins).
5. Auth: sign-in per organization, `org` claim, organization check in `RequireUser`/`RequireAdmin`,
   `organization_suspended`, `RequirePlatformAdmin`, `Platform:*` options.
6. Scope every service and endpoint (bookings, offices, users, analytics, settings, terms, uploads,
   clients, distribution lists, admin client sync, invitations, MCP tools).
7. Booking rules per organization (`BookingRules`, admin route, public settings, `/BookOffice`).
8. Dynamic CORS from organization hosts.
9. Platform API + pages: organizations, suspend/activate, admins, all users, all bookings.
10. Site: `X-Org-*` headers, suspended page.
11. Isolation test suite + e2e for a second organization.

Phase 2 — add-ons and prices (`feat/organization-addon`)
12. `priceList`, `priceOverrides`, `priceHistory`, `addonSubscriptions`, `usageCounters`,
    `platformSettings` + seed; `AddonGate`; gates on invitations, MCP, custom domain.
13. Platform add-on switches, price list, overrides, VAT; organization admin read-only add-on view.

Phase 3 — billing (`feat/organization-billing`)
14. `BillingCalculator`, `billingStatements` (freeze on first read), numbering.
15. `payments`, `IPaymentGateway` + `ManualPaymentGateway`, record payment / void.
16. Organization admin "Monthly cost" card + past statements; platform billing report + CSV.

Phase 4 — design (`feat/organization-design`)
17. Office galleries (`Office.Images`), storage prefix per organization, storage peak counter.
18. Pages (`pages` collection, admin editor, `/Page`, nav links, Markdown images).
19. Runbook for organization hosts and the `custom_domain` add-on.

## Validation
Backend tests (`backend/HourOffice.Tests`: new `OrganizationTests`, `IsolationTests`, `AddonTests`,
`PriceTests`, `BillingTests`, `PageTests`; `TestApp` gets `CreateOrganizationAsync(slug)` and
`LoginAsync(email, org)` that sends `X-Org-Slug`):
- Existing tests pass unchanged (they run in the default organization).
- Migration: pre-plan data gets one default organization, every document has `organizationId`, old
  unique indexes are gone; running it twice changes nothing.
- **Isolation, for every organization-scoped route**: an id from org A used in org B gets the same 404
  code as a random id; list routes of org B never contain org A's items; a token from org A sent with
  `X-Org-Slug` of org B → 401.
- Same email signs in to org A and org B → two user ids; each sees only its own bookings.
- Organization admin responses never contain `organizationId` or another organization's name (JSON scan).
- Admin client sync: a new user in org B is added only to org B's admins' client lists.
- Platform routes return no client data and no `clientId`; 403 `platform_admin_required` for an
  organization admin and a user; `platformAdmin` cannot be set through any non-config path.
- Create organization: the invited admin signs in on the new organization and is admin; terms version
  1 equals the default organization's current terms; `slug_taken` / `host_taken` / `invalid_slug`.
- Suspend: sign-in → 403; existing token → 403; refresh fails; public settings `suspended: true`;
  activate restores; default → 409 `cannot_suspend_default`; suspended days are not billed.
- Booking rules: org A open 10–18 rejects a 09:00 booking (400) while org B accepts it;
  `invalid_booking_rules` for open ≥ close.
- Add-ons: on/off opens/closes exactly one period; `client_invitations` off → no notifications;
  `ai_assistant` off → `/mcp` 403 `addon_not_enabled`; hidden keys (`email_notifications`) are not
  returned anywhere and `PUT .../addons/email_notifications` → 400 `unknown_addon`.
- Prices (`FakeClock`): a price-list change on the 16th bills days 1–15 at the old price and 16–30 at the
  new one for an organization without an override; an organization with an override is unchanged;
  deleting the override returns to the list price from that day.
- Billing: add-on on from the 10th of a 30-day month → 21/30; 3 offices then a 4th from the 16th →
  two office lines; storage peak 3.4 GB with 2 GB included → 1.4 GB × price; subtotal + VAT 18% =
  total, rounding per line; current month not stored; past month frozen on first read and unchanged
  after later price changes; statement number unique and sequential per month; payments equal to the
  total → `paid`; CSV has one row per organization.
- Pages: org B cannot read org A's page by slug; unpublished → 404 for users; limits enforced; no HTML
  rendered (Markdown only).
- Images: uploads of org A stored under `org/{A}/`; an office with 20 images returns them in order.

Frontend: `npm run typecheck`, `npm run lint`, `npm run build` pass.
E2E (`e2e/smoke.mjs`, he + en, phone): second-organization pass with `?org=` — its branding shows,
its admin sees only its office, add-ons list and monthly-cost card render (before VAT / VAT / total),
a published page opens from the nav, the suspended page shows after suspend. Screenshots in `.orchestrate/`.

## Risks
- **A missed `organizationId` filter leaks data between organizations** (the worst failure).
  Mitigation: `OrgFilters` helpers, review of every `db.*.Find`, the isolation suite running every
  route against two organizations, and a `security-reviewer` pass before each merge.
- Host header spoofing: the header only *chooses* the organization; the token's `org` claim and the
  user's `organizationId` must match, so a spoofed header gives no access to data.
- Google OAuth needs each new host as an authorized origin (manual step; forgetting it breaks sign-in
  for that organization only).
- Billing mistakes cost money and trust: every amount is shown with its lines and dates, past months
  are frozen, prices start at 0, and the calculator has its own test class with fixed dates.
- The statement could be mistaken for a tax invoice: it is labeled "Billing statement — not a tax
  invoice" in he/en.
- Pages with Markdown images: only the organization's own upload URLs are allowed (no tracking images,
  no HTML), so no XSS.
- MCP (plan 011) consent page and issuer are single-host; consent must run on the user's organization
  host → covered by MCP tests with a second organization.
- Scope is large: four phases, each a separate PR; phase 1 is the biggest.

## Rollout Order
1. Phase 1. Release only after an Atlas backup; the migration runs on startup. The live site keeps
   working as the default organization.
2. Create a test organization in production with `?org=` and check isolation by hand on a phone.
3. Phase 2 (add-ons and prices, all 0), then phase 3 (billing); set real prices after phase 3.
4. Phase 4 (galleries, pages). Buy the platform domain and move the first real organization to its
   subdomain.

## Rollback
- Each phase is its own release; roll back with the previous Cloud Run revision + previous Pages
  deployment (`.plan/010` one-click rollback).
- Data changes are additive (`organizationId` field, new collections). The previous API version ignores
  extra fields (`IgnoreExtraElements`). Only the unique-index swap needs a manual step on rollback:
  recreate `users {email}` unique (works while no email exists in two organizations) — documented in
  `.doc/operations.md`. Booking rules fall back to `Booking:*` in the old version.
- New collections can stay in place; the old version never reads them. Frozen statements and recorded
  payments are kept, so no billing history is lost.
