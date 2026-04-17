#### 3 Successful 7-Figure Micro-SaaS Products — Full Reverse Engineering

---

**TEARDOWN 1: Carrd.co**

- **Revenue:** $2M ARR (2024), built by 1 person (AJ), zero ad spend, ~4 total team
- **Offer:** One-page website builder. Ultra-simple, no bloat. Free plan + 3 paid tiers: Pro Lite $9/yr, Pro Standard $19/yr, Pro Plus $49/yr. Annual-only billing.
- **Funnel:** No marketing funnel at all. Every free site shows a "Made with Carrd" footer link — visitors click, try the builder in under 30 seconds without signing up, convert passively. Product IS the funnel.
- **Stack:** Plain JavaScript, jQuery. No React. No build pipeline. Lightweight on purpose.
- **Acquisition channel:** Pure viral product loop. Zero paid. Zero email campaigns. The tool builds its own distribution.
- **What Dan could out-build in 30 days:** A vertical-specific version of Carrd targeting a single niche — e.g., "LandingMD" for medical practices, or "LaunchPage" for service businesses with a built-in lead capture form that pushes to a CRM/email on every submission. Carrd has no native lead capture with CRM routing. Dan can build that gap in a Next.js app with Supabase in 3-4 weeks and charge $29/mo (vs. Carrd's $19/yr). The "Made with [Brand]" footer goes on every site — instant distribution replication.

---

**TEARDOWN 2: Instantly.ai**

- **Revenue:** $5M ARR in 12 months (0 to $5M), now estimated $15-20M ARR range
- **Offer:** Cold email outreach platform. Unlimited email accounts (agencies love this), email warmup, 450M+ lead database, AI reply handling, built-in CRM.
- **Pricing:** Growth $47/mo (1,000 contacts, 5,000 emails/mo), Hypergrowth $97/mo (25,000 contacts, 100k emails/mo), Light Speed $358/mo (dedicated IPs, SISR). Lead database add-on separate.
- **Funnel:** Heavy content on cold email tactics (blog, YouTube), Twitter/X founder-led audience building. Product-led trials with usage limits. Affiliate program paying recurring commissions to agency owners who recommend it.
- **Stack:** Standard SaaS infra, heavy emphasis on email deliverability infrastructure (dedicated IP pools, SISR domains).
- **Acquisition channel:** Affiliate + influencer. Agency owners recommended it to their entire client base. The tool serves agencies who then become the distribution arm. Every agency owner who uses it tells 10 clients.
- **What Dan could out-build in 30 days:** Not the full email engine — but a "Quick Prospector" tool: a micro-SaaS that scrapes local business leads (Google Maps API + web scraping) and formats them with verified email + phone for outbound by local service businesses. Target the EXACT ICP Instantly ignores (local biz, not B2B SaaS). Price at $39/mo. Build in Python + Supabase. Dan's web agency client base becomes the seed distribution.

---

**TEARDOWN 3: Snov.io**

- **Revenue:** $7.3M ARR (2024), 150K customers, 52 employees, raised $2.1M
- **Offer:** Email finder, email verifier, outreach sequencer, LinkedIn prospecting, CRM. All-in-one outbound stack for SMBs.
- **Pricing:** Starter $30/mo (1,000 credits), Pro $75/mo (5,000 credits), Business custom. Credits consumed per email find/verify.
- **Funnel:** Freemium (50 free credits/mo), content SEO heavily invested ("email finder" type keywords), G2/Capterra reviews, LTD deals on AppSumo drove early user base.
- **Stack:** Standard — React frontend, Node/Python backend, email infrastructure.
- **Acquisition channel:** AppSumo lifetime deal to seed user base, then G2 reviews as social proof engine, then SEO content for long-tail prospecting keywords. They also run a partner/affiliate program.
- **What Dan could out-build in 30 days:** A vertical-specific email finder for LOCAL business owners (restaurant owners, dental offices, home services) — not corporate. Current tools index corporate emails, not the personal emails of local owners. Build a scraper that finds owner emails from BBB listings, Google Business, and Yelp, verified against Hunter's free API. Charge $49/mo. Zero competition at this price point for local-first prospecting.

---

**Sources:**
- [How Carrd hit $1.5M revenue with a 1 person team in 2024 - GetLatka](https://getlatka.com/companies/carrd.co)
- [Instantly AI Marketing Playbook: Hit $5M ARR in 12 Months - StartupSpells](https://startupspells.com/p/instantly-ai-cold-email-saas-growth-playbook)
- [How Snov.io hit $7.3M revenue in 2024 - GetLatka](https://getlatka.com/companies/snovio)
- [How Lemlist hit $40M revenue and 10K customers in 2025 - GetLatka](https://getlatka.com/companies/lemlist)
- [How Hunter hit $8M revenue in 2024 - GetLatka](https://getlatka.com/companies/hunter)
