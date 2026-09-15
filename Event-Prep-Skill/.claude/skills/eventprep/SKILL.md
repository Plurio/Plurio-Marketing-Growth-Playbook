---
name: eventprep
description: Event prep one-pager as HTML gist with gistpreview link. Use when user asks for event prep, ивентпреп, meeting prep, cheat sheet before a call/podcast/talk.
---

# eventprep

## Output format

1. **HTML one-pager** (`index.html`) — mobile-friendly, skim-first (sticky stage nav, banner per stage, `.skim` rows, collapsible sections).
2. **Language:** English by default for all prep content unless user asks otherwise.
3. **Publish** to GitHub gist on **`ivanvenberg`** (never `venbergelly`).
4. **Give user the preview link first:** `https://gistpreview.github.io/?{gist_id}`
5. Only facts from user brief + verified public research. Do not invent.

Before publish: `gh auth status` → switch to `ivanvenberg` if needed.

## Required structure — 4 stages

| Stage | Banner | Contents |
|-------|--------|----------|
| **① Before** | Before the call | Logistics, application/context (one block), about the event, **publisher/org explained**, **who is the host/contact** (background only) |
| **② Start** | Start of the call | **Small talk only here** — full sentences, assume speaker does not know the person |
| **③ Middle** | Middle of the call | Minimal agenda — topic/angle alignment, questions to ask. Do not repeat application copy |
| **④ End** | End of the call | Next steps, scheduling, assets needed |

No checklists unless user explicitly asks.

## Explain every unfamiliar name

On first mention, explain **companies, conferences, products, acronyms** in plain English:

- What the entity is (one line)
- Why it matters for this call
- Link if public

Bad: `panel at Iterable Activate`
Good: **Iterable** = enterprise email/lifecycle marketing platform. **Activate** = Iterable's annual marketing conference in Los Angeles. She spoke on a panel about [topic].

Never use opaque pill chips like "🤖 Activate panel" without context.

## Block: Who is [person] (Stage ① only)

Background for someone who **does not know them**:

- Role, org, location
- Career in plain English (no vague labels like "Было" / "Background" without content)
- Recent public activity — **explained**, not name-dropped
- LinkedIn link last, not as the whole section

**Small talk does NOT go here.** Stage ① = facts. Stage ② = what to actually say.

## Small talk (Stage ② only)

Write as **ready-to-say sentences** with context:

- Why this opener works
- Dates when relevant (e.g. "episode published June 2, 2026" — not "just launched" unless verified)
- 2–4 openers max, prioritized — not a laundry list of LinkedIn trivia

Assume the speaker has never met the person.

## Skim layout

- `.skim` + `.row` (label | value) for dense facts
- Metrics in 3-column grid when numbers exist
- Application + communication history → **one block**
- Stage ③ stays short — if it repeats Stage ①, cut it

## Publish

```bash
gh auth switch --user ivanvenberg
gh gist edit {gist_id} -a index.html index.html
# or create:
gh gist create --public index.html --desc "Event prep — {name}"
```

Verify: API + gist page + gistpreview return 200.
