---
title: Onboarding Strategy
parent: Strategy
nav_order: 2
---

# Onboarding Strategy — Fence

> The most important 3 minutes in the app's life.
> Last Updated: 2026-02-15

---

## Philosophy

The onboarding is not a tutorial. It's a first date.

Every other expense tracker onboards by asking for things: your email, your bank login, your SMS access, your trust. We onboard by *giving* things: a beautiful experience and proof that automation works without surveillance.

**Strategic context — the moat:** The moat is **local message parsing**, not manual tracking. Thousands of manual expense apps exist — no differentiation there. Zero iOS apps parse bank SMS locally without server involvement. Local parsing must remain the hero feature. Both Full Automation and Share to Fence use the *same* parsing engine; the difference is how the message gets to Fence.

**The Hierarchy:**

1. **Full Automation:** The gold standard. Expenses appear like magic. This is what we push for.
2. **Share to Fence:** The fallback. If the user rejects automation, we offer this as a low-friction middle ground.
3. **Manual Entry:** The safety net.

**Three rules:**

1. **Value before setup.** The user sees the potential value before we ask them to configure anything.
2. **One path, many exits.** No forks, no choices. One guided path with a quiet "Skip for now" at every step. The user who completes everything and the user who bails at step 2 both end up in the app.
3. **The automation is an upgrade, not a requirement.** The app works without it. The automation makes it magical. Frame it that way.

---

## The Funnel (honest version)

```
Download → Open App → Automation Pitch (Screen 3)
                              │
                    ┌─────────┴─────────┐
                 (Accept)            (Skip)
                    ↓                   ↓
             Shortcut Install     Share to Fence Pitch (Screen 3B)
                    ↓                   │
             Automation Setup      ┌────┴────┐
                    ↓           (Try)      (Skip)
               Verification       ↓          ↓
                    ↓          Demo Flow   App Home (Manual)
                 Success          ↓
                    ↓          App Home
                 App Home

```

---

## Screen-by-Screen Breakdown

### Overview

