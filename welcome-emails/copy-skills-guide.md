# SpotOn Onboarding Email — Copy & Content Skills Guide

A reference for writing, editing, or generating new emails in the SpotOn onboarding sequence. Patterns extracted from the production emails.

---

## 1. Voice principles

### Hit harder

Every line earns its place. Cut filler words. Cut "we're excited," "we're glad," "thank you for choosing." Never thank the reader for existing. Never describe their effort back to them ("you put in the work").

### Fact-first

Lead with the fact, then the consequence. Never lead with sentiment.

> ✅ "Your kickoff call is scheduled."
> ✅ "We missed you on the kickoff call."
> ✅ "Your install is in 3 days."
> ❌ "We're so glad you booked your kickoff call!"
> ❌ "Today's a big day for Corner Diner!"

### Conversational where it counts

Talk like a person. Avoid corporate-speak, but also avoid being cute. "Same drill as last time." "Things come up." "No worries." These are fine. "Buckle up" or "let's rock and roll" is not.

### One idea per sentence

Don't pile clauses. The redesign repeatedly broke long sentences into 1–2 short ones.

> ✅ "We're meeting today to plan your install."
> ❌ "We're meeting today to map your install, build the plan around your hours, and lock your install date."

### Skip the AI-speak telltales

- No "we're excited to have you as part of the family"
- No "thank you for choosing SpotOn"
- No "track performance, manage your team, stay connected with customers, and more"
- No em-dash lists of platitudes
- No "congratulations and thank you"
- No closing emotional flourish that adds nothing

### When you cut, cut hard

If a sentence doesn't change what the reader does, delete it. The redesign removed lines like:
- "Pick a time today and we'll keep you on track." (after a clear CTA)
- "Things come up." (when context already implies it)
- "From today through go-live, I'm your point of contact for anything install-related." (overpromising)

---

## 2. Email structure

Every email follows the same skeleton. Pick the parts that fit.

```
preheader        ← inbox preview, ~50 char, factual
hero             ← banner with logo + journey + headline
body             ← 1–2 short paragraphs, lede greeting
[chip]           ← optional status tag (Action needed / Reminder / Done / Today / Shipped / On the way)
[callout]        ← aside / when card / items checklist / helper / next
[CTA]            ← single button + optional caption
[support detail] ← helper line if rescheduling/contacting matters
signature        ← "Talk soon, / Team Name"
```

### The headline

- **Sentence-case in markdown, set to UPPERCASE in CSS via `text-transform`.** Don't write in caps.
- One mark word per headline. Word that carries the meaning, not a connector.
  - ✅ "You **picked** us"
  - ✅ "Let's **schedule** your install"
  - ✅ "Your menu consult is **booked**"
  - ❌ "Let's get **you** rescheduled" (mark on a connector)
- Two marks: `--underline` (line beneath, default for verbs/actions) and `--circle` (loop around, used for destinations like "site," "ready," "next").
- All marks render turquoise via filter — don't reference color in copy.

### The body

- Always `Hi Maria,` (or merchant name) in `.lede` style.
- 1–2 sentences max for the body proper. Three is the upper limit and only when a fact + a consequence + a "what's next" all need to live there.
- 12px between body paragraphs. The CSS handles it; just write tight.

### The chip (status tag)

Used at the top of the body to color-code the email's state:

| Chip | Color | When to use |
|---|---|---|
| Action needed | Amber | Merchant must do something (nudge, reschedule) |
| Reminder | Purple | Day-of or about-to-happen reminders |
| Done | Green | Success / completion (booked, approved) |
| Shipped | Green | Hardware ships |
| On the way | Green | Inbound (installer arriving, etc.) |
| Today | Purple | Day-of arrival/install |

Chips are short — one or two words. Not full sentences.

### CTAs

- Imperative + object: `Schedule kickoff call`, `Pick a new time`, `Join Zoom`, `See menu`, `Activate my account`.
- One CTA per email. If you want a secondary action, put it in the helper line as a reply prompt.
- Caption beneath CTA is for time zone reminders, format requirements, or duration. 13px muted gray. Keep it under 12 words.
  - ✅ "Make sure to pick your time zone."
  - ✅ "Join from a laptop or desktop with strong internet, not a phone."

### Callouts

Three flavors used across the sequence:

- **Aside (amber)** — used for warnings, deadlines, "if X then Y" stakes. Always has a title + body.
- **Items checklist (slate)** — used for "Have ready" / "Before the call" lists with circle bullets.
- **Helper (light blue)** — used for the "Reply if X" or "Need to reschedule? Call Y" support line. Always at the bottom of the email near the signature.
- **Next (light blue)** — short "What's next" callout used in success emails.

### Signature

