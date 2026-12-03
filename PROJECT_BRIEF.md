# PROJECT_BRIEF.md — Shagun Aapka

> **Status:** Draft v1 — prepared by Claude (as technical co-founder) on behalf of the founder, 2026-12-03. Pending founder review.
>
> **Tagline:** "A little shagun. A lifetime of dreams."

---

## 1. Executive summary

Shagun Aapka is a premium digital wedding gifting platform for Indian weddings.

Couples create a beautiful, personal wedding page in minutes — their story, their photos, and their dreams for the future (a honeymoon, a home, a new beginning). Wedding guests open the page from a simple link (usually shared on WhatsApp), contribute money as a digital **shagun**, and leave a personal blessing.

India is the primary market. The architecture should support international expansion later, but every MVP decision optimizes for India first: UPI, WhatsApp sharing, mobile-first design, and Indian payment methods.

## 2. The problem

- **Cash in envelopes is awkward.** Guests standing in queues, couples managing envelopes, no record of who gave what.
- **Distance kills participation.** NRI relatives and out-of-town friends want to bless the couple but have no elegant way to do it.
- **Unwanted physical gifts.** Couples end up with duplicates they must store, return, or regift.
- **Existing options feel generic.** Current registries and money-pooling apps look transactional and cheap — nothing feels worthy of an Indian wedding.

## 3. Target users

| Persona | Who they are | What they need |
|---|---|---|
| **The Couple** | 23–35, metro & tier-2 India, planning 3–12 months ahead | An elegant page they're proud to share; a simple dashboard showing contributions and blessings |
| **The Guest** | Family, friends, colleagues, NRI relatives; all ages | Contribute in under 2 minutes via UPI/card, **no app, no account** required; leave a blessing |
| **The Admin** | The founder and team (initially one person) | See platform activity, moderate pages, suspend abuse |

## 4. Value proposition

**For couples:** A wedding page that looks like a wedding invitation — premium, warm, personal. Built in minutes, shared as one link.

**For guests:** Gift in 2 minutes. UPI, cards, netbanking. A blessing that lasts forever on the couple's page.

**For the founder:** A lean, low-cost platform on free tiers until it proves itself.

## 5. Core features

### 5.1 Couple side (MVP)

1. **Sign up** with email + password (verified email). No social login in MVP.
2. **Create a wedding page** — a short guided wizard:
   - Both partners' names, wedding date, city
   - A short "our story" text
   - Cover photo upload
   - Automatic page link: `shagun-aapka.in/c/their-name`
3. **Add dreams/goals** — title (e.g., "Honeymoon in Kashmir"), description, target amount, optional photo.
4. **Publish** the page (draft → published).
5. **Dashboard:**
   - Total shagun collected, per-goal progress
   - Guest list: names, amounts, blessings
   - Edit page, add/remove goals
6. **Share** — one-tap WhatsApp share button + copy link.

### 5.2 Guest side (MVP)

1. Open the couple's page from a shared link — **no login required**.
2. Read the story, browse dreams, see live progress.
3. Tap **"Send Shagun"** → choose a dream (or general blessing) → enter amount.
4. Add their name + an optional blessing message (public or private toggle).
5. Pay via **UPI / cards / netbanking** through the payment gateway.
6. See a warm confirmation screen ("Your shagun and blessing have reached Aarav & Meera").

### 5.3 Admin side (MVP)

1. Admin login (role-based).
2. List of all weddings and their status (draft / published / suspended).
3. Contribution totals across the platform.
4. Suspend a page (e.g., fraud, offensive content).

### 5.4 Explicitly NOT in MVP

- Physical gift registries, e-gift cards, group gifting splits
- Custom domains, premium themes, video messages
- Multi-language UI (English first; Hindi later)
- International currency payments (architecture prepared, not built)
- Automatic payouts to couples' bank accounts (see §8)
- Mobile apps

## 6. Business model

**Decision required from founder — options with trade-offs:**

| Option | How it works | Pros | Cons |
|---|---|---|---|
| **A. Free at launch** (recommended for MVP) | No fees; validate demand first | Zero friction, fastest adoption | No revenue until later |
| **B. Platform fee on contributions** | e.g., 2–3% deducted at settlement | Scales with usage, aligned incentives | Founder holds funds before payout; requires clean books |
| **C. Paid premium page** | e.g., ₹999 one-time for premium themes/custom domain | Simple, no money-handling | Slows adoption; couples pay before guests do |

**Recommended path:** Launch with Option A. Add Option B or C once real transactions flow. This is a founder decision — do not implement monetization without approval.

**Fixed costs regardless:** Payment gateway commission (Razorpay: ~2% + GST per transaction) and the domain.

## 7. Design direction

Premium, elegant, warm, trustworthy. Feels like a luxury wedding invitation, not a fintech app.

- **Colors:** Ivory & cream backgrounds; deep maroon accents; muted gold details.
- **Typography:** Elegant serif for headings; clean sans-serif for body.
- **Imagery:** Beautiful, tasteful Indian wedding photography.
- **Layout:** Generous whitespace, mobile-first, subtle animations only.
- **Avoid:** Generic templates, excessive gradients, clutter, cheap effects.

## 8. Money flow & payouts (important)

All real payments are **disabled until** the payment gateway is approved, KYC is complete, and compliance checks pass. Development uses the gateway's **sandbox/test mode** only.

**MVP flow (recommended, needs founder approval):** Guest payments land in the platform's payment gateway account. The platform settles to each couple's bank account manually (e.g., weekly, net of gateway fees and any platform fee). Simple to run for one founder; no extra gateway setup.

**Growth path:** Razorpay Route / linked accounts for automatic splitting so funds never touch the platform account. Build this when volume justifies it.

## 9. Constraints

- **Budget:** Near-zero monthly burn to start (free tiers for hosting, database, auth). Domain ≈ ₹800–1,200/year.
- **Founder is a beginner** — stack must be simple, well-documented, and low-maintenance.
- **Compliance:** India's DPDP Act 2023 (personal data), RBI/payment-gateway KYC, standard privacy policy & terms.
- **One admin** initially; role system designed for more later.

## 10. Assumptions made (correct me if any are wrong)

1. English-only UI for launch.
2. Couples self-register; admin does light moderation after publishing.
3. Blessings are moderated by the couple's ability to hide any of them (report/abuse handling kept minimal in MVP).
4. Currency is INR only in MVP.
5. Domain `shagun-aapka.in` (or similar) — final domain is a founder decision.
6. Contributions have a sensible minimum (₹1 gateway minimum; UI suggests ₹100+).

## 11. Success metrics (first 90 days)

- 25+ wedding pages created; 10+ published and shared
- 100+ contributions completed
- Guest contribution conversion: ≥ 40% of page visitors who tap "Send Shagun"
- Average contribution ₹1,000+
- Couples share their page (track WhatsApp share taps)

## 12. First development milestone

A working MVP where: a couple can sign up, build a page, publish it; a guest can open the link and send a shagun in **sandbox mode**; the couple sees the contribution and blessing on the dashboard. Deployed to a live URL for real-device testing.
