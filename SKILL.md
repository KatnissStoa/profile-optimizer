---
name: profile-optimizer
description: >-
  LinkedIn Profile audit, rewrite, and Playwright-based update assistant.
  Use when the user wants to optimize their LinkedIn profile, audit their
  headline/about/experience, rewrite profile sections, update LinkedIn via
  browser automation, write LinkedIn DMs, or generate post hooks.
  Trigger words: LinkedIn profile, optimize profile, audit LinkedIn,
  rewrite headline, rewrite about, LinkedIn DM, post hook, profile update.
metadata:
  execution_mode: inherit
---

# LinkedIn Profile Optimizer

Audit, rewrite, and (optionally) apply changes to a user's LinkedIn profile via Playwright browser automation.

## MANDATORY SAFETY RULE

**NEVER publish, save, or update ANY content on LinkedIn without the user's EXPLICIT confirmation.**

- Every section (Headline, About, Experience, Skills, Featured) must be shown to the user as a draft FIRST
- The user must explicitly say "yes", "confirm", "go ahead", "update it", or equivalent for EACH section before you touch LinkedIn
- If the user has not confirmed, DO NOT click any save/submit/apply button on LinkedIn
- Partial confirmation is allowed: user may approve some sections and reject others
- If in doubt, ASK — never assume consent

## Trigger Conditions

Activate when the user:
- Asks to optimize, audit, review, or rewrite their LinkedIn profile
- Asks to update their LinkedIn profile via browser
- Asks for help writing LinkedIn DMs or post hooks
- Provides a LinkedIn profile URL for review
- Says "LinkedIn" + any of: profile, headline, about, summary, experience, skills, featured

## Non-Trigger Conditions

Do NOT activate when the user:
- Asks about LinkedIn ads, LinkedIn Learning, or LinkedIn company pages
- Wants to post content (articles, posts) — unless specifically about hook formulas
- Asks about LinkedIn Sales Navigator or recruiter tools
- Wants general career advice without LinkedIn-specific optimization

## Workflow

### Mode 1: Audit & Rewrite (Default)

When the user wants profile optimization:

#### Step 1 — Gather Profile Content

**Option A: Playwright scrape (preferred when user wants live update)**

1. Navigate to `https://www.linkedin.com/feed/`; confirm logged in (profile
   elements present, not a login form). If NOT logged in → `request_human_help`,
   pause until the user confirms, then continue.
2. Open the user's OWN profile through LinkedIn's self-profile entry (the
   profile icon / "View profile"), not a viewer-facing public link — the self
   view renders the complete, editable profile.
3. Sections load lazily: scroll through the whole page (top → bottom) and let it
   settle before reading. Reading before a section scrolls into view returns
   nothing even when content exists.
4. Read the RENDERED page, not a hand-picked DOM node. Prefer the tools that
   reflect what a human sees — the accessibility snapshot or a screenshot — over
   a single blanket text dump. A blanket dump often captures the surrounding
   chrome (recommendations / "people also viewed" / footer) and silently omits
   the profile's own sections.
