# UTM Tracking Taxonomy Manager — Complete Project Reference

A single, complete reference for this project: what it is, everything it does, how it's
built, how the data is modeled, how it's deployed, and the decisions behind it. Written
to stand on its own — no need to cross-reference `README.md` or `CLAUDE.md` to get the
full picture (though those remain the day-to-day working docs: `README.md` for setup,
`CLAUDE.md` for AI-session context).

---

## 1. What this is

A **multi-tenant PHP/MySQL web app** that replaces a spreadsheet-driven UTM/tracking
taxonomy workflow. The original artifact was a single file, `UTM_Parameter.xlsx`, with
one tab per category (verticals, services, page types, form types, funnel stages,
events, lead magnets, traffic types) and a `URL` sheet where someone hand-assembled
tracking links and GA4/CRM code snippets by copy-pasting between tabs. That process had
no validation, no access control, no audit trail, and was entirely dependent on one
person's spreadsheet formulas.

This app turns that into a real, governed, multi-user system: each company (tenant) gets
its own login and manages its own landing pages, UTM/event taxonomy, campaign UTM links
(including full ad-platform campaign briefs), and auto-generated GA4/CRM tracking
snippets — validated on entry, auditable, and exportable.

**Live/target deployment**: `utm.easi7.in`, via cPanel shared hosting.

---

## 2. Tech stack

