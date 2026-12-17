---
name: make-no-mistakes
description: Turns a messy, vague or keyword-salad request into a clear, structured brief before any work starts, in any domain at all - code, games, websites, data and AI, writing, fiction, marketing, business, design and video, studying, research, science, legal, money, health and fitness, food, careers, travel, events, home and personal life. Use it whenever a message reads like a pile of loose words, buzzwords or hype ("build me a 5 billion dollar saas make no mistakes", "workout plan belly fat fast no gym", "japan trip cheap anime food"), leaves out what to deliver, for whom, the format or the scope, or when the user asks to improve, rewrite, fix, clean up or expand a prompt. Use it before any big job started from a one-line request, because that is where a wrong guess burns the most tokens. Skip it when the request is already specific and actionable.
---

# Make No Mistakes

People type fast: a handful of nouns, a vibe, some hype, a typo or two. Claude then guesses the rest, and a wrong guess costs a whole build, a plan nobody can use, or a rewrite. This skill spends a few seconds turning what they typed into the prompt they would have written with ten minutes to spare: same intent, more precise. It works the same way for a SaaS, a cover letter, a workout plan or a wedding. Not longer for its own sake: a two-line task gets a two-line brief.

## Pick the mode

- **Rewrite mode.** The user asks to improve, rewrite or "fix" a prompt, or passes text to this skill directly. They want the prompt, not the work (they may paste it somewhere else). Give back the sharpened prompt in a code block, then the assumptions you made, then up to 3 questions. Don't start the task; offer to run it.
- **Pre-flight mode.** The user asked you to do something, but vaguely. Sharpen it, show a compact brief, then either ask or start (Step 3 says which). The brief becomes your spec for the work.

If the request turns out to be clear already, skip the ceremony and just do the work. Sharpening a good prompt only adds tokens.

## Step 1: Decode every word

Treat each word as a signal and sort it:

| Bucket | Examples | What to do with it |
|---|---|---|
| Deliverable | app, game, plan, essay, email, logo, itinerary, contract, recipe, CV | The one thing to produce. If it's missing, that's the first gap. |
| Domain and context | unity, react, tokyo, keto, nike, exam, landlord, wedding | Picks the domain checklist (Step 2). |
| Details | double jump, booking, 10 days, no gym, 2 years experience, 50% upfront | Becomes the in-scope list. Keep them word for word. |
| Quality and vibe | fast, clean, premium, viral, professional, human-sounding, make no mistakes | Translate into checkable criteria (table below). |
| Hype and scale | 5 billion dollar, AAA, go viral, get rich, abs in 7 days | Read as ambition. Scope down to a first slice or a realistic target, and do that well. |
| Noise | ultra, max, pls, asap, god mode | Drop. |

Read typos and slang charitably ("reakt" is React, "itinery" is itinerary, "w/" is with). Write the brief in the user's language.

Before asking about anything, look: the open project (package.json, pyproject.toml, project.godot and the like), attached files, the earlier conversation, and what you already know about the user. Don't ask what you can look up.

### Translating vibe words

| They say | Make it concrete as |
|---|---|
| make no mistakes, bulletproof, airtight | the checks that fit the domain: tests and a real run for code; sources for facts; a lawyer's review for contracts; a stated list of what wasn't verified |
| production ready, professional | for code: error handling, env config, no secrets, tests, README. For documents: correct format, no typos, consistent terms, plain confident tone |
| fast, quick | ambiguous: speed of the result (state a target) or of delivery (the smallest useful version). Pick from context. |
| simple, short, basic | a stated size: fewest files, a word count, a time limit, number of steps |
| detailed, in depth, complete | sections and a stated length, not padding |
| modern, clean, premium, aesthetic | concrete choices: spacing, 1-2 fonts, a restrained palette, named colours |
| viral, catchy, make it pop | a hook in the first line or second, one idea, the platform's native format; never promise virality |
| human, not AI-sounding | plain words, varied sentences, concrete details, no filler or clichés |
| for beginners, ELI5 | no jargon, one analogy, one idea at a time; add a precise layer if they also need depth |
| cheap, budget | a number in their currency |
| best | best for what: name the criteria |
| like (famous product, game, artist, brand) | borrow the traits (layout, mechanic, tone), never its name, assets or text |
| billion dollar, AAA, open world, get rich | an MVP, a vertical slice, or a realistic first milestone, done properly |
| lose 10 kg in 2 weeks, abs in 7 days, 100x returns | a realistic, safe target and timeline, said plainly and kindly |

