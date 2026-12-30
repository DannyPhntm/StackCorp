# CLAUDE.md — Agency Operating System

This repo is the operating system for **StackCorp** ([stackcorp.org](https://stackcorp.org)), Daniyal and Affan's agency for websites, AI audits and consultancy, automations, internal tools and support. It holds two things:

- **The agency's working docs**: the `.md` files at the root, `docs/`, `projects/`, `templates/` and `reference/`. Markdown is the source of truth, so when knowledge changes, update the relevant file.
- **The live stackcorp.org site**: `src/` (React and Vite), `api/` (Vercel functions) and `public/`.

**Malir Cantt Bazaar** is StackCorp's first live product and case study: a verified local marketplace for Malir Cantt residents and businesses. Its app lives in a separate repo. Only reference notes are here, in `reference/malir-cantt-bazaar/`.

## How to work here

For meaningful work, follow Spec → Build → Verify:

- **Start** by reading the files the task touches, plus `SECURITY.md`. Say in a sentence or two what you'll do and how you'll check it, then begin.
- **Ask** when an open question about product, business, design, pricing, security or workflow would change the outcome. Settle smaller things yourself and mention the choice.
- **Spec** significant builds before writing code, and confirm the spec with Daniyal. Cover the goal, who it affects, what's out of scope, security and privacy, edge cases, rollout and how it will be verified, as far as each applies.
- **Skills**: `SKILLS.md` says which skill suits which job. Most tasks need none and few need more than one. If a task keeps recurring, suggest a skill for it; update `SKILLS.md` only after approval.
- **Subagents** are worth it when a large build, audit or launch would gain from an independent second view. Otherwise work inline.

## Approval and safety

`SECURITY.md` applies in full to every agency, client and internal project. These come up most:

- Never put secrets, client credentials or `.env` files in this repo or its docs, and never expose them anywhere else.
- Work on a branch and open a pull request. Don't merge, or push to `main`, unless Daniyal explicitly says so.
- Don't touch production data without explicit approval.
- Ask before rewriting a whole file. Targeted edits keep work that's easy to lose.
- Business verification documents are never public.

## Verifying

Check the thing that changed, and report what you ran, what passed, and what failed or couldn't be checked.

- **Site**: `npm run build`, then look at the affected pages in a browser at 375, 390, 430 and 1440 px, checking for horizontal overflow and console errors. There is no lint or test script. Confirm the contact form and live Malir Cantt Bazaar stats still work if you were near them.
- **Backend**: run the project's checks and exercise the API itself.
- **Database**: validate the schema and check the migration.
- **Security**: prove the protection applies, for example by trying the request it should block.
- **Docs**: check that links and referenced files exist and aren't blank.

## Website

Before website work, read `docs/STACKCORP_WEBSITE_JOURNAL.md` and `docs/STACKCORP_DESIGN_LESSONS.md`. They record the design bar, the traps that already cost time and what must not break. Their account of the current state dates from July 2026, so trust the code where they differ (the fonts, for instance, are now Recia, Supreme and Satoshi).

## Gotchas

- The backend is the source of truth for approvals and roles. A frontend approval state proves nothing.
- Show the specific error when there is one, never a generic "Validation failed".
- If commits were pushed after a pull request merged, that later work isn't merged. Check before saying it is.
- Malir Cantt Bazaar is in beta and deliberately simple. Don't add features that work against that, and don't overbuild elsewhere either.
- Never invent clients, numbers, testimonials or company registration.

## Writing for Daniyal

Anything written for Daniyal, on LinkedIn or anywhere else, should sound like Daniyal and carry Daniyal's own ideas. Work from what Daniyal has said, built or believes, and from how they edit your drafts, which is the best guide to their voice. If the idea behind a piece isn't clear, ask what they think, or offer a few angles to react to.

There's no template or fixed set of rules. Let the idea decide the shape and length, and feel free to suggest new ideas and unexpected angles. Offer those as suggestions: don't put opinions, stories or results in Daniyal's name that didn't come from them.

`docs/brand-guidelines.md` describes the agency's tone, for StackCorp copy. A compressed chat style, such as caveman mode, is for chat and never for this writing.

## What to automate for clients

- Automate work that follows clear rules and gives about 80% good output repeatedly.
- Where taste, judgment or strategy matters, let AI assist and keep a person reviewing.
- Keep human approval for anything high-risk, client-facing, legal or security-related, anything involving money, data or privacy, and anything that could damage a reputation.

## End-of-Session Rule

When a session changed something, finish by reporting the files changed, what was added or updated, what still needs work, and suggested next steps.
