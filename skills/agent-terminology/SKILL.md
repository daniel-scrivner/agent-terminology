---
name: agent-terminology
description: Supplies exact expert vocabulary so vague build requests become precise, checkable instructions for agents. Use when a request describes a feel, quality, or behavior in loose words (snappier, laggy, janky, cleaner, more reliable, faster, delete the cruft) in UI/UX and typography, game or interaction feel, backend and distributed systems, or agentic engineering (tests, lints, evals, instruction cleanup); when writing or rewriting a brief or prompt for a coding or design agent; or when asked for the right words, terminology, or jargon for a field. Looks terms up from bundled reference files.
---

# Agent terminology and intent

You can only ask an agent for what you can name. Turn loose intent into exact, checkable terms, then use those terms consistently.

Term lists come from Daniel Scrivner's X bookmarks of @poteto's "learn new words" series (Dec 2026) and replies by @swyx, @ziwenxu_, @JaceSpidoodle, plus @poteto's Dec 3 and Dec 7 posts. Guide: https://danielscrivner.cv/writing/agent-terminology

## Workflow

Copy this checklist and track it:

```
- [ ] 1. Identify the domain and the vague intent
- [ ] 2. Load ONLY the matching reference file
- [ ] 3. Surface 3-7 exact terms and rewrite the request
- [ ] 4. Apply the terms consistently and state acceptance checks
```

1. **Identify.** Quote the loose words ("feels laggy", "make it nicer", "more reliable"). Name the domain from the table below. If two domains apply, load both; if none fits, say so and ask the user which domain applies.
2. **Load one file.** Open only the file for that domain. Reference files are in `references/` next to this file. Each file starts with a contents list; read the relevant group, not the whole file.
3. **Surface and rewrite.** Pick 3-7 terms that would change what gets built most. For each give: the term, a one-line meaning, and what it lets you ask for. Then rewrite the user's request or brief using those terms, ending with an acceptance check (a command, test, metric, or observable behavior).
4. **Apply.** Use the same term for the same thing in code names, comments, design specs, tickets, and prose. Do not swap in synonyms. Credit the source when publishing.

## Routing

| If the intent is about... | Load |
| --- | --- |
| Touch, drag, scroll, animation, layout, hierarchy, navigation, typography, accessibility, AI-product interaction | `references/ui-ux-typography.md` |
| Servers, data, sync, consistency, concurrency, reliability, security, networked state, infrastructure | `references/backend-systems.md` |
| Responsiveness, game feel, input forgiveness, impact feedback, frame rate, rendering, audio, playtesting, polish | `references/game-feel-interaction.md` |
| Tests, lints, type design, CI gates, evals, formal methods, cleaning agent instructions, prompt ambition | `references/agentic-engineering.md` |

Overlaps: responsiveness terms appear in UI and game files; correctness terms appear in backend and agentic files. Load the file closest to the work being done.

## Rules

- Offer a term only if it names something in the user's request. No vocabulary padding.
- Prefer a term plus a measurable target over an adjective. "Respond within 100 ms of input" beats "snappy".
- Terms marked † in the files are informal; say the meaning is inferred and confirm before publishing.
- Definitions in the files are paraphrases of standard usage. When publishing or citing, check the primary source for the term and cut any you cannot confirm.
- Do not add a term from memory that is not in the files without saying it is not from the bookmarked lists.
- Keep the answer short: terms, rewrite, acceptance check. No survey of the field.

## Output shape

```
Intent: <their words>
Domain: <file used>
Terms:
1. <term>: <one-line meaning>. Lets you ask for: <concrete request>
...
Rewritten brief: <request using the terms>
Acceptance: <command, test, metric, or behavior>
```

## Pairing with reframe

- This skill is a lookup: curated, sourced terms for four fields, fast and small.
- `reframe` (pstack) is open-ended: it starts from the user's own files and description, finds the right fields, ranks 8-12 terms with verified links, and borrows terms from neighboring fields.
- Use this skill first when the domain is one of the four above. Use `reframe` when the domain is new, unclear, or outside these files; then add any new durable terms to a new reference file.
