---
title: Reddit Posts
parent: Drafts
nav_order: 2
---

# Reddit Posts — Fence Marketing

## Template: "Before → Discovery → After"

```
**Title:** [Relatable problem statement as question or revelation]

**Body:**
[Before — 2-3 sentences about the pain point. Use first person. Be specific about Indian context (UPI, salary day, EMIs)]

[Discovery — 1-2 sentences about finding/building the solution. Mention app name naturally, NO links]

[After — 2-3 sentences about the transformation. Include a specific metric or feeling]

[Optional CTA — "Has anyone else tried going fully local for expense tracking?" or similar discussion prompt]
```

---

## Draft Posts

### Draft 1: r/personalfinanceindia
**Title:** Finally stopped letting my bank app guilt-trip me about spending

I used to open PhonePe or GPay after every transaction and just... stare at the balance going down. No context, no plan, just anxiety. My salary would hit on the 1st and by the 15th I'd have no idea where ₹20k went.

Started tracking expenses on my phone — fully offline, no cloud, no bank integration. Just me and my spending. The thing that changed everything was seeing my "safe to spend" number instead of my balance. Balance means nothing. Safe to spend = what's actually left after rent, EMIs, subscriptions.

Three months in: I've saved ₹8k more per month without "budgeting." Just awareness.

Anyone else gone the manual tracking route? What's worked for you?

---

### Draft 2: r/developersIndia
**Title:** Built an Fence that stores zero data on any server — here's why

Honest question: how many of you actually read the privacy policy of your finance apps? I did for three popular ones and... yikes.

As a dev, I got frustrated enough to build my own Fence. Core principle: your spending data never leaves your iPhone. No server, no cloud sync (unless you explicitly want iCloud), no analytics. Just SwiftUI + local storage.

The UX challenge was making "manual entry" not feel like homework. Ended up using Apple Shortcuts for automation — now my expenses log themselves from UPI notifications without any server seeing the data.

Would love feedback from other devs who care about this stuff. What's your take on local-first vs cloud-first for sensitive financial data?

---

### Draft 3: r/india
**Title:** UPI made payments easy but tracking spending impossible — here's what I did

UPI is amazing for payments. But I realized I have 47 transactions across PhonePe, GPay, and Paytm last month and NO unified view of where my money actually went.

Bank statements are useless — "UPI/CR/12345678" tells me nothing. Each payment app only shows its own transactions. And none of them answer the only question that matters: "How much can I safely spend before next salary?"

Started using a simple Fence that just shows my "Safe to Spend" — income minus bills minus what I've already spent. It runs entirely on my phone, no sign-up, no linking bank accounts. Changed my relationship with money completely.

Curious — how do you all track spending across multiple UPI apps?

---

### Draft 4: r/iphone
**Title:** Found a way to track expenses from bank SMS without any app reading my messages

I've always been wary of expense apps that want access to my SMS or bank feeds. Feels like handing over my entire financial life to a third party.

Found something different: an app that parses bank SMS only when I explicitly share them. I get a transaction notification, tap Share, send it to the app — and it logs the expense. All parsing happens on-device. Nothing goes to a server. The app never reads my messages unless I choose to forward one.

It's the same local parsing engine they use for full Shortcuts automation, but with zero setup. Just the share sheet.

How do you all handle expense tracking on iPhone? Manual entry, automation, or something else?