Always two lines:
- Line 1: `Talk soon,` or `Welcome to SpotOn,` or `Welcome aboard,`
- Line 2: Team name. **No individual names.** Names get assigned later when context demands it (the on-site installer, e.g., Marcus Chen on the install-day emails).

Team names by section:
- Onboarding sequence (kickoff): **The Onboarding Team**
- Menu workflow: **The SpotOn Menu Consultation Team**
- Site readiness: **SpotOn Site Readiness Team**
- Account / signup: **The SpotOn Team**

Only `installer-intro`, `pre-install`, `install-day` use a personal signature (Marcus Chen, SpotOn Installer) because by that point the merchant has a specific person on-site.

---

## 3. Pattern library

The same merchant flow has 5 archetypal email types. Reuse the patterns.

### Pattern A — Schedule invite

Used when we need the merchant to book something for the first time.

- Title: imperative ("Schedule your X")
- Headline: action-oriented ("Now we build your menu," "Let's schedule your install," "Let's make sure your space is ready")
- Body: 1 sentence on why now, 1 sentence on what to do (or: just the why; the CTA does the rest)
- CTA: `Schedule X`
- Caption: time zone reminder, duration
- Optional: items checklist with what to know / what to bring

### Pattern B — Nudge (didn't book)

Used when the merchant hasn't scheduled and the deadline matters.

- Title: "Reminder: schedule your X"
- Headline: stakes-forward ("Don't lose your install date," "Let's get your install on the calendar")
- Chip: Action needed (amber)
- Body: 1 sentence — "Your X isn't on the calendar yet."
- CTA: `Schedule X` (same CTA as the invite)
- Aside callout naming the consequence ("If we don't meet in time / Your install date moves...")

### Pattern C — Scheduled (success)

Triggered when the merchant books from any prior scheduling email.

- Title: "Your X is scheduled"
- Headline: "[Subject] is **booked**" (mark on "booked")
- Chip: Done (green)
- Body: 1 sentence confirming the booking.
- `Next` callout: what to expect on the call (Zoom link, format)
- `Items` checklist: short prep list. **For follow-up consults: don't repeat the full list. Use a one-liner ("You know the drill — same prep as last time.")**

### Pattern D — Reminder (day-of)

Used the day of a scheduled call.

- Title: "Today's your X" or "We're walking your site today"
- Headline: same theme, mark on a strong word ("**Today's** your kickoff call," "We're walking your site **today**")
- Chip: Reminder (purple)
- Body: 1 sentence ("We're meeting today to X. Y minutes on Zoom.")
- `When` card with date + time + Zoom note
- CTA: `Join Zoom` (or `Pick a new time` for reschedules)
- Caption: format reminder ("Join from a laptop or desktop, not a phone")
- Items checklist: have-ready items
- Helper: "Running late or need to move it? Reply to this email or call (312) 555-0142."

### Pattern E — Reschedule (no-show)

Used when the merchant misses a call.

- Title: "Let's try this again" or "Let's get your install back on track" or "Let's pick a new time"
- Headline: matches title
- Chip: Action needed (amber)
- Body: 1 sentence acknowledging the miss. **Don't pile on. Don't lecture.**
  - ✅ "We missed you at the menu consult today."
  - ✅ "We missed you on the kickoff call."
- CTA: `Pick a new time`
- Helper: reply / phone fallback

### Pattern F — Recap / approval / confirmation

Used after something is done and we're handing context back.

- Title: descriptive of the artifact ("Recap from our kickoff call," "Approve your menu," "Your menu is built")
- Headline: same idea
- Body: 1 short paragraph framing the deliverable
- Items list: what was decided / what they need to send / what to review
- Optional aside with deadline language ("Don't lose your install date / You will have to reschedule if...")
- CTA only when action is required (e.g., `See menu`)

---

## 4. Specific copy decisions (do / don't)

### Time zone language

Always say "Make sure to pick your time zone." in the caption when time-zone-aware booking matters. Don't bury it in the body.

### Hardware / install language

- "Hardware ships" not "we will ship the hardware to you"
- "Install day is locked" → only used when ALL prerequisites are confirmed. Don't use as filler in earlier emails.
- "You will have to reschedule your install date if..." — full consequence stated directly.

### Scheduling consequences

Whenever scheduling impacts a downstream date, say it clean:

> "We can't schedule your install date until we kickoff."
> "Hardware can't ship and your install date can't be confirmed."
> "Your install date moves. Hardware can ship, but we can't go live until your menu is ready."

Don't dress it in encouragement. The merchant needs the consequence.

### Support fallbacks

Standard helper line when reschedule/support matters:

> "Calendar not working for you? Reply to this email or call us at (312) 555-0142. We'll find a time that fits."

