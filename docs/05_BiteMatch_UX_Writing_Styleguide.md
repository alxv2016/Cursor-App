# BiteMatch UX Writing Styleguide

**Version:** 1.0  
**Date:** 2026-03-20  
**Related:** [01_BiteMatch_PRD.md](./01_BiteMatch_PRD.md), [02_BiteMatch_Business_Process_Flow.md](./02_BiteMatch_Business_Process_Flow.md), [03_BiteMatch_Development_Plan.md](./03_BiteMatch_Development_Plan.md)

---

## 1. Purpose

This document defines how we write interface copy for BiteMatch: voice, tone, terminology, patterns, and quality bars. Use it when drafting or reviewing buttons, labels, errors, empty states, notifications, onboarding, and post-match actions.

**Goal:** Copy should help groups decide quickly, feel collaborative and low-stress, and work for screen readers and quick scanning on mobile.

---

## 2. Voice (Who we sound like)

Voice stays consistent across the product. BiteMatch is **helpful**, **direct**, and **lightly social**—like a friend keeping the group moving, not a corporate dashboard.

| Principle | What it means | Example |
|-----------|----------------|---------|
| **Momentum-first** | Prioritize clarity and next steps over explanation. | "Share link" not "You may now distribute your session invitation." |
| **Collaborative** | Emphasize the group, not the product mechanics. | "Everyone’s in" not "Session member count satisfied." |
| **Plain** | Everyday words; no jargon from engineering or ads. | "Couldn’t load restaurants" not "Fetch failure on venue graph." |
| **Respectful** | Never blame the user; errors are fixable. | "Check your connection and try again" not "Bad network." |

**Do**

- Use **you** and **your group** where it fits.
- Prefer **specific verbs** (Share, Join, Save, Pass, Like).
- Keep celebratory moments **short** when a match lands—excitement without noise.

**Don’t**

- Sarcasm, guilt, or FOMO to drive engagement.
- Restaurant or lifestyle clichés that don’t add clarity.
- Empty superlatives ("best," "amazing") in system messages.

---

## 3. Tone (How voice shifts by context)

Tone adapts; voice does not.

| Situation | Tone | Notes |
|-----------|------|--------|
| Routine actions (swipe, filter, share) | Efficient, neutral-positive | Minimal words; no tutorial voice unless first use. |
| First-time or empty states | Welcoming, instructive | One clear action; avoid stacked paragraphs. |
| Errors | Calm, specific, actionable | What failed → what to do; no error codes alone. |
| Match / success | Warm, brief | Match the moment; don’t over-celebrate small steps. |
| Destructive or irreversible (leave session, reset deck) | Serious, transparent | State consequences; make cancel easy. |
| Permissions (location, notifications) | Benefit-first | Why it helps, then the ask. |

---

## 4. Product terminology

Use these terms consistently in UI. Align with the Business Process Flow for internal models.

| Term | Use in UI | Avoid |
|------|-----------|--------|
| **Session** | The shared decision your group is in | "Room," "Lobby," "Room code" (unless code is literally named that in UI) |
| **Host** | Person who started the session and sets filters | "Owner," "Admin" (unless you later expose roles explicitly) |
| **Join** | Enter an existing session via link or code | "Connect," "Enter workspace" |
| **Participant** | Someone in the session (including host when messaging the group) | "Member" alone if ambiguous |
| **Match** | Group consensus on one restaurant per session rules | "Winner," "Result" as the primary noun |
| **Swipe** | Like / pass (and consideration if surfaced) | Direction-only jargon ("vector") without labels |
| **Filters** | Constraints on the deck (distance, price, cuisine, etc.) | "Query," "Parameters" |
| **Deck** | Ordered list of restaurant cards | Internal-only in user-facing copy unless tested with users |

**BiteMatch** is one word, **B** and **M** capitalized in product marketing; in UI titles you may use "BiteMatch" or omit the brand where context is obvious.

---

## 5. Mechanics and style rules

### 5.1 Capitalization

- **Sentence case** for titles, buttons, labels, and list items: *Start a session*, *Share link*.
- **Title case** only for proper nouns (BiteMatch, OpenTable, etc.).

### 5.2 Punctuation

- Prefer **no period** on single-sentence buttons and short labels.
- Use periods on **multi-sentence** body copy and full error explanations.
- **Ellipsis (…)** only when an action opens a further step or wait state (*Loading…* sparingly; prefer *Loading* + progress if available).
- One exclamation mark max per **celebration** surface (e.g., match); avoid in errors.

### 5.3 Numbers and units

