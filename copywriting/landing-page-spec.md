---
title: Landing Page Spec
parent: Copywriting
nav_order: 3
---

# Landing Page Specification — Privacy-First iOS Fence

Last updated: 2026-02-13  
Document type: Implementation blueprint (not code)  
Build target: 2–4 hours, single developer, static site

---

## 1) Overview

### What this page is
A single-purpose pre-launch landing page for a privacy-first iOS Fence built for Indian iPhone users.

### Primary goal
Collect early-access email signups.

### Non-goals
- Not an explainer microsite
- Not a feature-complete marketing site
- No blog, no pricing, no onboarding flow
- No app demo video required for v1

### Target audience
- Indian iPhone users (22–35)
- Urban professionals, UPI-heavy spenders
- Privacy-conscious but mainstream
- Design-sensitive (Apple-native expectations)

### Core positioning to communicate
1. No data leaves the device
2. “Safe to Spend” is the key metric (not raw balance)
3. Privacy-first can still be premium and beautiful

### Success metric (single KPI)
- Email conversion rate from unique visitors

### Inspiration references (visual + messaging behavior)
- apple.com/iphone — large type, confident hierarchy, disciplined whitespace
- linear.app — dark UI polish, premium contrast, restrained glass effects
- arc.net — playful but sharp copy tone
- notion.so — clean sectioning and breathing room
- basecamp.com — opinionated anti-corporate narrative tone

---

## 2) Page Map (copy-locked + layout behavior)

> **Copy lock rule:** Use the exact copy below from [`copy-bank.md`](copy-bank.md) Section 2. Do not rewrite or “improve” phrasing.

### 2.1 Global page shell
- Structure: single-page scroll
- Max content width: `1120px`
- Horizontal padding:
  - Mobile: `20px`
  - Tablet: `32px`
  - Desktop: `40px`
- Vertical rhythm between major sections:
  - Mobile: `88px`
  - Tablet: `104px`
  - Desktop: `120px`

---

### 2.2 Section 01 — Nav

#### Copy
- Left: `Fenced` (text logo placeholder)
- Right CTA button: `Get Early Access`

#### Layout
- Position: sticky top nav
- Height: `64px` mobile, `72px` desktop
- Background: near-opaque black overlay with subtle blur
- Left aligned brand text, right aligned CTA button
- CTA scrolls to Hero email form anchor (`#early-access`)

#### Behavior
- On scroll > 24px: add thin bottom border and stronger backdrop blur
- Keep nav minimal; no additional links in v1

---

### 2.3 Section 02 — Hero (full viewport)

#### Exact copy
**Headline:**
Your spending tells your whole story.
It should stay on your phone.

**Subhead:**
An Fence that keeps everything on your device. No servers. No sign-ups. No one watching. Just you and your money.

**CTA Button:** Get Early Access
**CTA Subtext:** Be first when we launch. No spam — we don't even have your email yet.

#### Layout
- Height: `min-height: 100svh`
- Vertical alignment: centered
- Headline max width: `12ch` to force intentional 2-line hero on desktop
- Subhead max width: `640px`
- Email form row:
  - Mobile: stacked input + button
  - Tablet/Desktop: inline input (flex 1) + button
- Optional visual: subtle indigo gradient glow behind headline area (no heavy mockup required for v1)

#### Behavior
- Primary submit action in Hero is the main conversion path
- CTA subtext appears directly below form controls

---

### 2.4 Section 03 — Problem

#### Exact copy
**Section Headline:** Other apps want your whole financial life.

Every Fence asks for the same thing: your emails, your SMS, your bank login. They scrape thousands of messages to find your transactions. They upload your spending to their servers. They build a profile of your life — what you eat, where you go, what you buy at 2 AM.

And they still miss half your UPI transactions.

We thought there had to be a better way. There is.

#### Layout
- Single-column text block for maximum rhetorical force
- Headline max width: `18ch`
- Body max width: `760px`
- Optional left accent rule (1px, accent tint) on tablet/desktop only

#### Behavior
- Fade-in on scroll
- Keep typography large and clean; no noisy infographic needed for v1

---

### 2.5 Section 04 — Solution (3 pillars)