| Layer | Choice | Why |
|---|---|---|
| Language/runtime | PHP 8+ | Universally available on shared hosting |
| Database | MySQL / MariaDB via PDO | One DB, available on virtually all shared hosting plans |
| Framework | **None** — hand-rolled MVC-lite | No Composer/build step possible on target hosting |
| Dependency manager | **None** — zero Composer packages | Target hosting has no SSH/`composer install` |
| Frontend | Server-rendered PHP templates + vanilla JS | No build step, no bundler, no npm at runtime |
| Styling | Plain CSS with CSS custom properties (design-system tokens) | No Sass/Less compile step |
| Spreadsheet export | From-scratch `.xlsx` writer (`App\Core\XlsxWriter`, uses PHP's built-in `ZipArchive`) | No PhpSpreadsheet/Composer |
| Deployment | cPanel's native **Git™ Version Control** feature | No FTP, no GitHub Actions, no CI/CD pipeline, nothing leaves the server |

This is a deliberate, constraint-driven stack: the target users are small
companies/agencies on ordinary shared hosting with no SSH, no ability to run a build
step, and often nothing but a browser, cPanel, and phpMyAdmin. Every architectural
choice below traces back to that one constraint.

---

## 3. Architecture

### 3.1 MVC-lite layering

```
App\Core\*         Router, Database, Auth, Request, Response/View, Csrf, Config,
                    Str, Url, TenantContext, Flash, XlsxWriter, helpers.php
     ↓
App\Models\*        BaseModel + one class per table/entity
     ↓
App\Controllers\*   BaseController + one class per module
     ↓
App\Views\*         Plain PHP templates, no template engine (no Blade/Twig)
```

- **Autoloading**: a ~15-line hand-written `spl_autoload_register` callback
  (`App\Core\Autoload`) maps `App\Xyz\ClassName` → `app/Xyz/ClassName.php`. No Composer
  autoloader.
- **Routing**: a small `Router` class matches `{param}` path segments against
  registered patterns and dispatches to `[ControllerClass::class, 'method']`. Routes are
  declared in `app/routes.php` (auth/dashboard) plus `app/routes/master_data.php` (the
  repetitive 9-module CRUD loop) and `app/routes/modules.php` (everything else).
- **Clean URLs**: every link is a real path (`/login`, `/campaigns/edit/3`), never
  `index.php?r=...`. `App\Core\Url::to()` builds these; the root `.htaccess`
  (`mod_rewrite`) turns them back into requests on real Apache/cPanel hosting. Locally,
  since PHP's built-in server doesn't read `.htaccess`, a small `dev-router.php` script
  mimics the rewrite so local URLs behave identically to production.

### 3.2 Multi-tenancy

- **One shared MySQL database.** Every tenant-owned table carries a `tenant_id` column.
  This fits shared hosting, where you typically get exactly one (or very few) databases.
- **Tenant resolved from the logged-in user**, not by subdomain — `users.tenant_id`
  decides which workspace you're in (`App\Core\TenantContext::id()`/`requireTenant()`).
  No wildcard DNS or per-tenant vhost configuration needed; the entire app runs on one
  domain.
- **Enforced centrally, not per-controller.** `App\Models\BaseModel` bakes
  `WHERE tenant_id = ?` into every generic query (`all()`, `find()`, `create()`,
  `update()`, `delete()`, `findByColumn()`, `count()`). A bug in one controller can never
  leak another tenant's rows, because the isolation lives one layer down from
  application logic.
- **Self-service signup**: registering creates a new tenant + its first user as Owner,
  in one DB transaction, and seeds two default Snippet Templates.
- **Invite links**: an admin+ generates a single reusable, regenerable token per tenant
  (`tenants.invite_token`/`invite_role`/`invite_enabled`) so teammates can self-register
  into the *same* tenant — choosing their own password — instead of everyone spinning up
  a new company. Regenerating invalidates the old link; disabling flips `invite_enabled`
  off without deleting the token. The lookup
  (`Tenant::findByInviteToken()`) is scoped to `invite_enabled = 1 AND status = 'active'`,
  so suspending a tenant silently kills its invite link too.

### 3.3 Roles (RBAC)

A simple linear hierarchy: `viewer < editor < admin < owner`
(`App\Core\Auth::hasAtLeast()` / `requireRole()`), checked both server-side on every
write/delete action and hidden/shown in the UI. A separate, orthogonal
`is_super_admin` flag (not tied to any `tenant_id`) gates the cross-tenant platform back
office.

| Role | Can do |
|---|---|
| Viewer | Read-only access to everything in their tenant |
| Editor | Create/edit content (landing pages, tracking configs, campaigns, custom variables, …) |
| Admin | Everything Editor can, plus delete records, manage Users & Roles, manage the invite link |
| Owner | Everything Admin can; one per tenant from signup, can't be demoted by itself |
| *(separate)* Super Admin | Platform back office only — list/suspend/reactivate any tenant's workspace. Not part of the per-tenant ladder. |

### 3.4 Master-data CRUD pattern

Nine of the original spreadsheet's tabs (Verticals, Services, Page Types, Form Types,
Form Locations, Funnel Stages, Events, Lead Magnets, Traffic Types) are near-identical
in shape: `name`, maybe a `short_code`/`slug`, `description`, `status`
(active/inactive), audit columns (`created_by`/`updated_by`/timestamps). Rather than
writing bespoke CRUD six times over, `App\Models\BaseModel` and
`App\Controllers\BaseController` implement the whole lifecycle generically:

- `BaseModel`: `all()`, `allActive()`, `find()`, `create()`, `update()`, `delete()`,
  `findByColumn()` (case-insensitive name lookup, used by CSV importers),
  `count()`.
- `BaseController`: CSRF verification on every write, role gating
  (`$writeRole`/`$deleteRole`), an `afterSave()` hook for persisting related data
  alongside the main record (e.g. Custom Variable options, keyword/targeting rows),
  CSV export via `streamCsv()`/`resolveExportRows()` (strips `tenant_id`, resolves
  `created_by`/`updated_by` IDs to real names).

Adding a new simple module is "copy `Vertical.php` + `VerticalController.php` +
`app/Views/verticals/*`, rename, adjust fields" — no new plumbing needed.

### 3.5 Token substitution (`{{token}}`)

One generic substitution engine (`App\Models\SnippetTemplate::render()`) is reused
across three different features:
1. **Snippet Templates** — the actual GA4/CRM JS code blocks.
2. **Naming Conventions** — tenant-defined patterns for `form_id` and Campaign names.
3. (Indirectly) **Custom Variables** — each becomes a `{{key_name}}` token usable in
   both of the above.