- Use numerals for counts and limits users act on: *5 people*, *0.5 mi*, *$*, rating as shown in design system.
- Spell out *one* or *two* only when it reads more naturally in a full sentence (rare in UI).

### 5.4 Time and dates

- Prefer relative time when recent (*Updated just now*, *Active 2 min ago*); absolute dates for schedules if the product adds them.
- Be consistent with timezone: show local time; say so if you show another zone.

### 5.5 Contractions

- Use contractions in supportive copy (*you’re*, *don’t*, *can’t*) when it stays clear; avoid in legal or high-stakes confirmations if legal review says otherwise.

---

## 6. Patterns by element

### 6.1 Titles and headings

- **Noun phrases** or short tasks; orient, don’t sell.
- Examples: *Session filters*, *Invite your group*, *Your match*.

### 6.2 Buttons and links

- **Verb-first**, imperative, specific: *Save filters*, *Copy link*, *Open in maps*.
- Avoid *OK*, *Submit*, *Tap here*, *Click here*.
- Links describe the destination: *Read how matching works* not *Click here*.

### 6.3 Form labels and hints

- **Label** = what the field is (*Session code*).
- **Helper text** = constraint or why (*Letters and numbers, no spaces*).
- Don’t use placeholder as the only label; placeholders may show format examples (*AB12CD*).

### 6.4 Errors

**Structure:** [What failed]. [Optional: brief reason]. [What to do].

- Inline validation: tie to the field (*Enter a 6-character code*).
- System/network: no raw codes alone; pair with human explanation if code is shown for support.

**Avoid:** *Invalid input*, *Something went wrong* with no next step, blaming (*You entered wrong data*).

### 6.5 Success and confirmations

- Success: past tense, specific (*Link copied*, *Filters saved*).
- Destructive confirm: consequence + undo path (*Leave session? You’ll need a new link to rejoin.*).

### 6.6 Empty and waiting states

- State **why it’s empty** + **one primary action**.
- Example: *No one else has joined yet. Share your link to start swiping.*

### 6.7 Notifications

- **Title:** what happened or what’s needed.
- **Body:** one line of context; action if required.

---

## 7. BiteMatch scenario examples

Use these as alignment samples; adjust to final visual layout.

| Scenario | Preferred direction |
|----------|---------------------|
| Start flow | *Start a session* / *Join with code* |
| Share | *Share link*, *Copy link*, *Link copied* |
| Join error | *We couldn’t find that session. Check the code or ask your host for a new link.* |
| Host-only filter | *Only the host can change filters.* |
| Deck reset after filter change | *Filters updated. Everyone’s deck was refreshed so the group stays fair.* |
| Waiting for swipes | *Waiting on others. You’re all set for now.* |
| Match | *It’s a match!* + restaurant name; actions: *Directions*, *Menu*, *Book* (per integration) |
| No restaurants in filters | *No spots match these filters. Try widening distance or price.* |

---

## 8. Accessibility and inclusive language

- Every **interactive control** has an accessible name that makes sense out of context (*Share session link*, not *Share icon*).
- **Don’t rely on color alone** for errors; include text (*Error:* or inline message).
- Aim for **short sentences** in errors and instructions; break long guidance into lines or bullets.
- **Avoid idioms** and culture-specific jokes in global-facing copy.
- Use gender-neutral language (*they* for unknown hosts/participants in support docs).

**Targets (practical)**

- Prefer **~8–14 words** per sentence** in critical paths when possible.
- Prefer **7th–8th grade** reading level for general flows; up to **10th** for filter detail if needed, with plain labels.

---

## 9. Length benchmarks (mobile-first)

| Element | Target |
|---------|--------|
| Primary button | ~2–4 words; ≤6 words |
| Sheet / screen title | ~3–6 words; ~≤40 characters when possible |
| Error (with fix) | ~12–18 words total |
| Toast / banner | Title ~35–45 characters; body one short line |

If localization is planned, leave **extra space** (~30% line length) where mocks allow.

---

## 10. Review checklist

Before shipping copy, confirm:

1. **Purposeful** — Does it help the user finish the task?
2. **Concise** — Can you remove a word without losing meaning?
3. **Conversational** — Would you say this aloud to a friend?
4. **Clear** — Is the next step obvious? Terminology consistent with §4?
5. **Accessible** — Works without color-only cues; control names stand alone?
6. **Tone** — Matches §3 for this moment (error vs. celebration)?

---

## 11. Ownership and changes

- Propose substantive voice changes in PR with **before/after** examples.
- When flows in [02_BiteMatch_Business_Process_Flow.md](./02_BiteMatch_Business_Process_Flow.md) change, update §7 examples and §4 terms in the same PR when user-visible names shift.

---

*End of document*