| # | Screen | Purpose | Can Skip? |
| --- | --- | --- | --- |
| 1 | Welcome | Set tone, build anticipation | No (it's one screen) |
| 2 | The Promise | Privacy commitment in 2 lines | No (swipe to continue) |
| 3 | Automation Pitch | Sell the "Magic" | Yes → Screen 3B |
| 3B | Share to Fence | Fallback for skeptics | Yes → App Home |
| 4 | Shortcut Install | One-tap install | Yes → App Home |
| 5 | Automation Guide | Step-by-step walkthrough | Yes → App Home |
| 6 | Verification | "Send to Self" test | Yes → App Home |
| 7 | Success | Celebration | No (it's the payoff) |

---

### Screen 1: Welcome

**Layout:**

* Full screen
* App icon centered, vertically at ~35% from top — large (120pt), with a subtle glow animation (soft radial gradient pulse behind the icon, 2s loop)
* Headline below the icon
* Subline below the headline
* Bottom: a single button, full-width with generous padding

**Copy:**

> **Headline:** Welcome to Fence.
> **Subline:** Let's find out what you can safely spend today.
> It'll take about a minute.

**Button:** `Let's go →`

**Notes:**

* No sign-up. No email. No account creation. The user is IN.
* The line "about a minute" sets expectations and reduces anxiety.
* "Safely spend" introduces the core concept without explaining it.
* The icon glow is subtle — think Apple's Face ID setup animation, not a disco ball.

---

### Screen 2: The Promise

**Layout:**

* Full screen
* A single lock icon (SF Symbol: `lock.shield.fill`) centered at ~30% from top, rendered in a muted warm white, 80pt
* Two lines of text centered below the icon, generous line spacing
* Below the text: three small horizontal lines (like a minimal list), each with an SF Symbol and a short phrase
* Bottom: `Continue →` button

**Copy:**

> **Headline:**
> Your money stays on your phone.
> Not ours. We don't have servers.

> **The three lines:**
> 🔒 No account needed
> 📡 No internet required
> 👁 No one watching

**Button:** `Continue →`

**Notes:**

* This screen exists to answer the unspoken question every Indian user has when opening a finance app: "what are you going to do with my data?" We answer it in 2 seconds and move on.
* The three points use subtle SF Symbols (not emoji — use `lock.fill`, `antenna.radiowaves.left.and.right.slash`, `eye.slash.fill`) rendered small (14pt). Each line is left-aligned in a centered block.
* Don't linger. This is a 3-second screen, not a lecture.

---

### Screen 3: The Automation Pitch

**Layout:**

* Top: headline and subline
* Center: An abstract illustration or icon representing "set it and forget it" (SF Symbol `bolt.badge.automatic.fill` or similar)
* Bottom: Primary CTA and a secondary "Manual" link

**Copy:**

> **Headline:** Track expenses without opening the app.
> **Subline:** Fence uses a Shortcut to read your bank SMS the moment they arrive. It happens locally on your device. Zero effort, total privacy.

**Button:** `Set up Auto-Tracking →`
**Skip link:** `I prefer to add expenses manually →`

**Flow:**

* Tapping Button → Screen 4 (Shortcut Install)
* Tapping Skip → Screen 3B (Share to Fence Fallback)

**Notes:**

* We are not presenting a choice anymore. We are presenting the *best* way to use the app.
* "Without opening the app" is the key value proposition.

---

### Screen 3B: The Fallback (Share to Fence)

**Trigger:** Only shown if user clicked "I prefer to add expenses manually" on Screen 3.

**Layout:**

* Top: "Before you go..." headline
* Center: A static visual of the iOS Share Sheet with the Fence icon highlighted
* Bottom: "Show me how" button and "No thanks" link

**Copy:**

> **Headline:** A faster way than typing.
> **Subline:** If you don't want full automation, you can just **Share** a bank SMS to Fence directly from your Messages app. <Insert line on how it happens locally>
> **Button:** `Show me how (30s) →`
> **Skip link:** `No thanks, I'll type amounts →`

**Flow:**

* Tapping Button → Starts Share to Fence Demo Overlay (then to App Home)
* Tapping Skip → App Home (Manual Mode)

**Notes:**

* This captures the "privacy skeptics" or "lazy configurers" who rejected the full automation but might still appreciate a shortcut.

---

### Screen 4: Shortcut Install

**Layout:**

* Top: SF Symbol `arrow.down.app.fill` in brand accent color, 50pt
* Headline and subline
* A large, prominent card/button showing the Shortcut — styled like the native Shortcuts app card:
* Shortcut icon (our app icon, small)
* Shortcut name: "Log Expense to Fence"
* Subtitle: "Reads a bank SMS and logs it as an expense"
* `Add Shortcut →` button styled in brand accent


* Below the card: a transparency note (the new addition)
* Bottom: `Next →` button (enabled after shortcut is installed, or after a few seconds with a "I've added it" manual confirm), and skip link

**Copy:**

> **Headline:** Step 1 of 2: Install the Shortcut
> **Subline:** This takes one tap. It adds a Shortcut to your phone that knows how to read a bank SMS and turn it into an expense.

> **Shortcut card:**
> **Name:** Log Expense to Fence
> **Subtitle:** Parses bank SMS → creates expense entry
> **Button:** `Add Shortcut →`

> **Transparency Note:**
> You can open this Shortcut and read it yourself. It's designed to filter messages *before* sending them to the app, so your personal texts never leave your Messages app.

**Button:** `I've added it → Next`
**Skip link:** `Skip for now →`

**Notes:**

* Tapping "Add Shortcut" opens the iCloud Shortcuts link (`https://www.icloud.com/shortcuts/<shortcut-id>`) in the native Shortcuts app interface.
* This is a simple link open. No manual configuration required at this stage.
* The transparency note builds trust with technical users without scaring away casual users.

---

### Screen 5: Automation Guide ⭐

**This is the highest-friction screen. It needs to be flawless.**

**Layout:**

* A paginated, step-by-step interactive walkthrough.
* Each step occupies the full screen:
* Top 55%: a device frame (iPhone outline) showing an **animated GIF** of exactly what the user should see in the Shortcuts app at this step. The relevant button/area to tap is highlighted with a pulsing circle or subtle glow.
* Bottom 45%: step number, instruction text, and a `Next` button


* A progress bar at the top showing steps 1-5
* Persistent `Skip for now →` at the bottom of every sub-step

**The Steps:**

**Visual Component:**

> **[Component: Animated GIF rendered inside device frame]**
> *This component loops the specific action for the current step.*

**Step 5a: Open Shortcuts**

> **Instruction:** Open the **Shortcuts** app on your iPhone.
> **Helper:** It's pre-installed on every iPhone. If you can't find it, search for "Shortcuts" in Spotlight.
> **Button:** `Open Shortcuts` (deep-links to `shortcuts://` URL scheme)

**Step 5b: Go to Automation**

> **Instruction:** Tap the **Automation** tab at the bottom.
> **Button:** `Done, I'm there →`

**Step 5c: Create New Automation**

> **Instruction:** Tap the **+** button in the top right corner.
> **Button:** `Done →`

**Step 5d: Select Message Trigger**

> **Instruction:** Scroll down and tap **Message**.
> **Helper text:** This tells your iPhone: "When I get a text that looks like a bank alert, do something."

**Step 5e: Configure the Trigger**

> **Instruction:** Under **Message Contains**, type a single space. Just press spacebar once.
> **Input visual:** `[Space]`
> **Helper:** Why a space? This matches *every* message. The Shortcut then instantly checks if it's a bank transaction and ignores everything else. This ensures we never miss a weirdly formatted bank alert.

**Step 5f: Select Action**

> **Instruction:** Now tap **Run Shortcut** and select **"Log Expense to Fence"** — the one you just installed.

**Step 5g: Run Immediately**

> **Instruction:** Toggle on **Run Immediately**. This lets it work in the background without asking you each time.
> **Helper:** Without this, you'd get a notification asking "Run this automation?" every single time. Not ideal.

**Step 5h: Save**

> **Instruction:** Tap **Done**. That's it — your automation is live.
> **Button:** `I've set it up → Let's test it`

**Notes:**

* The GIFs MUST be pixel-accurate and match the current iOS version.
* The "Open Shortcuts" deep-link button is critical. Don't make them find the app.
* Each step is one action. Never ask them to do two things on one screen.
* The progress bar reduces anxiety.
* Every step has `Skip for now →`. No guilt, no friction.

---

### Screen 6: Verification — "Send to Self" ⭐

**This is the magic trick. The moment the app earns permanent trust.**

**Layout:**

* Top: a playful illustration — two iPhones side by side, one showing a message being sent, the other showing the same message arriving. (Conceptual: the SMS leaving and arriving on the same device.)
* Middle: headline, explainer, and the test message preview (shown in a styled SMS bubble)
* Bottom: primary button and what-to-expect note

**Copy:**

> **Headline:** Let's watch it work.
> **Explainer:** We've prepared a message that looks like a real bank SMS. You'll send it to yourself — and if everything is set up right, it'll appear as an expense in Fence automatically.
> **Trust line:** You'll type your own number into Messages. We never see it — the message sheet runs outside our app.

**Test message preview** (shown in a grey/green SMS bubble styled card):

```
Your a/c XX1234 debited by Rs. 149.00
for UPI txn to CoffeeCo. Bal: XXXXX.
Fence test — you can delete this.

```

> **What to expect:** After you send, come back here. If the automation catches it, you'll see a ₹149 expense appear. Like magic — except it's just your phone being smart.

**Button:** `Send Test Message →`

**Behavior:**

1. Tapping the button opens `MFMessageComposeViewController` with:
* **To:** empty (user fills in their own number)
* **Body:** pre-filled with the test SMS text above


2. User types their number, taps Send in the native Messages UI
3. App cannot read the "To" field (sandbox). This is the trust feature.
4. User returns to Fence.
5. App shows a waiting state...

**Waiting State:**

> **Screen shows:**
> * A subtle pulsing animation (a circle that expands and fades, like a radar ping)
> * Text: "Waiting for the automation to catch your message..."
> * A progress indicator: "Usually takes 5-10 seconds"
> * Below: `Having trouble? →` link
> 
> 

**After 5-10 seconds, if successful:**

* The waiting animation transforms — the radar ping collapses into a checkmark
* A haptic success tap (`.notification(.success)`)
* A card slides up from the bottom showing the caught expense:
* ₹149 — CoffeeCo
* Category auto-assigned
* "Logged automatically"


* Transition to Screen 7 (Success)

**If nothing happens after 20 seconds:**

> **The screen changes to:**
> **Headline:** Didn't catch that. No worries.
> **Body:** This usually means the automation trigger didn't match. Let's check a couple things:
> **Checklist:**
> * [ ] Did you send the message to your own number?
> * [ ] Is the Automation set to "Run Immediately"?
> * [ ] Did you enter a single space in "Message Contains"?
> 
> 
> **Buttons:**
> `Try again →` (re-opens the message sheet)
> `I'll set this up later →` (goes to App Home)
> **Helper:** You can always test this from Settings inside the app.

**After 2 failed attempts:**

> **The screen shifts tone:**
> **Headline:** Let's get you into the app.
> **Body:** The automation setup can be finicky. You can try again anytime from Settings — and in the meantime, Fence works great with manual entry too.
> **Button:** `Start using Fence →`

**Notes:**

* The test message includes "Fence test — you can delete this" so the user doesn't think it's a real transaction.
* The waiting state needs to feel alive, not frozen. The pulsing animation + timer text prevent "is it broken?" anxiety.
* Never let failure become a dead end. Two attempts max, then gracefully move on.
* The troubleshooting checklist is actionable — each item is something they can fix right now.

---

### Screen 7: Success / Celebration

**Layout:**

* Full screen
* Large checkmark animation center-screen — the checkmark draws itself (path animation, 600ms) then emits a subtle burst of particles
* Below: headline
* Below that: a summary of what's been set up, shown as a mini checklist with green checkmarks
* Bottom: `Start using Fence →` button

**Copy:**

> **Headline:** You're all set.
> **Summary checklist:**
> ✓ Shortcut installed
> ✓ Auto-tracking active
> **Subline:** Every transaction SMS from your banks will now become an expense entry. No manual work. No data leaving your phone.

**Button:** `Start using Fence →`

**Notes:**

* The checklist only shows items they actually completed.
* If they completed the verification, show the caught test expense as a mini-card: "Already caught: ₹149 — CoffeeCo (test)" with a small delete icon.
* A final haptic: `.notification(.success)` — the same one iOS uses when Apple Pay succeeds. Familiar, satisfying.

---

## Post-Onboarding: Bringing Back the Skippers

For users who skipped automation setup, we need persistent-but-respectful nudges. The brand doesn't nag — it waits for the right moment.

### The Home Screen Card

If automation isn't set up, a card appears on the home screen:

> **Card (always visible, dismissible after 3 dismissals):**
> **Icon:** `bolt.fill` (SF Symbol, accent color)
> **Headline:** Auto-tracking available
> **Body:** Your bank already texts you every transaction. Fence can log them automatically — via full automation or by sharing messages.
> **Buttons:** `Set up full automation →` / `Share to Fence instead →`
> **Dismiss:** `✕` (small, top-right of card)

**Behavior:**

* Shows on home screen below the Safe to Spend card
* Dismissing it 3 times makes it move to Settings only (respecting the user's choice)
* "Set up full automation" deep-links to the automation guide (Screen 5 onwards)
* "Share to Fence instead" deep-links to the Share to Fence demo

### The "3rd Manual Entry" Nudge

After the user manually logs their 3rd expense:

> **Inline toast/banner (appears briefly after the 3rd manual entry, then auto-dismisses after 5 seconds):**
> Three expenses logged by hand. Want Fence to catch these automatically?
> **Option A:** `Set up full automation →` (links to Shortcuts flow)
> **Option B:** `Share messages instead →` (links to Share to Fence demo)

**Notes:**

* This is the most powerful nudge because the user has now felt the friction of manual entry. They KNOW what it costs them.
* Offering both options respects different comfort levels.
* Only shows once. If dismissed, it doesn't return. Nagging is anti-brand.
* The tone is observational, not pushy: "Three expenses logged by hand" is a fact, not a guilt trip.

### The Weekly "What You Missed" Nudge

If the user has been using the app for a week without automation, and they've logged expenses manually:

> **Push notification (once per week, max 2 times total):**
> You logged 12 expenses this week. Auto-tracking could've caught most of them for you. → Set up

**Notes:**

* Only send this if they have notification permission (which we request contextually, not during onboarding).
* Max 2 of these. Ever. Then stop. If they haven't set up automation after 2 weeks of nudges, they've made their choice. Respect it.

---

## Edge Cases & Decision Log

### What about notification permission?

**Don't ask during onboarding.** Ask the first time a notification would be useful — e.g., when they set up a budget and we'd want to alert them when they're close to the limit. Pre-ask with context:

> "You've set a ₹5,000 food budget. Want a heads-up when you're close?"
> `Yes, notify me →` (triggers system permission dialog)

### What if they reinstall the app?

All local data is gone. The Shortcut and Automation still exist on their phone. Onboarding restarts, but on Screen 4 (Shortcut Install), detect that the Shortcut already exists and skip to Screen 5 (Automation Guide). If automation also exists, skip to App Home.

---

## Copy Tone Guide (for all onboarding screens)

| Do | Don't |
| --- | --- |
| "Let's find out what you can safely spend." | "Complete your profile to get started." |
| "This stays on your device. We literally can't see it." | "Your data is secured with end-to-end encryption." |
| "Your bank already texts you every transaction. Let's use that." | "Enable SMS automation for automatic expense logging." |
| "Didn't catch that. No worries." | "Error: Automation verification failed." |
| "You've logged 3 expenses by hand." | "You're missing out on automatic tracking!" |
| "Want a heads-up when you're close?" | "Enable notifications for the best experience." |

**Rules from [brand-narrative.md](../copywriting/brand-narrative.md), applied to onboarding:**

1. **Confident, not aggressive.** Every screen knows what it wants. No "maybe you'd like to..." hedging.
2. **Warm, not corporate.** "Let's watch it work" not "Verify your automation configuration."
3. **Playful, not silly.** "Like magic — except it's just your phone being smart." Not "Woo-hoo! 🎉 You did it!"
4. **Clear, not clever.** If a user has to re-read a line during onboarding, we've failed.

---

## Metrics to Track

| Metric | Target | Danger Zone |
| --- | --- | --- |
| Onboarding completion | >75% | <50% |
| Shortcut installation rate | >45% | <25% |
| Automation setup completion | >25% | <15% |
| **Share to Fence setup completion** | **>60%** | **<40%** |
| Verification success (of those who attempt) | >85% | <60% |
| **Share to Fence first parse (demo)** | **>70%** | **<50%** |
| Time to first manual expense (if skipped automation) | <2 min | >5 min |
| Automation setup from nudge (within 7 days) | >15% | <5% |
| **Share to Full Automation upgrade (within 30 days)** | **>15%** | **<5%** |
| D7 retention (automation users) | >60% | <40% |
| D7 retention (Share to Fence users) | >50% | <35% |
| D7 retention (manual-only users) | >35% | <20% |

**The gap between automation and manual retention is the business case for investing in this onboarding.** If automation users retain at 2x manual users, every percentage point of automation setup completion compounds into revenue.

---

## Summary: The Three Moments That Matter

1. **The First Parse.** (Screen 3B-Demo OR Screen 6) When a message becomes an expense — either via Share to Fence (share sheet → expense logged) or via Full Automation (test SMS → expense appears). This is when they decide the app is worth keeping.
2. **The Third Entry.** (Post-onboarding nudge) When a manual-mode user has logged 3 expenses by hand and gets the nudge to try parsing (Full Automation or Share to Fence). This is when skippers come back.
3. **The Safe to Spend Reveal.** (Post-onboarding) When the user finally inputs their income and fixed expenses inside the app and sees their number.

Everything else is scaffolding. Nail these moments and the onboarding works.