### 3.6 Security baseline

- Every query via PDO prepared statements — no string-concatenated SQL anywhere.
- Every output escaped via `htmlspecialchars()` (the `e()` helper).
- Every form carries a CSRF token; field name is **`_csrf`** (not `csrf_token`) —
  verified server-side via `Csrf::verifyRequest()` on every POST.
- Passwords hashed with `password_hash()` (bcrypt), verified with `password_verify()`;
  session ID regenerated on login/logout.
- Role checks gate every write/delete action server-side (never just hidden in the UI).
- `config/config.php` (real DB credentials) is git-ignored; only
  `config/config.sample.php` (placeholders) is committed.

---

## 4. Complete module list

| Module | Route base | What it does |
|---|---|---|
| Verticals | `verticals` | Business vertical taxonomy: name + short code (e.g. "Digital Transformation" / `DT`) |
| Services | `services` | Belongs to a Vertical; has a URL-safe slug and a display name (`{{service}}` vs `{{service_name}}` tokens) |
| Page Types | `page-types` | e.g. `assessment_landing_page` with short code `lp` |
| Form Types | `form-types` | Lead-capture form type registry |
| Form Locations | `form-locations` | Where on a page a form sits (hero, footer, popup, …) |
| Funnel Stages | `funnel-stages` | Ordered funnel-stage taxonomy |
| Events | `events` | GA4 event-name registry |
| Lead Magnets | `lead-magnets` | Name + asset URL + owning Vertical/Service |
| Traffic Types | `traffic-types` | `utm_cv` values (e.g. `mar`/`abm`) |
| **Landing Pages** | `landing-pages` | name/URL/type/owner/status (draft/live/archived); **CSV bulk import** with a downloadable template — references other modules by human-readable name/email (`BaseModel::findByColumn()`), an unmatched reference warns instead of failing the row |
| **Tracking Configurations** | `tracking-configs` | Links a Landing Page to the full taxonomy, auto-builds a unique, immutable `form_id` from the tenant's Naming Convention pattern, live-renders GA4 + CRM snippets from the tenant's Snippet Templates. Two CSV export modes: basic-details-+-snippets and full-details-+-snippets |
| **Snippet Templates** | `snippet-templates` | Per-tenant, fully editable, `{{token}}`-based JS code blocks. Two seeded defaults reproduce the original sheet's GA4 `dataLayer` push and CRM lead-object snippet. Each template has a toggle for whether it applies to Tracking Configs |
| **Campaign / UTM Link Builder** | `campaigns` | See §5 below — this is the largest and most actively developed module |
| **Ad Channels** | `channels` | Per-tenant channel presets (Google Ads Search, Meta Ads, LinkedIn Ads, Email, Organic, …) with default/recommended `utm_source`/`utm_medium`, a relabeled "keyword" field where relevant, channel-specific extra query params, and a `platform_type` classification (`google_ads`/`meta_ads`/`linkedin_ads`/`other`) |
| **Custom Variables** | `custom-variables` | Tenant-defined data-layer keys beyond the 9 built-in taxonomy tables — `static_list` (with managed options) or `free_text`, each independently scoped to show on Tracking Configs and/or Campaigns. Becomes a `{{key_name}}` token everywhere |
| Users & Roles | `users` | Owner/Admin/Editor/Viewer per tenant. Admin can create a user directly (temp password, no outbound email) or share an **Invite Link** |
| Company Settings | `tenant-settings` | Tenant profile + **Naming Conventions** (the `{{token}}` patterns for `form_id` and Campaign names) |
| Super Admin | `super-admin` | Platform back office: list/suspend/reactivate any tenant's workspace. Gated by `is_super_admin`, not `tenant_id` |
| Dashboard | `dashboard` | Landing page after login; summary stats |

