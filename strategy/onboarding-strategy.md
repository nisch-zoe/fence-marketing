# Onboarding Strategy — Fence

> The most important 3 minutes in the app's life.
> Last Updated: 2026-02-15

---

## Philosophy

The onboarding is not a tutorial. It's a first date.

Every other expense tracker onboards by asking for things: your email, your bank login, your SMS access, your trust. We onboard by *giving* things: a real number that matters (Safe to Spend), a beautiful experience, and proof that automation works without surveillance.

**Strategic context — the moat:** The moat is **local message parsing**, not manual tracking. Thousands of manual expense apps exist — no differentiation there. Zero iOS apps parse bank SMS locally without server involvement. Local parsing must remain the hero feature. Both Full Automation and Share to Fence use the *same* parsing engine; the difference is how the message gets to Fence.

**The 3-tier model:**

| Tier | Experience | Friction | Positioning |
|------|-----------|----------|-------------|
| **1. Full Automation** | Shortcuts triggers on SMS arrival | High setup, zero ongoing | "The full experience" |
| **2. Share to Fence** | User shares/forwards transaction SMS to app via iOS share sheet | Low setup, minimal ongoing | "Quick start" — same parsing engine, familiar UX |
| **3. Manual Entry** | User types amounts | Zero setup, high ongoing | Supported but not positioned as primary |

**Share to Fence** is the recommended starting point for most users. It uses the *same* local parsing engine as full automation — no server, no compromise. Users who find Shortcuts daunting can get the core value (parsed expenses from real bank SMS) in 30 seconds. Frame it as a stepping stone: Share → Full Automation. Manual entry remains available but is not highlighted as the primary path.

**Three rules:**
1. **Value before setup.** The user sees a meaningful number about their money before we ask them to configure anything.
2. **One path, many exits.** No forks, no choices. One guided path with a quiet "Skip for now" at every step. The user who completes everything and the user who bails at step 2 both end up in the app.
3. **The automation is an upgrade, not a requirement.** The app works without it. The automation makes it magical. Frame it that way.

---

## The Funnel (honest version)

```
Download → Open App → Income Entry → Safe to Spend Reveal → Choose Tracking Method (Screen 6)
                              ↓              ↓                              ↓
                          (skip)          (skip)                    ┌───────┴───────┐
                              ↓              ↓                        ↓               ↓
                              └──────────────┴────────────────  Full Auto    Share to Fence
                                                              (Shortcuts)   (30-sec demo)
                                                                    ↓               ↓
                                                              Shortcut Install    Screen 6B-Demo
                                                                    ↓               ↓
                                                              Automation Setup   First parse!
                                                                    ↓               ↓
                                                              Verification       App Home
                                                                    ↓         (can upgrade later)
                                                              Full App
                                                                    ↓
                              ┌──────────────────────────────────────┘
                              ↓
                     (skip at any step)
                              ↓
                     App Home (manual mode)
              + persistent "Set up auto-tracking" / "Share to Fence" card
```

**Why Share to Fence matters:** Users who find Shortcuts daunting can use Share to Fence instead. It's faster to set up (just needs one demo), delivers the same value proposition (local parsing), and has lower friction. Same parsing engine, familiar iOS share-sheet UX.

---

## Screen-by-Screen Breakdown

### Overview

