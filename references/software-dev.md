# Software dev checklist

For code that isn't a website: CLIs, scripts, APIs, services, bots, libraries, desktop apps, plus bug fixes and refactors. Defaults in brackets.

## New code

- **Interface.** CLI, library, HTTP API, background job, bot, desktop or mobile app.
- **Language and runtime.** An existing repo wins, then whatever the user already uses. [Scripts and automation: Python 3. Web services: TypeScript on Node, or Python with FastAPI.]
- **Inputs and outputs.** One concrete example of input and expected output is worth more than a paragraph of description. If they gave none, write one into the brief and mark it as assumed.
- **Where it runs.** Their laptop, a server, cron, serverless, CI; which OS. [Locally, started by hand, on the OS they mentioned.]
- **Integrations.** Which APIs, databases and files it touches. Credentials come from environment variables, never from the code. Prefer an official API to scraping where one exists.
- **Edge cases.** Empty input, bad input, network failure, very large input, name clashes, permissions.
- **Non-functional needs.** Speed, memory, scale: only when they matter for this job.
- **Destructive actions.** Anything that deletes, moves or overwrites files or data gets a dry-run mode or a confirmation, and a log of what it did.

## Mobile and desktop apps

- iOS, Android or both; native or cross-platform; app-store release or personal use; offline needs; sign-in and data sync. [Cross-platform with React Native and Expo; local storage first.]

## No-code and automation (Zapier, Make, n8n, Apple Shortcuts, Excel macros)

- The trigger, the steps, the apps involved and their accounts, how often it runs, what happens when a step fails. [The tool they already use; a log or notification on failure.]

## DevOps, IT and infrastructure

- The system and OS, cloud provider, current setup, what access exists, the change wanted, the downtime allowed, and a rollback plan. Commands that delete data or touch production get a dry run or a backup first.

## Bug fixes ("it's broken", "fix the login")

- What happens vs what should happen; the exact error or stack trace; steps to reproduce; when it started and what changed; where (local or production, browser, OS).
- Look at the code, the logs and the recent commits (`git log`) before asking. Ask only for what you can't see, such as production logs or the user's exact steps.
- Done when: the bug is reproduced failing before the fix and passing after, with a regression test if the project has tests.

## Refactors and "clean this up"

- What must not change (public API, behaviour, file formats); the goal (readability, speed, testability); which files are in bounds.
- Done when: behaviour is unchanged and the tests pass before and after.

## Done when, for new code (pick what fits)

- It runs on the example input and produces the expected output.
- The core logic has tests, and they pass.
- Lint and type checks are clean.
- Usage is written down (a README or `--help`).