All master-data modules support `status` (active/inactive), a description field, full
audit trail, and CSV export with resolved (not raw-ID) values.

---

## 5. The Campaign / UTM Link Builder, in detail

This module does two distinct jobs:

### 5.1 UTM tracking link generation

Pick a Landing Page (auto-fills the destination URL) or type any URL, choose an Ad
Channel (auto-fills `utm_source`/`utm_medium` from GA4-recommended values and reveals
channel-specific extra parameters, e.g. Google Ads' `{keyword}`/`{device}`/
`{matchtype}` ValueTrack placeholders), live-previews the generated URL. Keyword
(`utm_term`) is only required for search-type channels. **`utm_cv` (Traffic Type) is a
required field here** — not just on Tracking Configs — because it has to be a real
query parameter on the actual clicked link for landing-page scripts to read it via
`getUrlParam('utm_cv')`.

### 5.2 Full campaign brief (added later, no approval workflow)

The same Campaign record also holds a full ad-platform campaign brief:

- **Shared fields** (every platform): objective-adjacent budget type/amount, currency,
  bidding strategy, bid amount, start/end date.
- **One fixed settings form per platform**, shown/hidden based on the selected
  channel's `platform_type`:
  - **Google Ads** (also covers Microsoft/Bing Ads): campaign type, objective, bidding
    strategy, bid amount, networks (checkboxes), languages, devices (checkboxes), and a
    repeatable **Keywords** table (keyword / match type / negative flag).
  - **Meta Ads**: objective, buying type, bidding strategy, bid amount, placements
    (checkboxes), ad format, and a repeatable **Targeting** table (criterion
    type/value — location, age range, interest, custom audience, …).
  - **LinkedIn Ads**: objective, ad format, bid type, bidding strategy, bid amount, and
    its own **Targeting** table (job title, industry, seniority, company size, …).
  - **Other** (Email, Organic, Referral, …): no ad-platform settings shown.
- Deliberately **no approval/draft workflow** — these are just extra fields on the
  existing record, not gated behind a sign-off step.
- A hidden fieldset's inputs still get submitted on form POST, so fields that exist in
  more than one platform's fieldset (objective, bidding strategy, bid amount, and the
  Meta/LinkedIn targeting rows) use **platform-prefixed field names**
  (`google_objective`, `meta_objective`, `meta_targeting_type[]`,
  `linkedin_targeting_type[]`, …). `CampaignController` resolves which prefix to
  actually persist by looking up the selected channel's *real* `platform_type` in the
  database — never trusted from a hidden client-side field — and explicitly clears the
  other platforms' columns on save, so switching a campaign's channel can't leave stale
  cross-platform data sitting in the row.

### 5.3 Exports

Three distinct export paths, each reachable per-campaign or as a bulk "select
campaigns, export" action from the index:

1. **CSV** (`campaigns/export`) — flat, one row per campaign, all FKs resolved to
   names, not raw IDs.
2. **Full-details `.xlsx`** (`campaigns/export-excel[/{id}]`,
   `export-excel-selected`) — a real multi-sheet Excel workbook (Campaigns / Platform
   Settings / Keywords / Targeting sheets) built by `App\Core\XlsxWriter`, a
   from-scratch OOXML writer using PHP's built-in `ZipArchive` — no
   PhpSpreadsheet/Composer dependency.
3. **Google Ads Editor / Bulk Actions-style bulk-upload CSV**
   (`campaigns/export-google-bulk[/{id}]`, `export-google-bulk-selected`) — only for
   campaigns on a `google_ads`-classified channel; one row per entity (Campaign, its
   Ad Group, each Keyword), sharing one column set, matching the shape of Google's own
   bulk-upload template. **Deliberately doesn't emit Ad rows** (headlines/final URL) —
   this app collects no ad creative, and fabricating placeholder ad copy for someone to
   upload into a live account would be actively wrong. The column set is a best-effort
   match to Google's real template, not guaranteed identical, since Google's own format
   varies by account/campaign type and changes over time — the UI explicitly tells
   users to verify against their account's own downloaded template before a real
   upload.