| # | Screen | Purpose | Can Skip? |
|---|--------|---------|-----------|
| 1 | Welcome | Set tone, build anticipation | No (it's one screen) |
| 2 | The Promise | Privacy commitment in 2 lines | No (swipe to continue) |
| 3 | Income Entry | Get one real number | Yes → App Home |
| 4 | Fixed Expenses | Rent, EMIs, subscriptions | Yes → App Home |
| 5 | Safe to Spend Reveal | THE hero moment | No (it's the payoff) |
| 6 | Choose Tracking Method | Full Auto vs Share to Fence | Yes → App Home |
| 6B-Demo | Share to Fence Walkthrough | 2-3 step demo + test flow | Yes → App Home |
| 7 | Shortcut Install | One-tap install | Yes → App Home |
| 8 | Bank Selection | Which banks send you SMS? | Yes → App Home |
| 9 | Automation Guide | Step-by-step walkthrough | Yes → App Home |
| 10 | Verification | "Send to Self" test | Yes → App Home |
| 11 | Success | Celebration | No (it's the payoff) |

---

### Screen 1: Welcome

**Layout:**
- Full screen, dark background (pure black, #000000 for OLED)
- App icon centered, vertically at ~35% from top — large (120pt), with a subtle glow animation (soft radial gradient pulse behind the icon, 2s loop)
- Headline below the icon
- Subline below the headline
- Bottom: a single button, full-width with generous padding

**Copy:**

> **Headline:** Welcome to Fence.
>
> **Subline:** Let's find out what you can safely spend today.
> It'll take about a minute.

**Button:** `Let's go →`

**Notes:**
- No sign-up. No email. No account creation. The user is IN.
- The line "about a minute" sets expectations and reduces anxiety.
- "Safely spend" introduces the core concept without explaining it.
- The icon glow is subtle — think Apple's Face ID setup animation, not a disco ball.

---

### Screen 2: The Promise

**Layout:**
- Full screen, dark background
- A single lock icon (SF Symbol: `lock.shield.fill`) centered at ~30% from top, rendered in a muted warm white (#F5F0EB), 80pt
- Two lines of text centered below the icon, generous line spacing
- Below the text: three small horizontal lines (like a minimal list), each with an SF Symbol and a short phrase
- Bottom: `Continue →` button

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
- This screen exists to answer the unspoken question every Indian user has when opening a finance app: "what are you going to do with my data?" We answer it in 2 seconds and move on.
- The three points use subtle SF Symbols (not emoji — use `lock.fill`, `antenna.radiowaves.left.and.right.slash`, `eye.slash.fill`) rendered small (14pt) in the same muted white. Each line is left-aligned in a centered block.
- Don't linger. This is a 3-second screen, not a lecture.

---

### Screen 3: Income Entry

**Layout:**
- Top 30%: a soft illustration or icon — a simple stylized wallet or paycheck icon (SF Symbol: `indianrupeesign.circle.fill`), muted brand color, 60pt
- Below: headline and subline, left-aligned
- Large, prominent text input field with the ₹ symbol pre-filled, auto-focused with keyboard open on appear
- Input uses a monospaced or tabular number font, large (36pt), so the number feels important
- Below the input: a helper line in muted text
- Bottom: `Next →` button (disabled until input has a value), and below it a quiet `Skip for now` text link

**Copy:**

> **Headline:** What hits your account each month?
>
> **Subline:** Your take-home salary, after taxes. Just a rough number is fine.

> **Input placeholder:** `₹ 50,000`

> **Helper text:** This stays on your device. We literally can't see it.

**Button:** `Next →`
**Skip link:** `Skip for now →` (muted, small, below the button)

**Notes:**
- The keyboard opens automatically — no extra tap needed. This communicates momentum.
- "Rough number is fine" reduces pressure to be exact. We're building a habit, not filing taxes.
- The helper text ("We literally can't see it") is brand voice: reassuring, slightly playful, factual.
- If they skip, they go straight to App Home in manual mode. The Safe to Spend card shows "--" with a prompt to complete setup.

---

### Screen 4: Fixed Expenses

**Layout:**
- Headline and subline at top, left-aligned
- Below: a list of common fixed expense categories, each as a tappable card/row with:
  - Category icon (SF Symbol, muted color)
  - Category name
  - A `₹` input field on the right side of the row
- Pre-populated categories: Rent, EMI(s), Subscriptions, Utilities, Other
- Each row is collapsed by default — tapping it expands to show the input field
- A `+ Add another` link at the bottom of the list
- Bottom: `Next →` button and `Skip →` link

**Copy:**

> **Headline:** What's already spoken for?
>
> **Subline:** Rent, EMIs, subscriptions — the money that's gone before you even think about it.

**Category rows:**
| Icon | Label | Placeholder |
|------|-------|-------------|
| `house.fill` | Rent | `₹ 15,000` |
| `creditcard.fill` | EMI | `₹ 5,000` |
| `play.rectangle.fill` | Subscriptions | `₹ 500` |
| `bolt.fill` | Utilities | `₹ 2,000` |
| `ellipsis.circle.fill` | Other | `₹ 0` |

**Button:** `Show me my number →`
**Skip link:** `Skip for now →`

**Notes:**
- The button text "Show me my number" creates anticipation. They know something is coming.
- Users can fill in as many or as few as they want. Even just rent is enough.
- Placeholders show realistic Indian amounts as guidance, not defaults. The fields are empty until typed.
- This screen should feel quick — it's a checklist, not a form. Tap, type, next.

---

### Screen 5: Safe to Spend Reveal ⭐

**This is the single most important screen in the entire onboarding.**

**Layout:**
- Full screen, dark background
- The Safe to Spend number appears center-screen in a large, bold font (48-56pt), with a count-up animation from ₹0 to the calculated amount (800ms, ease-out curve)
- Above the number: the label "Safe to Spend" in smaller muted text (14pt)
- Below the number: a breakdown in very small text showing the math:
  `₹[income] − ₹[fixed] − ₹0 spent = ₹[safe to spend]`
- Subtle confetti/particle animation when the number lands (think Apple's iMessage confetti, but more restrained — tiny dots of light that drift and fade over 1.5s)
- A haptic "thud" (`.impact(.heavy)`) when the number lands
- Below the breakdown: a one-line explainer
- Bottom: `Continue →` button

**Copy:**

> **Label:** Safe to Spend
>
> **Number:** ₹XX,XXX
>
> **Breakdown:** ₹[income] − ₹[fixed expenses] = ₹[this number]
>
> **Explainer:** This is what you can actually spend this month. It updates as you spend.

**Button:** `Continue →`

**Notes:**
- This is the "aha" moment. The user has never seen this number before. Their bank shows a balance that doesn't account for rent, EMIs, subscriptions. This is the REAL number.
- The count-up animation + haptic creates a sensory moment. It should feel like a reveal, not a calculation.
- The particle animation is subtle. Not playful — elegant. Think of it as the app acknowledging this is a meaningful moment.
- The breakdown shows the math to build trust — no magic, just arithmetic they can verify.
- No skip on this screen. It's the payoff for the last two screens.
- **If they skipped income entry:** They don't see this screen. They go straight to the app with a card prompting them to complete setup.

---

### Screen 6: Choose Your Tracking Method

**Layout:**
- Top: headline and subline
- Two clear card-based options, stacked vertically (or split screen on larger devices)
- Each option shows: icon, headline, 1-line description, setup time
- Bottom: skip link (manual entry)

**Copy:**

> **Headline:** How do you want to track expenses?
>
> **Subline:** Both options use the same local parsing — your bank SMS becomes an expense, on your phone, no server.

**Option A — Full Automation:**
> **Icon:** `bolt.fill` (SF Symbol)
> **Headline:** Set it and forget it
> **Description:** Shortcuts triggers when bank SMS arrives. Zero ongoing effort.
> **Setup time:** 2–3 minutes
> **Button:** `Set up full automation →`

**Option B — Share to Fence:**
> **Icon:** `square.and.arrow.up` (SF Symbol)
> **Headline:** Share messages to Fence
> **Description:** When you get a bank SMS, just share it to Fence. Same parsing, zero setup.
> **Setup time:** 30 seconds to learn
> **Button:** `Show me how →`

**Skip link:** `I'll add expenses manually →`

**Flow:**
- Tapping Option A → Screen 7 (Shortcut Install)
- Tapping Option B → Screen 6B-Demo (Share to Fence walkthrough)
- Tapping Skip → App Home (manual mode)

**Notes:**
- This is the fork. Manual entry is a valid choice — no judgment, no guilt.
- Both options lead with the same value: local parsing. The difference is friction vs. automation.
- The illustration from the original Auto-Tracking Pitch (SMS → expense card) can appear as a subtle background or above the options to reinforce the concept.

---

### Screen 7: Shortcut Install

**Layout:**
- Top: SF Symbol `arrow.down.app.fill` in brand accent color, 50pt
- Headline and subline
- A large, prominent card/button showing the Shortcut — styled like the native Shortcuts app card:
  - Shortcut icon (our app icon, small)
  - Shortcut name: "Log Expense to Fence"
  - Subtitle: "Reads a bank SMS and logs it as an expense"
  - `Add Shortcut →` button styled in brand accent
- Below the card: a reassurance line
- Bottom: `Next →` button (enabled after shortcut is installed, or after a few seconds with a "I've added it" manual confirm), and skip link

**Copy:**

> **Headline:** Step 1 of 2: Install the Shortcut
>
> **Subline:** This takes one tap. It adds a Shortcut to your phone that knows how to read a bank SMS and turn it into an expense.

> **Shortcut card:**
> **Name:** Log Expense to Fence
> **Subtitle:** Parses bank SMS → creates expense entry
> **Button:** `Add Shortcut →`

> **Reassurance:** The Shortcut runs entirely on your iPhone. It can't send data anywhere — Apple doesn't allow it.

**Button:** `I've added it → Next`
**Skip link:** `Skip for now →`

**Notes:**
- Tapping "Add Shortcut" opens the iCloud Shortcuts link in an in-app browser or redirects to the Shortcuts app, where the native "Add Shortcut" confirmation appears.
- When they return to the app, we ideally detect the shortcut was installed (if technically feasible via `NSUserActivity` or a URL callback). If not, the "I've added it" button serves as manual confirmation.
- "Step 1 of 2" sets expectations — they know there's one more step. Two is manageable. Seven is not.
- The reassurance line matters. "Apple doesn't allow it" is a trust transfer — Apple's credibility backs our claim.

---

### Screen 8: Bank Selection

**Layout:**
- Headline at top
- A scrollable grid of bank logos/names as selectable chips — multi-select enabled
- Common Indian banks pre-populated: SBI, HDFC, ICICI, Axis, Kotak, Yes Bank, IndusInd, PNB, BOB, Federal, IDFC First, AU Small Finance
- A search/filter bar at the top of the grid
- `+ My bank isn't here` option at the end (opens a text input)
- Bottom: `Next →` button, skip link

**Copy:**

> **Headline:** Which banks text you?
>
> **Subline:** Select the banks that send you transaction SMS. This helps us set up the right triggers.

**Button:** `Next →`
**Skip link:** `Skip →`

**Notes:**
- This screen serves two purposes:
  1. **Practical:** We use the bank names to pre-fill the automation trigger keywords (e.g., "HDFC" or "SBI" in the message text filter). This makes the next step easier.
  2. **Psychological:** Selecting your banks feels productive. It makes the user feel like the app is being configured *for them*.
- The chips should show the bank's brand color as a subtle tint. Familiar visual = trust.
- If they select 3+ banks, show a small encouraging line: "Nice — that's a lot of transactions Fence can catch automatically."

---

### Screen 9: Automation Guide ⭐

**This is the highest-friction screen. It needs to be flawless.**

**Layout:**
- A paginated, step-by-step interactive walkthrough. Think of Apple's "Move to iOS" or "Set up Face ID" guided flows.
- Each step occupies the full screen:
  - Top 55%: a device frame (iPhone outline) showing a **screenshot or screen recording** of exactly what the user should see in the Shortcuts app at this step. The relevant button/area to tap is highlighted with a pulsing circle or subtle glow.
  - Bottom 45%: step number, instruction text, and a `Next` button
- A progress bar at the top showing steps 1-5
- Persistent `Skip for now →` at the bottom of every sub-step
- An option to "Watch a video instead" that opens a 30-second screen recording (embedded or linked)

**The Steps:**

**Step 9a: Open Shortcuts**

> **Screenshot area:** iOS home screen with the Shortcuts app icon highlighted
>
> **Instruction:** Open the **Shortcuts** app on your iPhone.
>
> **Helper:** It's pre-installed on every iPhone. If you can't find it, search for "Shortcuts" in Spotlight.
>
> **Button:** `Open Shortcuts` (deep-links to `shortcuts://` URL scheme)

**Step 9b: Go to Automation**

> **Screenshot area:** Shortcuts app with the "Automation" tab highlighted at the bottom
>
> **Instruction:** Tap the **Automation** tab at the bottom.
>
> **Button:** `Done, I'm there →`

**Step 9c: Create New Automation**

> **Screenshot area:** Automation tab with the "+" button highlighted in top-right corner
>
> **Instruction:** Tap the **+** button in the top right corner.
>
> **Button:** `Done →`

**Step 9d: Select Message Trigger**

> **Screenshot area:** The "New Automation" sheet with "Message" option highlighted
>
> **Instruction:** Scroll down and tap **Message**.
>
> **Helper text:** This tells your iPhone: "When I get a text that looks like a bank alert, do something."

**Step 9e: Configure the Trigger**

> **Screenshot area:** The Message automation config screen. The "Message Contains" field is highlighted, pre-showing the bank keyword (e.g., "debited" or the bank name they selected in Screen 8).
>
> **Instruction:** Under **Message Contains**, type: `debited`
>
> **Helper:** This catches most bank transaction SMS. If you selected [HDFC/SBI/etc.], you can also use your bank name.
>
> **Note:** If multiple banks were selected, we show the most universal keyword first ("debited") and suggest they can create additional automations for each bank later.

**Step 9f: Select Action**

> **Screenshot area:** The action picker with "Run Shortcut" highlighted
>
> **Instruction:** Now tap **Run Shortcut** and select **"Log Expense to Fence"** — the one you just installed.

**Step 9g: Run Immediately**

> **Screenshot area:** The automation summary screen with "Run Immediately" toggle highlighted
>
> **Instruction:** Toggle on **Run Immediately**. This lets it work in the background without asking you each time.
>
> **Helper:** Without this, you'd get a notification asking "Run this automation?" every single time. Not ideal.

**Step 9h: Save**

> **Screenshot area:** The "Done" button in the top-right corner
>
> **Instruction:** Tap **Done**. That's it — your automation is live.
>
> **Button:** `I've set it up → Let's test it`

**Alternative: Video Walkthrough**

At the top of Screen 9, before the step-by-step begins:

> **Link:** `📹 Watch a 30-second walkthrough instead`

This opens an embedded video player (or links to a short unlisted video) showing the entire Shortcuts → Automation → Configure → Save flow in real-time on a real iPhone. No voiceover — just screen recording with subtle pointer indicators. 30 seconds max.

**Notes:**
- The screenshots MUST be pixel-accurate and match the current iOS version. Nothing destroys trust faster than a guide that doesn't match what they see on screen.
- The "Open Shortcuts" deep-link button is critical. Don't make them find the app.
- Each step is one action. Never ask them to do two things on one screen.
- The progress bar reduces anxiety: "I'm on step 4 of 7, almost there."
- Every step has `Skip for now →`. No guilt, no friction. If they bail at step 5, they still have the Shortcut installed — they just need to come back and finish the automation later.
- **For users who selected multiple banks:** After completing the first automation, show a screen: "Want to add another automation for [Bank 2]? Same steps, different keyword." Keep it optional.

---

### Screen 10: Verification — "Send to Self" ⭐

**This is the magic trick. The moment the app earns permanent trust.**

**Layout:**
- Top: a playful illustration — two iPhones side by side, one showing a message being sent, the other showing the same message arriving. (Conceptual: the SMS leaving and arriving on the same device.)
  - **Image description:** A minimal, dark-themed illustration of a single iPhone with a message bubble floating up from the Messages icon and curving back down into the Fence app icon. A circular arrow suggests the round-trip. Clean, geometric, no photorealism.
- Middle: headline, explainer, and the test message preview (shown in a styled SMS bubble)
- Bottom: primary button and what-to-expect note

**Copy:**

> **Headline:** Let's watch it work.
>
> **Explainer:** We've prepared a message that looks like a real bank SMS. You'll send it to yourself — and if everything is set up right, it'll appear as an expense in Fence automatically.
>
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
   - **To:** empty (user fills in their own number)
   - **Body:** pre-filled with the test SMS text above
2. User types their number, taps Send in the native Messages UI
3. App cannot read the "To" field (sandbox). This is the trust feature.
4. User returns to Fence.
5. App shows a waiting state...

**Waiting State:**

> **Screen shows:**
> - A subtle pulsing animation (a circle that expands and fades, like a radar ping)
> - Text: "Waiting for the automation to catch your message..."
> - A progress indicator: "Usually takes 5-10 seconds"
> - Below: `Having trouble? →` link

**After 5-10 seconds, if successful:**
- The waiting animation transforms — the radar ping collapses into a checkmark
- A haptic success tap (`.notification(.success)`)
- A card slides up from the bottom showing the caught expense:
  - ₹149 — CoffeeCo
  - Category auto-assigned
  - "Logged automatically"
- Transition to Screen 11 (Success)

**If nothing happens after 20 seconds:**

> **The screen changes to:**
>
> **Headline:** Didn't catch that. No worries.
>
> **Body:** This usually means the automation trigger didn't match. Let's check a couple things:
>
> **Checklist:**
> - [ ] Did you send the message to your own number?
> - [ ] Is the Automation set to "Run Immediately"?
> - [ ] Does the trigger keyword match? (It should look for "debited")
>
> **Buttons:**
> `Try again →` (re-opens the message sheet)
> `I'll set this up later →` (goes to App Home)
>
> **Helper:** You can always test this from Settings inside the app.

**After 2 failed attempts:**

> **The screen shifts tone:**
>
> **Headline:** Let's get you into the app.
>
> **Body:** The automation setup can be finicky. You can try again anytime from Settings — and in the meantime, Fence works great with manual entry too.
>
> **Button:** `Start using Fence →`

**Notes:**
- The test message includes "Fence test — you can delete this" so the user doesn't think it's a real transaction.
- We use "debited" in the test message because that's the keyword they set up in the automation trigger. The test is designed to match.
- The waiting state needs to feel alive, not frozen. The pulsing animation + timer text prevent "is it broken?" anxiety.
- Never let failure become a dead end. Two attempts max, then gracefully move on.
- The troubleshooting checklist is actionable — each item is something they can fix right now.

---

### Screen 11: Success / Celebration

**Layout:**
- Full screen, dark background
- Large checkmark animation center-screen — the checkmark draws itself (path animation, 600ms) then emits a subtle burst of particles
- Below: headline
- Below that: a summary of what's been set up, shown as a mini checklist with green checkmarks
- Bottom: `Start using Fence →` button

**Copy:**

> **Headline:** You're all set.
>
> **Summary checklist:**
> ✓ Safe to Spend: ₹XX,XXX
> ✓ Shortcut installed
> ✓ Auto-tracking active
>
> **Subline:** Every transaction SMS from [Bank 1, Bank 2] will now become an expense entry. No manual work. No data leaving your phone.

**Button:** `Start using Fence →`

**Notes:**
- The checklist only shows items they actually completed. If they skipped fixed expenses, it shows "Safe to Spend: Set up →" as a link.
- If they completed the verification, show the caught test expense as a mini-card: "Already caught: ₹149 — CoffeeCo (test)" with a small delete icon.
- The particle burst on the checkmark should match the Safe to Spend reveal particles (Screen 5) — visual continuity.
- A final haptic: `.notification(.success)` — the same one iOS uses when Apple Pay succeeds. Familiar, satisfying.

---

## Post-Onboarding: Bringing Back the Skippers

For users who skipped automation setup, we need persistent-but-respectful nudges. The brand doesn't nag — it waits for the right moment.

### The Home Screen Card

If automation isn't set up, a card appears on the home screen:

> **Card (always visible, dismissible after 3 dismissals):**
>
> **Icon:** `bolt.fill` (SF Symbol, accent color)
>
> **Headline:** Auto-tracking available
>
> **Body:** Your bank already texts you every transaction. Fence can log them automatically — via full automation or by sharing messages.
>
> **Buttons:** `Set up full automation →` / `Share to Fence instead →`
> **Dismiss:** `✕` (small, top-right of card)

**Behavior:**
- Shows on home screen below the Safe to Spend card
- Dismissing it 3 times makes it move to Settings only (respecting the user's choice)
- "Set up full automation" deep-links to the automation guide (Screen 7 onwards)
- "Share to Fence instead" deep-links to the Share to Fence demo (Screen 6B-Demo)

### The "3rd Manual Entry" Nudge

After the user manually logs their 3rd expense:

> **Inline toast/banner (appears briefly after the 3rd manual entry, then auto-dismisses after 5 seconds):**
>
> Three expenses logged by hand. Want Fence to catch these automatically?
>
> **Option A:** `Set up full automation →` (links to Shortcuts flow)
> **Option B:** `Share messages instead →` (links to Share to Fence demo)

**Notes:**
- This is the most powerful nudge because the user has now felt the friction of manual entry. They KNOW what it costs them.
- Offering both options respects different comfort levels — some will prefer the quick Share flow, others the full automation.
- Only shows once. If dismissed, it doesn't return. Nagging is anti-brand.
- The tone is observational, not pushy: "Three expenses logged by hand" is a fact, not a guilt trip.

### The Weekly "What You Missed" Nudge

If the user has been using the app for a week without automation, and they've logged expenses manually:

> **Push notification (once per week, max 2 times total):**
>
> You logged 12 expenses this week. Auto-tracking could've caught most of them for you. → Set up

**Notes:**
- Only send this if they have notification permission (which we request contextually, not during onboarding).
- Max 2 of these. Ever. Then stop. If they haven't set up automation after 2 weeks of nudges, they've made their choice. Respect it.

---

## Edge Cases & Decision Log

### What if the user has no bank SMS?
Some users may use UPI apps that don't send SMS (e.g., GPay notifications instead of SMS). 

> **On Screen 6 (Auto-Tracking Pitch), add a small link:**
>
> `My bank doesn't send SMS →`
>
> **This opens a brief explainer:**
>
> "Some banks and UPI apps send push notifications instead of SMS. Fence automation currently works with SMS. You can still log expenses manually, via Siri ("Hey Siri, spent 500 on food"), or by sharing text to Fence from any app.
>
> We're working on notification-based automation. Want us to notify you when it's ready?"
>
> `Yes, remind me →` / `No thanks →`

### What about notification permission?
**Don't ask during onboarding.** Ask the first time a notification would be useful — e.g., when they set up a budget and we'd want to alert them when they're close to the limit. Pre-ask with context:

> "You've set a ₹5,000 food budget. Want a heads-up when you're close?"
>
> `Yes, notify me →` (triggers system permission dialog)

### What if they reinstall the app?
All local data is gone. The Shortcut and Automation still exist on their phone. Onboarding restarts, but on Screen 7 (Shortcut Install), detect that the Shortcut already exists and skip to Screen 9 (Automation Guide). If automation also exists, skip to App Home.

### What about iPad?
iPad doesn't receive SMS. Skip the entire automation flow. Show manual entry + Siri as the primary methods. Consider Clipboard automation (copy a text → open Fence → auto-parse) as an alternative.

---

## Copy Tone Guide (for all onboarding screens)

| Do | Don't |
|----|-------|
| "Let's find out what you can safely spend." | "Complete your profile to get started." |
| "This stays on your device. We literally can't see it." | "Your data is secured with end-to-end encryption." |
| "Your bank already texts you every transaction. Let's use that." | "Enable SMS automation for automatic expense logging." |
| "Didn't catch that. No worries." | "Error: Automation verification failed." |
| "You've logged 3 expenses by hand." | "You're missing out on automatic tracking!" |
| "Want a heads-up when you're close?" | "Enable notifications for the best experience." |

**Rules from brand-narrative.md, applied to onboarding:**
1. **Confident, not aggressive.** Every screen knows what it wants. No "maybe you'd like to..." hedging.
2. **Warm, not corporate.** "Let's watch it work" not "Verify your automation configuration."
3. **Playful, not silly.** "Like magic — except it's just your phone being smart." Not "Woo-hoo! 🎉 You did it!"
4. **Clear, not clever.** If a user has to re-read a line during onboarding, we've failed.

---

## Metrics to Track

| Metric | Target | Danger Zone |
|--------|--------|-------------|
| Onboarding completion (through Safe to Spend) | >75% | <50% |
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

1. **The Number.** (Screen 5) When the user sees their Safe to Spend for the first time. This is when they decide the app is worth their time.

2. **The First Parse.** (Screen 6B-Demo OR Screen 10) When a message becomes an expense — either via Share to Fence (share sheet → expense logged) or via Full Automation (test SMS → expense appears). This is when they decide the app is worth keeping.

3. **The Third Entry.** (Post-onboarding nudge) When a manual-mode user has logged 3 expenses by hand and gets the nudge to try parsing (Full Automation or Share to Fence). This is when skippers come back.

Everything else is scaffolding. Nail these three moments and the onboarding works.
