# PRODUCT_BLUEPRINT.md — Shagun Aapka

> **Status:** Draft v1 — prepared 2026-12-03 by Claude (technical co-founder role), based on PROJECT_BRIEF.md.
> **Awaiting founder review and approval. No code will be written until this document is approved.**
>
> **Tagline:** "A little shagun. A lifetime of dreams."

---

## 0. Decisions needed from the founder

You don't need to answer these now — read the blueprint first. But these are the only points where I need your explicit approval before or during implementation:

| # | Decision | My recommendation |
|---|---|---|
| 1 | Approve this blueprint overall | Approve with any edits you want |
| 2 | Domain name (assumed `shagun-aapka.in`) | Confirm or give an alternative |
| 3 | Business model at launch | **Option A — free at launch** (see §1.5) |
| 4 | Payment gateway | **Razorpay** (see §3.2) |
| 5 | Money flow: manual weekly settlement to couples | Approve as MVP approach (see §4.4) |

---

## 1. Product Requirements Document (PRD)

### 1.1 Product summary

Shagun Aapka is a web platform where wedding couples create a personal, premium wedding page — their story, photos, and dreams for the future. Guests open the page from a WhatsApp link, contribute money as a digital *shagun* towards a dream, and leave a blessing. No guest accounts. No app. Works beautifully on a phone.

### 1.2 Goals for the MVP

1. A couple can sign up, build, and publish a wedding page in **under 15 minutes**.
2. A guest can send a shagun in **under 2 minutes** (in sandbox mode for now).
3. The couple sees every contribution and blessing on a private dashboard.
4. The site feels premium — worthy of an Indian wedding — on a ₹8,000 phone.
5. Monthly running cost stays near zero until the platform grows.

### 1.3 Non-goals for the MVP

Physical gift registries, group gifting, custom domains, themes, video messages, Hindi UI, international currencies, mobile apps, automatic payouts. (Full list in the brief §5.4. The architecture will not block adding these later, but we will not build them now.)

### 1.4 Feature requirements (MVP)

**F1. Authentication (couple + admin)**
- Email + password sign-up, email verification required.
- Password reset by email.
- Admin is a normal account with an `admin` role flag, granted manually in the database.
- *Acceptance:* unverified users cannot create pages; only `admin` role can reach `/admin`.

**F2. Wedding page builder (wizard)**
- Step 1: partner names, wedding date, city.
- Step 2: "Our story" text (limited length), cover photo upload.
- Step 3: add 1–5 dreams (title, description, target amount ₹, optional photo).
- Step 4: preview, then Publish. Status: `draft` → `published` (admin can set `suspended`).
- Page gets an auto slug: `/c/aarav-and-meera` (uniqueness enforced; editable).
- *Acceptance:* a couple cannot publish with empty names or zero dreams; slug collisions are rejected with a friendly error.

**F3. Public wedding page**
- Shows names, date, city, story, cover photo, dream cards with progress bars, and public blessings.
- Buttons: **Send Shagun**, **Share on WhatsApp**, **Copy link**.
- If status is `suspended` or unpublished, the page is not visible (guests see a gentle "page not available" screen).
- *Acceptance:* loads fast on mobile data; no login required.

**F4. Guest contribution flow**
- Tap "Send Shagun" → pick a dream (or "General blessings") → enter amount (₹1 minimum, quick amounts ₹500/₹1,100/₹2,100/₹5,100) → enter name + optional blessing → choose Public or Private → pay (UPI / card / netbanking via gateway).
- On success: warm confirmation screen. The blessing appears on the page (if public) once payment is confirmed.
- *Acceptance:* no payment → no contribution recorded as paid; failed/cancelled payments are marked `failed` and never shown.

