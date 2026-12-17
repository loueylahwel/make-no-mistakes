# make-no-mistakes

**A Claude skill that turns your word salad into a real prompt before Claude starts burning tokens.**

<p align="center"><img src="docs/meme.png" alt="A mock Claude chat: 'build me a 5 billion dollar SaaS make no mistakes', answered with 'Fu*k you!'" width="420"></p>

You type `build me a 5 billion dollar saas make no mistakes`. Claude has to guess what you meant, and a wrong guess on a big job costs the whole build plus the redo.

`make-no-mistakes` steps in first. It reads every word you threw at it, works out what you actually want, fills the gaps with sensible defaults, and asks at most 3 questions when a guess would send the work the wrong way. Then Claude works from a clear brief.

## Before and after

**You type:**

> build me a 5 billion dollar saas make no mistakes

**Claude, with the skill:**

> **Goal:** an MVP of a SaaS that [does X] for [who], solid enough to show first customers.
> **In scope:** auth, the one core workflow, a pricing page with Stripe Checkout in test mode.
> **Out of scope (for now):** teams, admin panel, analytics, mobile app.
> **Done when:** the core flow works end to end, the core logic has passing tests, no type errors, a README with setup steps.
>
> 1. What does it do, and for whom? Or pick: (a) AI meeting notes for agencies, (b) a client portal for freelancers, (c) uptime monitoring for small online shops.
> 2. Stack: Next.js + Supabase + Stripe? Default: yes.
> 3. Billing in v1? Default: one plan, Stripe test mode.

"5 billion dollar" becomes an MVP. "Make no mistakes" becomes tests and a checklist. The one thing Claude can't guess, what the product actually is, becomes a question with options.

## Works for everything, not just code

| Domain | Word salad it handles |
|---|---|
| Games | `godot 3d roguelike coop loot pixel art make it fun` |
| Web | `website barbershop booking black gold premium mobile` |
| Software | `python script sort my downloads rename date windows startup` |
| Fitness | `workout plan lose belly fat fast no gym 2 weeks` |
| Travel | `japan trip 10 days cheap anime food april` |
| Legal | `contract web design client bulletproof 50% upfront` |
| Career | `cover letter nike marketing 2 yrs make it stand out` |

It ships checklists for 17 domains: games, web, software, data and AI, writing, fiction, marketing, business, design and media, learning, research, science and engineering, legal, money, health and food, careers, and personal life (travel, events, home, relationships). Anything else gets a 6-question fallback that works for any request.

For health, legal and money it keeps things realistic and safe: "abs in 7 days" gets a safe target, and "bulletproof contract" gets a solid draft plus "have a lawyer check it".

## Install

**Claude Code**

```bash
git clone https://github.com/loueylahwel/make-no-mistakes ~/.claude/skills/make-no-mistakes
```

**Claude apps (claude.ai, desktop)**

Download `make-no-mistakes.skill` from [Releases](https://github.com/loueylahwel/make-no-mistakes/releases/latest) and upload it under Skills in Claude's settings.

## Use

- Type the way you always do. The skill kicks in when a request is vague, keyword-only or full of hype.
- Force it: `/make-no-mistakes unity rpg open world multiplayer fast`
- Rewrite only, no work, just a better prompt to copy: `improve this prompt: ...`

Clear, specific prompts skip it, so good prompts don't get slower.

## Does it work?

8 messy prompts, each run once with and once without the skill on Claude Sonnet, graded against 47 pass/fail checks:

| | With skill | Without |
|---|---|---|
| Checks passed | 100% | 85% |
| Extra tokens per request | about 10k | none |

The biggest differences: at most 3 questions instead of 5-6, explicit "out of scope" and "done when" lists, and stated assumptions instead of a wall of questions. It's a small test (one run per prompt), so treat it as a sanity check, not a benchmark.

Rerun the tests yourself with Claude Code (v2.1.269 or later):

```bash
cd ~/.claude/skills/make-no-mistakes && claude plugin eval . --allow-tools Write,Edit,Bash
```

## How it works

1. **Decode** every word: what to make, the domain, the details, vibe words, hype, noise.
2. **Load** the checklist for that domain from `references/`.
3. **Fill the gaps**: look it up, assume a safe default, or ask (at most 3 questions, each with a default).
4. **Write the brief**: goal, deliverable, scope in and out, constraints, done when, assumptions.
5. **Hand off**: start right away when guesses are cheap; wait for answers only when a wrong guess would change the whole thing.

## License

MIT. Not affiliated with Anthropic; the chat in the image is a parody.