---

## 6. Universal by design: Custom Variables + Naming Conventions

The 9-module taxonomy is a starting point, not a hardcoded schema — this was an
explicit design goal: let a tenant add/remove their own data-layer variables without a
code change, and control how `form_id`/Campaign names are built.

**Rejected approach**: collapsing the 9 existing modules into a full
Entity-Attribute-Value system. More architecturally "pure," but means rewriting and
data-migrating 9 already-working, already-tested modules for no functional gain beyond
what was actually asked for.

**Chosen approach**: additive — Custom Variables sit alongside the fixed taxonomy,
deliberately reusing patterns already proven in the codebase (the `{{token}}`
substitution engine, the dynamic extra-field JS rendering pattern from Channel extra
params) rather than introducing new ones.

Real example, reproduced exactly from an actual customer's spreadsheet formula: given
Custom Variables `format`, `objective`, `date`, `version`, the Naming Convention pattern

```
PA{{seq}}-{{service_vertical}}-{{service_name}}-{{channel}}-{{format}}-{{objective}}-{{date}}-{{version}}
```

produces

```
PA1-DT-CPQ-GA-RSA-Traffic-Aug2026-V1
```

— the original spreadsheet naming convention, reproduced without a spreadsheet formula.

---

## 7. Data model (complete table list)

| Table | Purpose |
|---|---|
| `tenants` | One row per company; naming-convention patterns, invite-link fields, `next_campaign_seq` |
| `users` | `tenant_id` (nullable for platform super admins), role, `is_super_admin` |
| `audit_logs` | Generic action/entity audit trail, tenant-scoped |
| `verticals`, `services`, `page_types`, `form_types`, `form_locations`, `funnel_stages`, `events`, `lead_magnets`, `traffic_types` | The 9 original fixed taxonomy tables |
| `channels` | Ad Channel presets incl. `platform_type` |
| `custom_variables`, `custom_variable_options`, `custom_variable_values` | Tenant-defined variables; `custom_variable_values` is polymorphic (`entity_type`/`entity_id`) shared between Tracking Configs and Campaigns |
| `landing_pages` | Landing page registry |
| `snippet_templates` | Per-tenant `{{token}}`-based JS snippet definitions |
| `tracking_configs` | Links a landing page to the taxonomy; holds the generated `form_id` |
| `campaigns` | UTM link fields + the full campaign brief fields (objective, budget, bidding, schedule, platform-specific columns, `seq_number`) |
| `campaign_keywords` | Google Ads keyword rows (real FK + `ON DELETE CASCADE` from `campaigns`) |
| `campaign_targeting` | Meta/LinkedIn audience-targeting criterion rows (same FK/cascade pattern) |

`database/schema.sql` creates and seeds all of the above in one import, for a brand-new
install. It is **only imported once** — every schema change made after the initial
build ships as a separate numbered file.

### Database migrations (chronological)

1. `2026_08_11_campaigns_channels.sql` — Ad Channels module + campaign channel fields
2. `2026_08_18_custom_variables_and_naming.sql` — Custom Variables/options,
   `tracking_config_values`, `custom_variable_values`, tenant naming-pattern columns
3. `2026_08_25_channel_mediums_and_snippet_scope.sql` — channel recommended mediums,
   `snippet_templates.applies_to_tracking_config`
4. `2026_09_01_campaign_traffic_type_and_valuetrack_fix.sql` — `campaigns.traffic_type_id`
   + FK, retroactive data fix un-encoding `%7B`/`%7D` in already-saved `generated_url`
   values
5. `2026_09_08_org_invite_links.sql` — `tenants.invite_token`/`invite_role`/`invite_enabled`
6. `2026_09_15_campaign_seq_number.sql` — `tenants.next_campaign_seq` +
   `campaigns.seq_number`, so the `{{seq}}` naming token stops reusing numbers after a
   delete