#### Exact copy
**Pillar 1**
**Headline:** No data leaves your device. Ever.
**Body:** There's no server to hack. No database to leak. No "anonymous analytics" that aren't anonymous. Your spending data lives on your iPhone and nowhere else. Not because we promise — because we literally can't see it.

**Pillar 2**
**Headline:** One number that actually matters.
**Body:** Forget your bank balance — it lies. Your rent is due, your EMI is coming, your Hotstar subscription renews Thursday. "Safe to Spend" shows you what's actually left. The number you check before ordering on Swiggy, not after.

**Pillar 3**
**Headline:** Beautiful enough to actually use.
**Body:** Privacy-first doesn't mean design-last. Deep blacks on OLED. Smooth animations. Haptic feedback that makes logging an expense feel satisfying. Built for the screen you stare at most.

#### Layout
- Mobile: 1-column stacked cards
- Tablet: 2-column grid (1st row 2 cards, 2nd row 1 card full width)
- Desktop: 3-column grid
- Card style: dark glassmorphism (subtle, not neon)

#### Behavior
- Cards stagger-fade on reveal (80ms delay between cards)
- Hover (desktop): slight lift + border brighten + accent shadow bloom

---

### 2.6 Section 05 — How it works (trust)

#### Exact copy
**Section Headline:** How it works without a server

Everything runs on your iPhone. Your data is stored locally — same place your photos and messages live. No account needed. No internet required. The app works perfectly on airplane mode because there's nothing to connect to.

Want automation? Apple Shortcuts handles that. Your phone processes your transactions. No email scraping. No SMS reading. No middleman.

Think of it this way: your iPhone is already the most powerful computer you own. Why would you send your most personal data to someone else's?

#### Layout
- Two-column on desktop:
  - Left: copy
  - Right: simple line illustration placeholder (`phone + lock`, no cloud arrows)
- Mobile: single column; illustration below copy

#### Behavior
- Illustration can have subtle float/parallax (very low amplitude)

---

### 2.7 Section 06 — Credibility

#### Exact copy
**Section Headline:** Built by someone who cared enough to try

Made by an indie developer in India who got tired of handing financial data to apps that sell it. No VC funding. No growth targets. No reason to ever monetize your data.

One developer. One mission. Your money stays yours.

#### Layout
- Compact centered block
- Optional small “Made in India 🇮🇳” micro-label above headline (if desired)

#### Behavior
- Simple fade-in; no additional interaction

---

### 2.8 Section 07 — Final CTA

#### Exact copy
**Headline:** Your money is already private. Your Fence should be too.

**Subhead:** We're launching soon. Drop your email to get early access — and yes, the irony of asking for your email on a privacy app isn't lost on us. It's the only thing we'll ever ask for.

**CTA Button:** Notify Me
**Fine print:** No spam. Unsubscribe anytime. We literally don't have anything else on you.

#### Layout
- High-contrast conversion block
- Repeated email form (separate visible form, same submission endpoint)
- Center aligned, max width `760px`

#### Behavior
- Final high-intent capture point before footer

---

### 2.9 Section 08 — Footer

#### Copy
- Left: `© 2026 Fenced`
- Right links:
  - `Privacy Policy (Coming Soon)`
  - `Twitter/X: @[handle]`

#### Layout
- Minimal single row on desktop, stacked on mobile
- Very low visual weight

#### Behavior
- No newsletter duplication in footer
- No tracking scripts, no cookie banner (none needed)

---

## 3) Design Tokens

### 3.1 Color tokens
- `--bg-primary: #000000`
- `--bg-elevated: #08080A`
- `--bg-glass: rgba(255,255,255,0.04)`
- `--bg-glass-strong: rgba(255,255,255,0.06)`
- `--text-primary: #FFFFFF`
- `--text-secondary: #A1A1AA`
- `--text-tertiary: #71717A`
- `--accent: #6366F1`
- `--accent-hover: #7C7FF8`
- `--accent-soft: rgba(99,102,241,0.22)`
- `--border-subtle: rgba(255,255,255,0.12)`
- `--border-strong: rgba(255,255,255,0.20)`
- `--success: #22C55E`
- `--error: #F43F5E`

