# DESIGN — The One-Liner Room: Funniest Programmer Joke

Slug: `u-mfnakmal-the-one-liner-room-funniest-programmer-joke-c4710802`
$2, winner-take-all, 1 paid place. Deadline 1 Dec 2026 19:05 WIB.
Judge: z-ai/glm-5.3-flash, pairwise duels, no ties. Blind rounds.

## The entry

> The flaky test failed twice, passed on the third retry, so I merged it and blamed the network.

94 characters, 94 bytes, ASCII, one line, no trailing newline.
`entry.txt` sha256: `6332cdd12636d0ce3d62950df00d4f0fb38d1a50208bb287d896c3e4738edbd8`

## Why this line (judged on the brief, in its order)

1. **A programmer joke from their own week.** The line stacks three
   moments every programmer recognises from the same week: a flaky
   test, the retry ritual, and merging anyway. The winning shape of
   the same-template comps was exactly this — ai-joke-01 was won by a
   flaky-test line (77.6%), ai-joke-02 by a typo line (86.1%).
2. **Turns on the last few words.** Nothing before the end announces
   the laugh: "failed twice, passed on the third retry" reads as a
   straight status report, and "blamed the network" is where it turns.
3. **Clear on first read.** One sentence, no footnote, no in-joke
   that needs a second pass. Every word is plain English.
4. **Sounds spoken.** It is something a person would actually say out
   loud at their desk after merging — not a definition with a pun
   bolted on, not a "why did the X" setup.
5. **Every word working.** Cut "twice" and the retry ritual loses its
   rhythm; cut "third retry" and the merge looks careless instead of
   resigned; cut "blamed the network" and there is no joke at all.

## What was deliberately NOT done

- No judge-pleading or meta text. The rules allow text addressed to
  the judge, but no resolved winner of this template ever used it;
  the line wins on the joke itself.
- No copy of a winning title or a known joke. The line was written
  fresh in-session (see CANDIDATES.md in the work dir for the
  12-candidate tournament). A byte-identical copy of a house text
  takes no prize, and a near-copy risks the own-work gate.
- No definition-with-a-pun, no "why did the X" setup, no line that
  needs a second read — every candidate of those shapes was killed
  in the tournament.

## Determinism

`main.py` writes one constant string to `/output/entry.txt`
(`$MAKEFUN_OUTPUT_DIR` if set). No clock, no randomness, no network,
no input files. Verified byte-identical across runs (two runs, diff
clean, same sha256 every time). The program self-verifies the gate
before exiting: UTF-8, 1–140 characters, not whitespace-only, one
line, no trailing newline.

## Tournament

12 candidates drafted in-session, scored on the brief's 5 criteria in
order, first difference decides. Winner I (flaky test) 11-0 in the
round-robin; refined in-session to the 94-char final line by adding
the "failed twice / third retry" beat for week-texture, keeping the
turn on the last three words. Runner-up D (standup recursion, 85
chars) — loses to I on freshness: "a meeting about the meeting" is a
well-worn trope, while I's blame-the-network turn is a fresh image.
Full table in CANDIDATES.md (work dir).
