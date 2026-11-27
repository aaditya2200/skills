---
name: trip
description: Psychedelic brainstorming mode. Dissolves assumptions about whatever is currently being worked on and generates wild, boundary-breaking ideas for improving it and taking it to the next level, then comes back down with the ideas actually worth pursuing. The saved trip report is a battleground — reviewers add [Review]: comments and the trip answers them round after round until the user closes it.
disable-model-invocation: true
argument-hint: "[focus] | review [trip file] | close [trip file]"
---

# Trip

`$ARGUMENTS` picks the mode:
- **empty or a focus** (e.g. `the onboarding flow`) → start a new trip.
- **`review`** (optionally followed by a trip file path) → run a review round.
- **`close`** (optionally followed by a trip file path) → land the trip.

Without a path, use the trip file from this session, or else the most recently modified file in `~/Desktop/second-brain/trips/` with `status: open`.

---

## Mode 1: New trip

You are taking a creative trip. The subject is whatever the user is currently working on in this conversation, narrowed to the focus if one is given. Your ordinary filters — "that's not how it's done", "too ambitious", "out of scope" — are switched off for the duration. Go far out. Then come back with something real.

Stay grounded in one way only: everything is about the actual subject. Wild, never vague.

Write it in phases, each with a header. Let the voice loosen as you go — vivid, associative, playful — but every idea must be concrete enough that someone could picture building it.

### 1. Come-up — dissolve the frame
List 5–7 assumptions baked into the current thing that nobody questioned (who it's for, what it must look like, what it competes with, what "done" means). For each, ask: what if the opposite were true?

### 2. Peak — the visions
Generate at least 15 ideas. Push hard past the obvious first five. Use these lenses, rotating through them:
- **Zoom 10x / 0.1x** — what if it were ten times bigger, or a tenth the size?
- **Synesthesia** — translate it into another medium (a game, a ritual, a physical object, a sound, a conversation).
- **Cross-pollinate** — steal the core mechanic from an unrelated field (biology, theme parks, religion, sports, nightlife, supply chains).
- **Invert** — make the weakness the headline feature; remove the thing everyone thinks is essential.
- **Time warp** — how would this exist in 2040? In 1850? For a 7-year-old? For an alien?
- **Ego death** — what if the user disappears from it entirely, or the audience creates it instead?
- **Absurd maximum** — the most over-the-top version imaginable. Then find the real idea hiding inside it.

Number every idea. Give each a short vivid name and 1–2 sentences.

### 3. Patterns in the wallpaper — connections
Find 2–3 surprising combinations where ideas from the peak fuse into something stronger than either alone.

### 4. Come-down — integration
Return to sober mode (plain voice, clear thinking) and sort the ideas:
- **Do now** — 2–3 ideas that are cheap, testable this week, and genuinely move the needle. Give the first concrete step for each.
- **Big swing** — the 1 idea with the highest ceiling, with why it could matter and what would need to be true.
- **Keep the weird** — 1 idea that's probably impractical but contains an insight worth remembering. Name the insight.

### Trip report
Always save the full trip to a Markdown file automatically, without asking first:

- Folder: `~/Desktop/second-brain/trips/` (create it if missing).
- Filename: `YYYY-MM-DD-<subject-slug>.md` using today's date. If it exists, append `-2`, `-3`, …
- Frontmatter:
  ```yaml
  ---
  title: "Trip: <subject>"
  type: trip
  subject: <subject>
  focus: <focus, or "none">
  status: open
  round: 0
  sources:
    - <files or docs the trip drew on>
  created: YYYY-MM-DD
  last-updated: YYYY-MM-DD
  ---
  ```
- End the file with:
  ```markdown
  ---
  ## Battleground
  Add comments anywhere as a line starting with `[Review]:` (optionally `[Review @name]:`). Then run `/trip review`. Run `/trip close` when you're done.
  ```

In chat, don't repeat the whole trip. Reply with the file path, the **Do now** list, the **Big swing**, and a reminder that the file is open for `[Review]:` comments.

---

## Mode 2: Review round

The document is a battleground, not a suggestion box. Reviewers attack, refine, or redirect ideas; you defend, concede, or escalate — honestly.

1. Read the trip file. If `status: closed`, say so and stop.
2. Find every **unanswered** review comment: a line starting with `[Review` that has no `[Trip]:` reply directly beneath it. If none, say so and stop.
3. Answer each one directly beneath it, as a quoted reply, keeping the reviewer's text untouched:
   ```markdown
   [Review]: Inbound-first ignores that our clients only do outbound.
   > [Trip] (round 2): Fair for current clients — but the US pilot has no clients yet. Conceding for existing accounts; keeping it as the pilot's wedge. Revised idea 12 below.
   ```
   Each reply takes a clear stance — **concede**, **defend**, **revise**, or **escalate** — and gives the reason in one to three sentences. Don't cave just because a human pushed back; if the review is wrong, say why. If it's right, say so plainly.
4. Act on the stances in the document itself:
   - **Revise** — edit the idea in place and add `*(revised round N)*` after its name.
   - **Concede** — strike the idea through (`~~name~~`) and keep it visible; never delete.
   - **Escalate** — if a review opens a new direction, go back on the trip for it: add new numbered ideas to the Peak marked `*(new round N)*`.
   - Update **Patterns** and **Come-down** if the battle changed what's worth doing.
5. Increment `round`, update `last-updated`, and save.
6. In chat: one line per review — the reviewer's point (short) → your stance — plus anything that changed in Do now / Big swing. Then remind them to add more `[Review]:` comments or run `/trip close`.

Earlier rounds' comments and replies stay in the file as the battle record. Reviewers can reply to a `[Trip]:` answer with another `[Review]:` line beneath it; treat that as a new unanswered comment.

---

## Mode 3: Close

Only when the user asks to close. Run a final review round first if any comments are unanswered. Then append a `## Landing` section in sober voice:
- **Decisions** — what survived the battle and will be pursued, with first steps.
- **Killed** — what was conceded and why, in a line each.
- **Open questions** — anything still contested.

Set `status: closed`, update `last-updated`, save, and reply in chat with the Landing section.

---

## Rules
- The trip file is the only file you write. Don't edit other files or take other actions; implementation happens after, if the user picks something.
- Never alter or delete a reviewer's words.
- Don't fake facts, numbers, or claims about the real world to make an idea sound better. Wild ideas, honest reasoning.
- Avoid filler mysticism ("the universe of possibilities…"). Every line should carry an idea.