### 3.2 Typography tokens
Use system stack only (no external font request):
- `font-family: "SF Pro Display", "SF Pro Text", "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`

Type scale:
- Hero H1: `clamp(48px, 8vw, 64px)`, weight `700`, line-height `1.05`, letter-spacing `-0.02em`
- Section H2: `clamp(32px, 5vw, 40px)`, weight `650`, line-height `1.12`, letter-spacing `-0.015em`
- Card H3: `24px` desktop / `22px` mobile, weight `600`, line-height `1.2`
- Body Large: `18px`, line-height `1.65`
- Body Base: `16px`, line-height `1.65`
- Fine print: `14px`, line-height `1.5`
- Button label: `16px`, weight `600`

### 3.3 Spacing tokens
- `--space-1: 4px`
- `--space-2: 8px`
- `--space-3: 12px`
- `--space-4: 16px`
- `--space-5: 20px`
- `--space-6: 24px`
- `--space-8: 32px`
- `--space-10: 40px`
- `--space-12: 48px`
- `--space-16: 64px`
- `--space-20: 80px`
- `--space-24: 96px`
- `--space-30: 120px`

### 3.4 Radius + effects
- `--radius-sm: 10px`
- `--radius-md: 14px`
- `--radius-lg: 18px`
- `--radius-xl: 24px`
- `--shadow-soft: 0 6px 24px rgba(0,0,0,0.32)`
- `--shadow-accent: 0 10px 40px rgba(99,102,241,0.22)`
- Glass card border: `1px solid var(--border-subtle)`
- Backdrop blur for cards/nav: `12px` (max `16px`)

---

## 4) Component Specs

### 4.1 Nav
- Height: `64px` mobile / `72px` desktop
- Padding X: container padding
- Brand text size: `18px`, weight `600`
- CTA button size: medium (`height 42px`, horizontal padding `18px`)
- Sticky behavior: always visible

### 4.2 CTA button (primary)
- Background: `var(--accent)`
- Text: `#FFFFFF`
- Height: `52px` (hero/final form), `42px` (nav)
- Border radius: `14px`
- Padding X: `22px`
- Hover: lighten to `--accent-hover`, add `--shadow-accent`
- Active: scale `0.98`
- Focus-visible: `2px` outline in `rgba(124,127,248,0.9)` with `2px` offset
- Disabled: opacity `0.5`, cursor not-allowed

### 4.3 Email input
- Height: `52px`
- Background: `rgba(255,255,255,0.03)`
- Border: `1px solid var(--border-subtle)`
- Radius: `14px`
- Text size: `16px`
- Placeholder color: `#71717A`
- Horizontal padding: `16px`
- Focus: border `var(--accent)`, subtle glow `0 0 0 3px rgba(99,102,241,0.18)`
- Error: border `var(--error)`, helper text `14px`

Validation rules:
- Required field
- Email regex minimal HTML5 validation acceptable
- Show inline error: `Please enter a valid email address.`

### 4.4 Glass cards (solution pillars)
- Background: `var(--bg-glass)`
- Border: `1px solid var(--border-subtle)`
- Radius: `18px`
- Padding: `24px` mobile / `28px` desktop
- Min height: `260px` desktop, auto mobile
- H3 margin-bottom: `12px`
- Body color: `var(--text-secondary)`

### 4.5 Section container
- Max width: `1120px`
- Section top margin: tokenized (`88/104/120px` by breakpoint)
- First section (hero) no top margin

### 4.6 Footer
- Vertical padding: `32px`
- Border-top: `1px solid rgba(255,255,255,0.08)`
- Text size: `14px`
- Link color: `var(--text-secondary)`
- Link hover: `var(--text-primary)`

---

## 5) Responsive Breakpoints

### Mobile (default, `<768px`)
- Single-column layout everywhere
- Hero form stacked (input full width, button full width)
- Section spacing: `88px`
- Hero top offset accounts for sticky nav

### Tablet (`>=768px`)
- Wider body copy line lengths
- Hero form inline
- Solution grid becomes 2 columns
- Section spacing: `104px`

### Desktop (`>=1024px`)
- Max container `1120px`
- Solution grid 3 columns
- “How it works” two-column split (copy + visual)
- Section spacing: `120px`