Don't overpromise. Don't add "I'm here for you 24/7."

### "Same drill" / returning context

For follow-up flows (e.g., second menu consult), don't re-list the full prep checklist. One sentence acknowledging the merchant's been here before:

> "You know the drill — same prep as last time."
> "Same drill as last time. Pick a time and we'll keep moving."
> "Same setup as before — menu in hand, ready to go on Zoom."

---

## 5. Title / headline / preheader pattern

The three-tier framing for every email:

| Layer | Job | Length | Voice |
|---|---|---|---|
| Subject line | Inbox identity. Why open. | 30–60 char | Imperative or descriptive |
| Preheader | Why this matters now. | 50–90 char | Fact-first |
| Headline | What this email is. | 2–6 words rendered as h1 | Punch, mark on key word |

### Examples

| Subject | Preheader | Headline |
|---|---|---|
| Schedule your kickoff call | Your Kickoff: coming soon. | Let's **schedule** your install |
| Reminder: schedule your kickoff call | First step is the kickoff call. Pick a time to start the clock. | Let's get your install on the **calendar** |
| Your kickoff is scheduled | You will hear from your Onboarding Specialist soon. | You're **booked** |
| Today's your kickoff call | 2:00 PM CT today. Laptop or desktop, wired internet if you have it. | **Today's** your kickoff call |
| Let's try this again | No worries. Pick a new time and we'll get going. | Let's try this **again** |
| Recap from our kickoff call | Six things to send over and your install deadlines. | Here's your kickoff **recap** |
| Schedule your virtual site inspection | 30 minutes on Zoom. We walk your space and check the basics. | Let's make sure your space is **ready** for install |

The preheader carries the operational detail. The headline sets the emotional tone.

---

## 6. Banned phrases (don't ever use)

- "We're excited to..."
- "Thank you for choosing SpotOn"
- "We're glad you're here" *(was used briefly, removed — too soft)*
- "Buckle up"
- "Buckled in" / "let's rock"
- "You put in the hard work"
- "Track performance, manage your team, stay connected with customers, and more"
- "From today through go-live, I'm your point of contact"
- "Things come up" *(when used as an excuse / filler)*
- "I'm one ring away for your first 30 days"
- Anything that ends with "and more"
- Anything using "the [Brand] family"

---

## 7. Layout & spacing rules

The visual side. The harness applies these via CSS — these notes are for cross-checking when generating new content:

- **Hero:** auto-height. `padding: 12px 48px 24px`. Title fills the hero proportionally.
- **Header:** `padding: 20px 48px 15px` — 5px tighter at the bottom to bring the title closer to the SpotOn wordmark + journey nav.
- **Body paragraphs:** 12px between lines.
- **Callouts (aside, items, when, helper, next):** 24px above and below. They're free-floating cards within the email body width (48px side margins on desktop, 24px on mobile).
- **CTA wrap:** 24px above and below. CTA itself is a single button, optional caption beneath.
- **Mobile:** 28px headline, 24px sides instead of 48, journey nav moved into the hero (above title) and shown as compressed left-aligned strip.

---

## 8. Quick start: writing a new email

1. **Identify the pattern.** Is this an invite, nudge, scheduled-success, day-of reminder, reschedule, or recap?
2. **Write the subject + preheader first.** They drive everything.
3. **Pick the mark word in the headline.** It should be the operative verb or noun, not a connector.
4. **Body: one or two sentences.** Lede greeting + the fact. Don't ramble.
5. **Add the right callout for the moment.** Stakes? Aside (amber). Prep list? Items (slate). Reply path? Helper (blue). What's next? Next (blue).
6. **CTA + caption** if action is required.
7. **Sign off** with the right team for the section.

When in doubt: cut by 30%. The redesign tightened nearly every email by deleting half of every body paragraph.

---

## 9. Reference: full sequence map

```
Signup
  ↓ Welcome to SpotOn (account created)
  ↓ Activate your SpotOn account (alt activation)

01–02   Welcome
        CEO letter, Welcome (what happens next)

03–08   Kickoff workflow
        Schedule, nudge, scheduled-success, reminder, reschedule, recap

09–13   Menu consult workflow (primary)
        Invite, scheduled-success, nudge, reminder, reschedule

14–18   Menu consult workflow (follow-up — optional)
        Invite, scheduled-success, nudge, reminder, reschedule

19–20   Menu approval / built
        Approve, built confirmation

21–25   Site readiness workflow
        Schedule, scheduled-success, nudge, reminder, reschedule

26      Wiring follow-up (only when wiring runs are needed)

27      Site inspection approved (success)

28      Hardware shipped

29–31   Install
        Meet your installer (intro), 3-day pre-install reminder, install day

32      You're live (go-live wrap)
```