**F5. Couple dashboard**
- Summary: total collected, number of guests, per-dream progress.
- Guest list: name, amount, blessing, date; couple can hide any public blessing.
- Edit page details and dreams (edit only before first contribution to a dream's target? — No: editable anytime; changes to targets are allowed but we log nothing in MVP, documented as a known limitation).
- Share section with WhatsApp button and copyable link.
- *Acceptance:* dashboard shows only the couple's own wedding; blessing hide/show works instantly.

**F6. Admin panel**
- List all weddings with status and totals; view contributions across platform.
- Suspend / restore a wedding.
- *Acceptance:* admin sees everything; a normal couple account cannot.

**F7. Transactional emails**
- Verify email, reset password (Supabase built-in). A "thank you" email to guests is **out of scope** for MVP (gateway already notifies them).

### 1.5 Business model (founder decision #3)

Launch **free** — no platform fee. Payment gateway commission (~2% + GST) is paid by the platform or passed to guests later; decide when real money flows. This maximizes trust and adoption while we validate demand. Recommended add-on later: 2–3% platform fee or a one-time premium page fee.

### 1.6 Success metrics (first 90 days)

From the brief §11: 25+ pages created, 10+ published, 100+ contributions, ≥40% tap-to-pay conversion, ₹1,000+ average contribution, track WhatsApp share taps. *(MVP instrumentation: simple counters + a `share_clicks` event log — no heavy analytics tooling yet.)*

---

## 2. User journeys

### 2.1 Couple journey — "Aarav & Meera"

1. Meera hears about Shagun Aapka from a friend, opens the site on her phone.
2. Homepage explains the idea in 3 screens → **"Create your page"**.
3. Signs up with email → clicks verification link → sets profile name.
4. Guided wizard (4 short steps): details → story + photo → dreams → preview.
5. Publishes. Gets a link: `shagun-aapka.in/c/aarav-and-meera`.
6. Taps **Share on WhatsApp** → sends to family groups.
7. Over the week, opens the dashboard: ₹62,000 collected, 23 guests, blessings rolling in.
8. After the wedding, exports/reads the blessings as keepsakes (MVP: read on screen; export is a future feature).

### 2.2 Guest journey — "Priya (the cousin in Canada)"

1. Opens the WhatsApp link at midnight her time. Page loads instantly — photos, story, dreams.
2. Reads their story. Smiles. Taps **Send Shagun** on "Honeymoon in Kashmir".
3. Enters ₹10,000. Types a blessing: *"So happy for you both — blessings always!"* Marks it Public.
4. Pays by card (international cards supported by the gateway). Done in 90 seconds.
5. Sees the confirmation: *"Your shagun and blessing have reached Aarav & Meera."* Her name appears on their page.

### 2.3 Admin journey — "the founder"

1. Logs in, opens `/admin`.
2. Sees: 12 weddings, 8 published, ₹4.1L raised across platform.
3. Notices one page with suspicious content → clicks **Suspend** → page goes dark for guests, couple notified (email in future phase).
4. Reviews totals before the weekly manual settlement to couples.

### 2.4 Edge cases handled in MVP

- Guest closes payment midway → order marked `failed`; blessing never shown.
- Guest page opened after wedding date → page still visible (keepsake); a "Just married" state is future work.
- Couple forgets password → standard email reset.
- Someone tries to open `/c/unknown-slug` → friendly 404 with homepage link.

---

## 3. Recommended technology stack

Simple language explanation for each choice:

| Layer | Choice | Why (in plain words) |
|---|---|---|
| Website framework | **Next.js 14+ (App Router) with TypeScript** | One tool for the whole website (pages + behind-the-scenes logic). Industry standard, huge community, free hosting that fits it perfectly. TypeScript catches mistakes before they go live. |
| Styling | **Tailwind CSS** | Write styles directly next to the HTML; makes our exact premium look easy and consistent. |
| UI components | **shadcn/ui-style local components** (copied into our repo, Radix primitives underneath) | Accessible dropdowns/dialogs that already work with keyboards and screen readers — but fully ours to style in the wedding aesthetic. |
| Backend & database | **Supabase** (PostgreSQL) | A free-tier "backend in a box": real database, file storage, and built-in login system, so we don't build/maintain servers. |
| Authentication | **Supabase Auth** | Secure email/password login with verification and reset already built, battle-tested. |
| Payments | **Razorpay** (Test Mode now) | India's most common gateway: UPI, cards, netbanking; sandbox available; simple per-transaction pricing. *(Founder decision #4.)* |
| Image handling | **Supabase Storage** + Next.js Image | Couples upload photos; we serve them resized and fast. |
| Hosting | **Vercel** (free Hobby tier) | Made for Next.js; free SSL, global CDN; deploy by connecting GitHub. |
| Code hosting | **GitHub** (free private repo) | Keeps history, enables Vercel auto-deploy. |
| Emails | **Supabase Auth emails** (built-in) | Zero extra setup for verification/reset in MVP. |

**Cost impact today: ₹0/month.** All services above have genuine free tiers that comfortably cover launch traffic.

*Deliberately not chosen:* separate Node/Express server (Supabase removes the need), WordPress (hard to customize, security burden), React Native apps (mobile web is enough for guests).

---

## 4. Technical architecture

### 4.1 Big picture

```
                    ┌──────────────────────────────┐
                    │        VERCEL (hosting)      │
                    │   Next.js app (UI + server   │
                    │   routes for payment orders) │
                    └───────┬──────────────┬───────┘
                            │              │
              reads/writes  │              │  creates orders /
                            ▼              ▼  verifies webhooks
                    ┌──────────────┐   ┌──────────────┐
                    │   SUPABASE   │   │   RAZORPAY   │
                    │  Postgres DB │   │ (Test Mode)  │
                    │  Auth login  │   │  UPI/card/   │
                    │  Photo store │   │  netbanking  │
                    └──────────────┘   └──────────────┘
                            ▲              ▲
        Couples sign in ────┘              └──── Guests pay
        Guests browse (no login)           Razorpay calls our
                                           webhook when paid
```

### 4.2 How a payment works (the safest standard flow)

1. Guest taps Send Shagun → our **server route** asks Razorpay to create an order for ₹X (amount is set on the server, never trusted from the browser).
2. Razorpay's checkout window opens in the guest's browser (UPI/card/etc.).
3. Guest pays. Razorpay calls our **webhook** (a private URL) with a signed confirmation.
4. Our server **verifies the signature**, marks the contribution `paid`, and the blessing appears.
5. Guest sees the confirmation screen.

Why this way: the amount and the "paid" status are decided only on the server with signature verification — a tampered browser cannot fake a contribution.

### 4.3 Data & privacy boundaries

- Guests never have accounts. Their name/message travel with the contribution row.
- Photos are served from Supabase Storage via public CDN URLs; uploads restricted by type/size (max 5 MB, jpg/png/webp).
- All input validated **on the server** (zod schemas shared with forms).

### 4.4 Money flow & settlement (founder decision #5)

MVP: guest payments land in the **platform's own Razorpay account**. The founder manually settles to each couple's bank account (e.g., weekly, net of gateway fees). We keep a simple settlement note on each contribution row (`settled_at`, `settlement_note`) so books stay clean.

When volume grows: switch to Razorpay Route (automatic splitting; funds never touch us). The contributions table already records what's needed for that switch.

**Real money stays OFF until:** Razorpay KYC approved + founder's written go-ahead. Development and demos run in Test Mode only.

---

## 5. Database schema (PostgreSQL via Supabase)

```sql
-- People who log in (couples + admin). Supabase creates auth.users;
-- this extends it with app data.
profiles
  id            uuid PK  = auth.users.id
  role          text     'couple' | 'admin'        (default 'couple')
  full_name     text
  created_at    timestamptz

weddings
  id            uuid PK
  owner_id      uuid  → profiles.id        (one wedding per owner in MVP)
  slug          text  UNIQUE               e.g. 'aarav-and-meera'
  partner1_name text
  partner2_name text
  wedding_date  date
  city          text
  story         text                              (capped ~1500 chars)
  cover_url     text  (nullable)
  status        text  'draft' | 'published' | 'suspended'
  created_at / updated_at timestamptz

goals                                        (the couple's dreams)
  id            uuid PK
  wedding_id    uuid → weddings.id
  title         text
  description   text  (nullable)
  target_amount integer  INR paise? → store whole rupees as integer
  image_url     text  (nullable)
  sort_order    integer
  created_at    timestamptz

contributions
  id             uuid PK
  wedding_id     uuid → weddings.id
  goal_id        uuid → goals.id  (nullable = general shagun)
  guest_name     text
  guest_email    text  (nullable — for a future thank-you email)
  amount         integer  whole rupees
  currency       text     'INR'
  message        text     (the blessing; nullable)
  is_public      boolean  default true
  is_hidden      boolean  default false  (couple hid it)
  status         text     'created' | 'paid' | 'failed'
  order_id       text     UNIQUE         Razorpay order id
  payment_id     text     (nullable)     Razorpay payment id
  settled_at     timestamptz (nullable)  for manual settlement bookkeeping
  created_at / paid_at timestamptz

share_clicks                                 (simple metric)
  id          uuid PK
  wedding_id  uuid → weddings.id
  channel     text   'whatsapp' | 'copy'
  created_at  timestamptz
```

**Row Level Security (RLS) — the database itself enforces privacy:**

| Who | Can do what |
|---|---|
| Anyone (no login) | Read only `published` weddings + their goals + `paid, not hidden, public` contributions |
| Couple (owner) | Full control (insert/update/delete) of **their own** wedding, goals, and view of all their contributions (including private ones); hide/show blessings |
| Admin | Read everything; set weddings `suspended`/`published` |
| Guests (anonymous) | **Cannot insert contributions directly.** Rows are created only by our server routes (service role) after order creation and webhook verification |

This means even a bug in our website code cannot leak another couple's data — the database refuses.

---

## 6. MVP vs. future features

| Now (MVP) | Next (0–3 months post-launch) | Later (6+ months) |
|---|---|---|
| Email/password auth | Google login | Multi-language (Hindi) |
| Page builder wizard (photos) | Multiple weddings per account | Custom themes |
| 1–5 dreams with progress | Blessing keepsake export (PDF) | Video messages |
| Guest shagun via Razorpay **Test Mode** | Razorpay **Live Mode** + Route auto-splits | International payments (USD etc.) |
| WhatsApp share + copy link | Guest thank-you emails | Physical gift registry |
| Couple dashboard + hide blessing | Basic analytics dashboard | Mobile apps |
| Admin panel (suspend/restore) | Wedding-page moderation queue with flags | Automated KYC'd payouts |
| — | SEO + share previews (og images) | Premium subscriptions |

---

## 7. Security, privacy & payment compliance

**Security**
- Secrets (Supabase keys, Razorpay keys) live only in environment variables on Vercel — never in code, never in Git. A `.env.example` documents names without values.
- Razorpay webhook signature verified on every call; payment status only ever set by the server.
- Server-side validation (zod) on every form and API route; uploads limited to images ≤5 MB; slug/name/story length caps.
- RLS enabled on every table (§5). Default-deny.
- Rate-limit payment order creation (simple per-IP limiter) to deter abuse.
- Supabase Auth password rules + email verification before page creation.

**Privacy (India DPDP Act 2023 — practical MVP steps)**
- Privacy Policy + Terms pages on the site (plain-language drafts to be reviewed with a lawyer before going live with real money).
- Collect the minimum: guest email optional; no guest phone numbers stored.
- Delete-account flow for couples (delete profile → wedding and photos removed).
- Clear notice on the contribution form: what is shown publicly (name, amount, message if Public).

**Payments/compliance**
- **Test Mode only** until Razorpay KYC is approved and the founder approves going live (no exceptions).
- No card data ever touches our servers (Razorpay Checkout is PCI-DSS compliant; we only see tokens/ids).
- Settlement records (`settled_at`) kept for clean books; GST/invoicing handled outside the app for MVP, documented for the future.

**Known MVP limitations (documented, acceptable for launch)**
- No automated backup restore drill — mitigated by Supabase daily backups on free tier + periodic CSV export.
- Blessing moderation is reactive (couple hides; admin suspends) — acceptable at small scale.

---

## 8. Website sitemap

```
/                        Homepage (hero, how it works, sample page, CTA)
/c/create-your-page      CTA → signup
/login                   Couple + admin login
/signup                  Couple sign-up (email verification sent)
/reset-password          Password reset request / confirm

-- Couple (login required) --
/dashboard               Overview: totals, dream progress, recent blessings
/dashboard/edit          Edit wedding details & photos (wizard re-run)
/dashboard/goals         Manage dreams (add/edit/remove, reorder)
/dashboard/guests        Guest list & blessings (hide/show)
/dashboard/share         Link + WhatsApp share + copy
/onboarding              4-step wizard for new accounts (draft)

-- Public wedding page (no login) --
/c/[slug]                The wedding page (draft/suspended → not available)
/c/[slug]/give           Send Shagun flow (choose dream → amount → details → pay)
/give/thank-you          Warm confirmation screen
/give/expired            Cancelled/failed payment screen

-- Admin (role = admin) --
/admin                   All weddings + platform totals
/admin/weddings/[id]     Wedding detail, suspend/restore

-- Site pages --
/about                   Our story
/faq                     Frequently asked questions
/privacy                 Privacy Policy
/terms                   Terms of Use
/contact                 Contact / support (email + form → email)
/404                     Friendly not-found page
```

---

## 9. Initial design system

**Feel:** a luxury wedding invitation that happens to be a website. Calm, warm, spacious.

### 9.1 Color palette (tokens for Tailwind)

| Token | Hex | Use |
|---|---|---|
| `ivory` | `#FDFBF5` | Page background |
| `cream` | `#F7F1E5` | Section backgrounds, cards |
| `maroon` | `#6E1423` | Primary buttons, links, emphasis |
| `maroon-deep` | `#4A0E18` | Button hover, footer |
| `gold` | `#B98A2F` | Fine rules, icons, progress bars, small accents (never body text) |
| `gold-soft` | `#E8D9B8` | Subtle dividers, hovers |
| `ink` | `#2B2118` | Headings & body text |
| `stone` | `#6F6459` | Secondary text, captions |
| `sage` | `#3E5C50` | Success states (payment confirmed) |
| `blush` | `#F3E3DF` | Gentle highlight fills |

### 9.2 Typography

- **Headings:** *Cormorant Garamond* (elegant serif, free via Google Fonts) — weights 500/600.
- **Body/UI:** *Inter* — weights 400/500/600.
- Scale (mobile-first): h1 `2.25rem→3rem`, h2 `1.875rem`, h3 `1.375rem`, body `1rem/1.7`, caption `0.875rem`.

### 9.3 Components (built once, reused everywhere)

Buttons (primary maroon pill, secondary gold-outline, tertiary text), Input/Textarea/Select with floating labels, Progress bar (gold fill on cream track, rounded), Dream card, Blessing card (quote style with small gold ornament), Stepper (wizard steps), Modal/Sheet (Razorpay-style bottom sheet on mobile), Toasts, Avatar/Initials, Ornament divider (small paisley/floral SVG motif — used sparingly).

### 9.4 Motion & imagery

- Subtle only: fade-up on scroll (once), gentle progress-bar fill, soft hover lifts. Nothing bounces.
- Photography: warm, natural-light Indian wedding imagery; couple uploads get a soft vignette frame treatment.
- Whitespace is the luxury: sections breathe (min 96px vertical on desktop, 64px mobile).

### 9.5 Accessibility & mobile

- All interactive elements ≥44px touch targets; focus rings in gold; contrast AA minimum (maroon on ivory passes).
- Every screen designed at 360px width first, then desktop.
- Razorpay checkout handles its own accessibility (trusted, tested).

---

## 10. Development roadmap & estimated costs

### 10.1 Roadmap (suggested pace: ~4–6 weeks part-time)

| Phase | What we build | Output |
|---|---|---|
| **0. Foundation** | Repo + GitHub, Next.js + Tailwind setup, Supabase project, design tokens | Skeleton deployed to Vercel |
| **1. Homepage & static pages** | Homepage, about, FAQ, privacy/terms/contact, design system components | Live marketing site |
| **2. Auth & onboarding** | Sign-up/login/reset, profiles, 4-step wizard, draft pages | Couples can build a page |
| **3. Public page** | `/c/[slug]` page, goals & progress, WhatsApp share | Shareable pages live |
| **4. Payments (sandbox)** | Razorpay Test Mode: order routes, checkout, webhook, contribution records, thank-you screens | End-to-end sandbox giving |
| **5. Dashboards** | Couple dashboard (totals, guests, hide blessing) + Admin panel | Full management UI |
| **6. Testing & polish** | Journey tests, mobile tests, RLS permission tests, fix pass | MVP candidate |
| **7. Launch prep** | Razorpay KYC docs checklist, domain + DNS, production env, backups note | Ready for founder go-live decision |

### 10.2 Estimated costs

| Item | Cost |
|---|---|
| Vercel Hobby hosting | ₹0/month |
| Supabase Free tier (DB + auth + storage) | ₹0/month (upgrades ~$25/mo only if we outgrow it) |
| Razorpay | No setup fee; ~2% + GST per successful transaction (only when live) |
| Domain (`.in`) | ≈ ₹800–1,200 / year |
| Email (Supabase built-in) | ₹0/month |
| **Total fixed until launch** | **≈ ₹1,200/year** |

### 10.3 What I need from you to start building

1. Your approval of this blueprint (any edits welcome).
2. A GitHub account (I'll walk you through it — 5 minutes).
3. Later (Phase 4): a Razorpay account in Test Mode (free signup).
4. Later (Phase 7): the domain purchase decision.

---

*End of blueprint. Awaiting founder review before Stage 2 (UI/UX) or Stage 3 (development) begins.*