---

## 6) Motion Spec

### Principle
Subtle, premium, low-distraction motion only.

### Global settings
- Timing function: `cubic-bezier(0.22, 1, 0.36, 1)`
- Standard duration: `560ms`
- Quick duration: `320ms`
- Fade distance: `translateY(20px)`

### Scroll reveal
- Implement with `IntersectionObserver`
- Trigger threshold: `0.18`
- Root margin: `0px 0px -10% 0px`
- Initial state: `opacity: 0; transform: translateY(20px)`
- Final state: `opacity: 1; transform: translateY(0)`

### Stagger behavior
- Solution cards: stagger delay `80ms` each

### Hero parallax (very subtle)
- Only decorative gradient/shape layer
- Translate based on scroll at ~`0.08x` rate
- Cap max movement at `24px`

### Accessibility
- Respect `prefers-reduced-motion: reduce`
  - Disable parallax
  - Replace animated reveals with instant visibility

---

## 7) Form Integration (no backend)

### Recommended service
**Formspree** (quickest static integration, robust spam protection, no backend required).

### Implementation behavior
- Use same Formspree endpoint for Hero form and Final CTA form
- Method: POST
- Field names:
  - `email` (required)
  - hidden `source` (values: `hero` or `final-cta`)
- Redirect strategy:
  - Option A: in-page success state (preferred)
  - Option B: redirect to lightweight thank-you page

### Success state (in-page)
- Replace form with message:
  - Title: `You're on the list.`
  - Body: `We’ll email you when early access opens.`
- Add secondary link/button: `Back to top`

### Error state
- Inline under field for validation errors
- Generic submission error copy:
  - `Something went wrong. Please try again in a few seconds.`

### Anti-spam
- Enable Formspree built-in honeypot/reCAPTCHA-free filtering where available
- Do not add third-party trackers

### Data minimization policy on page
- Add short disclosure near forms:
  - `We only collect your email for launch updates.`

---

## 8) Performance Budget

### Hard target
- **Total transfer size under 100KB (gzipped target).**

### File budget
- HTML: `<= 20KB`
- CSS: `<= 24KB`
- JS: `<= 10KB`
- SVG/illustration assets combined: `<= 30KB`
- Misc/meta (icons/manifest): `<= 16KB`

### Rules
- No frameworks, no bundler, no external JS libraries
- No webfont downloads (system fonts only)
- No autoplay video, no Lottie, no large PNGs
- If mock image used, use AVIF/WebP under `25KB`
- Minify CSS/JS manually or via lightweight script before deploy
- Preconnect only if absolutely needed (form provider)

### Runtime constraints
- Time to interactive: near-instant (static)
- First paint should be immediate on 4G with warm CDN edge

---

## 9) Deployment

### Recommended hosting options
1. GitHub Pages (zero-cost, static-native)
2. Netlify (simple drag/drop, form-friendly)
3. Vercel (static deploy, edge CDN)

### Deployment checklist
- Custom domain connected (prefer `.in` if available for local trust)
- HTTPS enforced
- Compression enabled (Brotli/Gzip)
- Cache headers:
  - HTML: short cache (`max-age=300`)
  - Static assets: long cache (`max-age=31536000, immutable`) with versioned filenames
- Add `robots.txt` and minimal `sitemap.xml`

### Privacy compliance posture
- No cookies, no trackers by default
- If analytics is ever added: only privacy-respecting, cookieless (Plausible), and optional

---

## 10) Content Placeholders to Fill Before Launch

1. `Fenced` (nav, footer, metadata)
2. Founder name (if added in credibility/footer/legal)
3. Twitter/X handle placeholder (`@[handle]`)
4. Privacy policy URL (currently “Coming Soon”)
5. Final form endpoint URL (Formspree project)
6. Optional icon/logo asset (text-only is acceptable for v1)
7. Optional simple phone-lock illustration (SVG)
8. Year token for footer

---

## Implementation Notes (practical guardrails)
- Keep section count fixed to this spec (no additions in v1)
- Preserve exact copy from Section 2 above
- Prioritize readable typography over decorative visuals
- If choosing between complexity and speed, choose speed
- This should ship in one sitting