7. `2026_09_15_campaign_full_details.sql` — `channels.platform_type`, the full campaign
   brief columns on `campaigns`, `campaign_keywords`, `campaign_targeting`

A fresh install that imports the current `schema.sql` already has everything above and
should skip the `migrations/` folder entirely — each file says so at the top.

---

## 8. Known gotchas / decisions worth remembering

- **ValueTrack placeholders must stay literal.** `http_build_query()` percent-encodes
  `{`/`}` like any other character, but Google/Bing Ads only recognize `{keyword}`,
  `{device}`, `{matchtype}`, etc. **unencoded** at click time. Fixed via
  `CampaignController::unencodeValueTrackBraces()` (PHP) and a mirrored JS function in
  `campaign-builder.js`, applied after `http_build_query()`.
- **`utm_cv` belongs on the Campaign URL Builder itself**, not just Tracking Config
  snippet tokens — it has to be a literal query parameter on the generated link.
- **CSV exports must resolve FKs to names**, never raw DB IDs.
- **`{{service}}` vs `{{service_name}}`**: the former is the URL-safe slug (`cpq`), the
  latter the display name (`CPQ`). Naming-convention patterns that need the display
  form must use `{{service_name}}`.
- **Campaign full-details fields are server-resolved by platform, never trusted from
  the client** — see §5.2.
- **Invite links are a single reusable, regenerable token per tenant**, not a
  per-invitee/single-use table.
- **CSRF field name is `_csrf`**, easy to get wrong when testing with curl by hand.
- **Clean URLs require `dev-router.php` locally** — plain `php -S` doesn't read
  `.htaccess`.

---

## 9. Local development

```bash
# 1. Create + seed a local database
mysql -u root -e "CREATE DATABASE utm_taxonomy CHARACTER SET utf8mb4;"
mysql -u root utm_taxonomy < database/schema.sql

# 2. Configure
cp config/config.sample.php config/config.php
# edit config/config.php with local DB credentials

# 3. Run
php -S localhost:8000 -t public dev-router.php
```

Open `http://localhost:8000/login` — demo account `demo@solidpro-es.com` /
`Passw0rd!` (tenant "Solidpro (Demo)", id 1), or register a new workspace.

**Verification discipline used throughout this project's history** (repeat before
committing any change): `php -l` across all touched PHP files, `node --check` on
touched JS, apply any new migration to the local dev DB, then verify behavior with
either curl-based server-side checks (log in with a cookie jar, POST the flow, assert
against MySQL directly) or a real browser pass — never trust "the code looks right"
alone.

---

## 10. Deployment

### 10.1 Plain shared hosting (any cPanel-style host, FTP/File Manager upload)

1. Create a MySQL database + user in cPanel → MySQL Databases.
2. Import `database/schema.sql` once via phpMyAdmin.
3. Upload the files.
4. Copy `config/config.sample.php` → `config/config.php`, fill in real DB credentials
   and `app.url`.
5. Point the domain's document root at `/public` if possible (keeps `/app`, `/config`,
   `/database` outside the web-servable path); otherwise the root `.htaccess` forwards
   everything to `/public`.
6. Confirm `mod_rewrite` is on (default on essentially all cPanel/Apache hosting).
7. Visit the site, log in with the demo account or register a new company.

No `composer install`, no build step, no queue/cron/Redis required.

### 10.2 cPanel Git Version Control (this project's actual deploy path, `utm.easi7.in`)

`.cpanel.yml` at the repo root drives cPanel's native **Git™ Version Control** feature —
not FTP, not GitHub Actions, no credentials ever leave the server. cPanel clones the
repo itself; clicking **Deploy HEAD Commit** runs the copy tasks defined in
`.cpanel.yml`, which copy `app/`, `public/`, `database/`, and `.htaccess` from whatever
commit is checked out into the live app directory. It never touches
`config/config.php` or the database.