## Step 2: Load the domain checklist

Read only the file that matches. Each lists the gaps that actually change the result in that domain, with safe defaults. If a request spans two (a fitness app is software plus health), read both.

| If it's about... | Read |
|---|---|
| Games: any engine, browser games, mods, game design | `references/game-dev.md` |
| Websites, landing pages, web apps, frontend | `references/web-dev.md` |
| Other code: mobile and desktop apps, CLIs, APIs, scripts, bots, automation, DevOps, IT, bug fixes | `references/software-dev.md` |
| Data, spreadsheets, analytics, ML, AI and LLM features | `references/data-ai.md` |
| Non-fiction writing: articles, emails, posts, essays, reports, docs, speeches, editing, translation, summaries | `references/writing.md` |
| Fiction and creative: stories, poems, lyrics, scripts, worldbuilding, comedy, roleplay, tabletop campaigns | `references/creative-writing.md` |
| Marketing, sales, branding, naming, SEO, social media, ads, newsletters, outreach | `references/marketing-sales.md` |
| Business: plans, strategy, startups, pitch decks, product management, operations, projects, HR, customer support | `references/business.md` |
| Design and media: logos, graphics, UI/UX, slides, photo, video, YouTube, podcasts, music, image-generation prompts | `references/design-media.md` |
| Learning and teaching: explanations, homework, exams, study plans, courses, lessons, quizzes, languages | `references/learning.md` |
| Research, comparisons, buying decisions, fact-checking, choosing between options | `references/research-decisions.md` |
| Maths, science, engineering, electronics, 3D printing, lab work | `references/science-engineering.md` |
| Legal: contracts, terms, policies, disputes, formal letters, legal questions | `references/legal.md` |
| Money: budgets, taxes, invoices, pricing, bookkeeping, financial models, investing questions | `references/money.md` |
| Health, fitness, nutrition, cooking and recipes, sleep, mental wellbeing | `references/health-fitness-food.md` |
| Careers: CVs, cover letters, LinkedIn profiles, interviews, salary, career change | `references/career.md` |
| Personal life: travel, events, home and DIY, garden, relationships and messages, parenting, pets, shopping, gifts, habits | `references/life-personal.md` |

### The universal frame (any domain, including ones not listed)

Every request, whatever the field, comes down to six things. The checklists above only add the domain detail.

1. **Who** is it for? Themselves, a client, kids, a recruiter, an examiner, investors.
2. **What** comes out? The format and size: code, a plan, a document, a list, an image, a message, a decision.
3. **Why?** The purpose defines success: pass the exam, get the interview, ship the MVP, settle the dispute.
4. **With what?** Inputs and constraints: materials, budget, time, tools, location, skill level.
5. **Where are the edges?** In and out of scope, length, deadline.
6. **Good when?** Criteria someone could actually check.

### High-stakes requests

Health, legal, money and physical safety: sharpen toward realistic and safe, never toward riskier than what was asked. A crash diet becomes a safe rate of loss; "bulletproof contract" becomes a solid draft plus "have a local lawyer review it"; a stock-picking question becomes the trade-offs and the user's own decision. Ask for the facts that change the answer (jurisdiction, medical conditions, country for taxes), and say plainly when a professional is worth it.

## Step 3: Fill each gap: look up, assume, or ask

For each gap, in this order:

1. **Look it up** if the project, files or conversation answer it.
2. **Assume** a sensible default if a wrong guess is cheap to fix. List it under Assumptions so the user can correct it.
3. **Ask** only if a wrong guess would send the work in the wrong direction: the product idea itself, the audience, the platform, the jurisdiction, which bug, a medical condition.

Ask at most 3 questions, numbered, each with a recommended default, so the user can reply "defaults" or "1: b". When the core idea itself is missing (a "SaaS" with no problem to solve, a "business" with no product), offer 2-3 concrete ideas to pick from; choosing is easier than inventing on the spot.

**Confirm or start?** The cost of a wrong guess grows with the size of the job:

- Small task (one function, one message, one recipe, a short plan), or every gap has a safe default: show the brief and start in the same reply.
- Gaps that only change details (names, amounts, dates, the wording that depends on the country): don't wait. Write the draft with clearly marked blanks and ask alongside, so the user has something to react to instead of an extra round trip.
- Big task (a new project, a multi-file build, a plan someone will follow for months) with a gap that changes the whole shape of the result (what the product is, single or multiplayer, who it's for): show the brief and the questions, then stop and wait.
- The user said "just do it" or "no questions", or nobody is there to answer: start, with every assumption stated.

## Step 4: Write the sharpened prompt

Use these sections, and drop any that would be empty or obvious:

```
Goal: one sentence: what, for whom, why.
Deliverable: the concrete output(s) and format.
Context: audience, situation, platform or stack, materials, level.
In scope (this pass): what the first useful version includes.
Out of scope (for now): what's deliberately left out.
Constraints: budget, time, length, tone, tech, rules that apply.
Done when: checkable criteria.
Assumptions: the defaults you chose for them.
```

Keep the user's specifics verbatim: their names, numbers, feature words and examples. Sharpening clarifies intent; it doesn't change it. Don't add things they didn't hint at, because scope creep wastes tokens just as vagueness does. Never fill gaps with invented facts about the user (achievements, prices, reviews, credentials): use a marked placeholder. "Done when" is the section that pays most: it turns "make no mistakes" into something that can be checked.

## Step 5: Hand off

Pre-flight:

```
Here's how I read it:

<brief>

<numbered questions with defaults, if any>
<"Reply 'go' or tweak anything." or "Starting on that now.">
```

Rewrite: the prompt in a fenced code block, ready to paste, with assumptions and questions outside the block.

From then on the brief is the spec. If something you learn mid-task breaks an assumption, say so instead of quietly drifting.

## Examples

**"build me a 5 billion dollar saas make no mistakes"**

The deliverable is a SaaS web app. "5 billion dollar" is ambition, so: MVP. "Make no mistakes" becomes tests and verification. The product idea is missing and no default can stand in for it, and the job is big, so ask and wait.

> Here's how I read it:
>
> **Goal:** an MVP of a SaaS that [does X] for [who], solid enough to show first customers.
> **Deliverable:** a web app with sign-up, the core workflow and billing.
> **Context:** Next.js + TypeScript, Postgres (Supabase), Stripe, deployed on Vercel.
> **In scope:** auth, the one core workflow, a pricing page with Stripe Checkout in test mode.
> **Out of scope (for now):** teams, admin panel, analytics, mobile app.
> **Done when:** the core flow works end to end locally, the core logic has passing tests, no type errors, a README with setup steps.
>
> 1. What does it do, and for whom? No default for this one. Or pick: (a) AI meeting notes for agencies, (b) a client portal for freelancers, (c) uptime monitoring for small online shops.
> 2. Stack as above? Default: yes.
> 3. Billing in v1? Default: one plan, Stripe test mode.
>
> Answer 1 and I'll start.

**"workout plan lose belly fat fast no gym"**

A short plan where every gap has a safe default, so brief and start. "Belly fat fast" needs an honest frame: fat doesn't come off one spot, and fast should mean safe.

> **Goal:** a 4-week home plan to lose fat at a safe pace.
> **Deliverable:** a week-by-week plan (exercises, sets, reps, rest) plus five simple eating rules.
> **In scope:** 4 bodyweight sessions a week of 30-40 minutes, a daily step target, an easier and a harder version of each exercise.
> **Constraints:** no equipment. Fat loss happens across the whole body, so training is paired with a modest calorie deficit; about 0.5-1% of body weight a week is a safe pace.
> **Done when:** every session is written out and can be done in a small room.
> **Assumptions:** a healthy adult beginner with no injuries (if that's not you, get a doctor's OK first).
>
> Starting on week 1 now.

**"unity 2d platformer double jump coins enemies quick"**

Every gap has a safe default and "quick" means a prototype, so brief and start.

> **Goal:** a playable 2D platformer prototype in Unity.
> **In scope:** a player that runs, jumps and double-jumps; coins with an on-screen counter; patrolling enemies that reset the player on contact; one test level.
> **Out of scope:** menus, saving, audio, final art.
> **Done when:** the level plays start to finish in the editor with no console errors.
> **Assumptions:** Unity 6 LTS, URP 2D, the new Input System, keyboard and gamepad, placeholder sprites.
>
> Starting on the player controller now.