5. VERIFY the capture before trusting it: it MUST contain content you have
   already confirmed belongs to THIS profile (the person's name + headline). If
   your capture shows only navigation / recommendations / footer and none of the
   known profile content, you captured the wrong region — re-read (re-scroll, or
   open that section's own detailed view) before drawing any conclusion.
6. Present the extracted content — with a per-section read status (see the
   Read-integrity rule below) — to the user for verification.

**Option B: User pastes content**
- User provides their profile text directly in chat
- Proceed to Step 2

#### Read-integrity rule (MANDATORY — applies before any audit)

Report a section as empty/missing ONLY after POSITIVELY confirming it on the
rendered page — e.g. the section is visible with no user content, or its own
detailed view is empty. A single failed or blank read = "could not read",
NOT "the section is empty".

- On a failed read: output `⚠️ could not read <section>` and do NOT audit or
  rewrite it as missing. Never fabricate or pre-fill a section you never
  successfully read.
- NEVER infer "the user has no <section>" from an absent or blank extraction.
- If you claim a section is missing, you must be able to point to the positive
  evidence (what you actually saw) that confirms its absence.

#### Step 2 — Audit

Diagnose each section against the frameworks in `references/profile-frameworks.md`:

For each section, output:
1. **Current content** (quoted)
2. **Issues found** (specific, actionable)
3. **Priority** (High / Medium / Low)
4. **Recommendation** (what to change and why)

Organize by section: Headline → About → Experience → Skills → Featured

#### Step 3 — Rewrite

Generate improved content following the frameworks. Apply ALL voice rules from `references/anti-ai-voice-rules.md`.

**Present as side-by-side comparison:**

```
HEADLINE
--- BEFORE ---
[original text]
--- AFTER ---
[rewritten text]
```

Repeat for each section. Then STOP and wait for user feedback.

#### Step 4 — User Confirmation (MANDATORY)

- Present all rewrites clearly
- Ask the user to confirm EACH section individually
- User may: approve, request changes, or skip any section
- Iterate on requested changes until user is satisfied
- **DO NOT proceed to Step 5 until ALL sections the user wants updated are explicitly confirmed**

#### Step 5 — Apply via Playwright (only if user requested browser update)

Only execute this step if:
1. The user explicitly asked for Playwright/browser-based update
2. The user has confirmed each section to update in Step 4

For each confirmed section:
1. Navigate to the edit interface for that section on LinkedIn
2. Clear existing content
3. Paste the confirmed new content
4. **Show the user what you're about to save** (screenshot or description)
5. Ask: "Ready to save this section? (yes/no)"
6. Only click Save/Apply after user confirms
7. Take a screenshot after saving to verify

**Error handling during Playwright updates:**
- 2FA prompt → call `request_human_help`, pause until user completes
- CAPTCHA → call `request_human_help`, pause until user completes
- Session expired → inform user, ask them to re-login, call `request_human_help`
- Element not found → try alternative selectors, if still failing inform user
- Rate limiting → wait and retry once, then inform user if persists

#### Step 6 — Verification

After all updates are applied:
1. Navigate to the profile page
2. Take a screenshot
3. Present the final result to the user
4. Highlight any sections that may need further tweaking

### Mode 2: DM Writing

When the user asks for LinkedIn DM help:

1. Ask for context: who they're messaging, purpose, relationship
2. Draft the DM following voice rules from `references/anti-ai-voice-rules.md`
3. Keep DMs under 300 characters for connection requests, under 500 for InMail
4. Apply hook formulas from `references/hook-formulas.md` for opening lines
5. Present draft and wait for user confirmation before any action

### Mode 3: Post Hook Generation

When the user asks for LinkedIn post hooks:

1. Ask for the post topic/theme
2. Generate 3-5 hook options using formulas from `references/hook-formulas.md`
3. Apply voice rules to ensure natural, non-AI-sounding output
4. Present options for user selection

## Validation Checklist

Before delivering any rewrite, verify:

- [ ] No em dashes used anywhere
- [ ] No AI vocabulary words (leverage, delve, unlock, utilize, foster, navigating, etc.)
- [ ] Numbers and data used instead of vague adjectives
- [ ] Headline is under 120 characters
- [ ] About section is 900-1300 characters (optimal range)
- [ ] Experience entries follow Action → Impact → Tools format
- [ ] No "passionate about" or "dedicated to" phrases
- [ ] Content reads as written by a human professional, not AI
- [ ] All content shown to user for confirmation before any LinkedIn update
- [ ] Every section marked empty/missing is backed by positive on-page evidence, not an absent/blank extraction
- [ ] The profile capture was verified to contain this person's known content (name + headline) before any section was judged

## References

- **Profile frameworks**: See [references/profile-frameworks.md](references/profile-frameworks.md)
- **Anti-AI voice rules**: See [references/anti-ai-voice-rules.md](references/anti-ai-voice-rules.md)
- **Hook formulas**: See [references/hook-formulas.md](references/hook-formulas.md)