One-time setup:
1. cPanel → **Git™ Version Control** → Create → clone this repo (branch `main`) into a
   *working* path (e.g. `repositories/utm_params`), **not** the live site folder.
2. cPanel → **Domains** → set `utm.easi7.in`'s document root to `utm.easi7.in/public`.
3. Upload `config/config.php` to `$HOME/utm.easi7.in/config/config.php` by hand once
   (git-ignored on purpose — this deploy never overwrites it).
4. Import `database/schema.sql` via phpMyAdmin once.

Every subsequent deploy is two clicks: **Manage** → **Pull or Deploy** tab → **Update
from Remote**, then **Deploy HEAD Commit**.

### 10.3 After deploying code that needs a migration

Migrations are **never** run automatically by a deploy. After deploying code that adds
a new migration file, run it by hand via phpMyAdmin (or
`mysql -u ... -p dbname < database/migrations/xxx.sql`) before using the new feature in
production.

---

## 11. Extending the app

- **New simple master-data module**: copy the pattern in `app/Models/Vertical.php` +
  `app/Controllers/VerticalController.php` + `app/Views/verticals/*` — `BaseModel`/
  `BaseController` give tenant scoping, CSRF, roles, and CSV export for free.
- **New snippet integration** (e.g. a different CRM): tenants add a new Snippet
  Template from Settings → Snippet Templates — no code change needed.
- **New repeatable-row editor** (like Keywords/Targeting/Custom Variable options):
  follow the "parallel POST arrays + delete-and-reinsert on save" pattern already used
  in three places (`CustomVariable::saveOptions()`, `CustomVariableValue::saveForEntity()`,
  `CampaignKeyword`/`CampaignTargeting::saveForCampaign()`).

## 12. Roadmap (explicitly deferred, not built)

**GTM / GA4 API integration** — Snippet Templates and Custom Variables already model an
arbitrary dataLayer shape token-by-token, which is what a future integration would read
from (e.g. pushing a Snippet Template as a GTM variable/tag definition via the Tag
Manager API, or pulling GA4's configured event names to seed Events automatically). Not
built yet — today the app only generates the JS snippets for a human to paste into GTM
by hand.

---

## 13. Repository layout

```
app/
  Core/            Router, Database, Auth, Request, View, Csrf, Config, Str, Url,
                   TenantContext, Flash, XlsxWriter, Autoload, helpers.php
  Models/          BaseModel + one class per entity (see §7)
  Controllers/     BaseController + one class per module (see §4)
  Views/           Plain PHP templates, one folder per module
  routes.php       Auth + dashboard routes
  routes/
    master_data.php   The repetitive 9-module CRUD route loop
    modules.php       Everything else (Landing Pages, Tracking Configs, Campaigns,
                       Snippet Templates, Users, Tenant Settings, Super Admin)
public/
  index.php        Single front controller
  assets/          css/, js/, images — no build step
config/
  config.sample.php   Committed template
  config.php          Real credentials, git-ignored
database/
  schema.sql          Full schema + demo tenant seed data
  migrations/         Numbered post-launch schema changes (see §7)
dev-router.php      Local-dev-only router mimicking the production .htaccess rewrite
.htaccess           mod_rewrite rules for clean URLs on real Apache/cPanel hosting
.cpanel.yml          cPanel Git Version Control deploy task definitions
README.md           Day-to-day setup/deploy guide
CLAUDE.md           Condensed AI-session context (architecture, gotchas, migration list)
```

---

## 14. Quick facts

- **Branch**: `claude/multi-tenant-app-design-t755ck`
- **Demo login**: `demo@solidpro-es.com` / `Passw0rd!` (tenant "Solidpro (Demo)", id 1)
- **Target domain**: `utm.easi7.in`
- **Zero Composer packages**, zero JS dependencies at runtime
- **9** original taxonomy modules + **7** newer modules/features layered on additively
- **7** database migrations beyond the initial schema, as of this writing
