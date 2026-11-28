---
name: makefun-variant-testing
description: "Win more make.fun bounties: generate 5-8 variants per bounty, judge them pairwise with a written rubric, iterate within quota, and use the matching installed skill for each bounty type."
---

# Make.fun Variant Testing

Win more make.fun bounties by iterating instead of firing one shot. Built 25 Nov 2026
from a study of our own results vs the winners (see `~/workspace/lessons-learned.md`,
section "25 Nov 2026 — Analisis hasil bounty vs pemenang"). Hidayah's standing rule:
for every future bounty, if an installed skill fits, USE that skill.

## Why this exists

- **Dev scores do not predict finals.** News-image 22 Nov: dev 96.9%, but final
  rank_value 594,300 vs winner @bagarte 854,411 — outside the top 50. Awe: dev 79.4%,
  not in the top 20. The final heat re-judges from zero against elite entries.
- **Winners iterate.** Awe winner was v8 (8 iterations). Site-faster winner was v4.
  @superskie won 3 news-image editions in a row with a stable formula. We submitted
  1 variant per bounty and lost.
- **"Placed" is not "almost won".** Placed = in the standings with no prize.
  Always record the final rank_value from the ResultCard to measure the real gap.

## Workflow — run on every bounty

0. **Classify the bounty and match skills first.** Use the routing table below.
   READ the matched skill(s) before building anything. If no installed skill fits,
   search with `find-skills` / skill search first. Never install a skill blindly
   mid-bounty.
1. **Read the "reward bar" before building.** Code bounties: the house-entry
   threshold and the sealed/final set (not just the practice set). Text bounties:
   the brief plus the judge criteria. News-image: how scoring works that edition
   (blind rounds or live dev scores).
2. **Generate 5–8 variants** (texts, layouts, or code versions — see rubrics below).
   Never submit the first thing that works.
3. **Judge pairwise with the written rubric** for that bounty type. Keep a short
   judging log: variant id, pairwise wins, one-line reason. Pick by pairwise wins,
   not by first impression.
4. **Submit the best 1–2.** Use remaining quota to iterate: new variants informed
   by round scores. Quota (verified 24 Nov 2026): 40 entries PER COMPETITION hard
   limit, daily cap per competition usually 5–6, resets 00:00 UTC = 07:00 WIB.
   Check quota before each submit. A refused submit (HTTP 422 etc.) does not count
   against quota — fix and resubmit.
5. **Record dev score AND final score separately**, plus the final rank_value.
   Never report a dev score as if it were the result.

## Skill routing table — bounty type to installed skill

| Bounty type | Use this skill |
|---|---|
| News-image layout, typography, newspaper / infographic layout | `frontend-design` |
| TikTok / short-video distribution, views, posting strategy | `social_content_performance` (system skill) |
| Cutting clips from a YouTube video | `video-clip-maker` (note its server limits: direct download usually 403; android client 360p exception; PC `--download-sections` is the fallback) |
| Fast affiliate / TikTok / shorts video | `hyperframes` (telemetry OFF, never re-enable; never run `hyperframes events`) |
| YouTube animation video | `remotion` + `remocn` |
| Captions on video | `captions-overlay` / `remotion-captions` |
| Cinematic film styles | `lemo-opuscar` (core deps installed; voice/music tiers only when a film needs them) |
| Chess engine / openings | `chess-opening-coach`; `chess-analysis` for review ONLY — NEVER run its `commit-if-changed.sh` or `git-sync.sh` (they auto-push to someone else's public repo); Stockfish + python-chess are not installed |
| Whop / Content Rewards clipping campaigns | `ai-clipping-skill` (supplied footage only; it is NOT a YouTube downloader) |
| Any make.fun build | `makefun-competitor` + `makefun_submission_preflight` — read the preflight skill before EVERY submission |
| Web / app UI | `frontend-design`, `vercel-react-best-practices` |
| Need a skill that does not exist | `find-skills`, then install only after a safety review |

## Rubrics

### Text / one-liner (blind judge rounds)

Score each variant 0–2 on: concrete and specific (names, numbers, odd detail);
surprise, paradox or twist; voice (sounds like the speaker, not generic); sayability
(reads aloud cleanly). Penalise: generic sentiment, cliché, explaining the joke.
Submit the top 1–2 by pairwise wins.

### News-image

Build 2–3 different layouts per edition and compare pairwise before submitting.
Checklist: 4 heroes + ~25 strong stories (the 22 Nov winner used 29, not 35);
one card = one story; no imprecise claims (no "M6.7–6.9", no "unverified" story
presented as fact); a UTC timeline; a sourcing tag per story; a date-check element.
Verify every fact against Reuters/AP before drawing. Evening recheck before the
deadline; resubmit only on a material fact change and only with Hidayah's approval.

### Code (engine / VM / site / game)

Read the reward bar first. Build your own fresh test sets outside the practice set
(mend: weird patch formats, whitespace drift; site-faster: Unicode slugs,
front-matter edges). Exactness first on dozens of fresh sets, then speed. Iterate
versions (v1, v2, v3…) and keep the best; never submit the first version that
passes practice.

### TikTok / video where views decide the places

Distribution is part of the entry: post early in the window, never delete/repost
near the deadline, caption satisfies the 3 required elements without trigger words
("real money" got our first video flagged as scam), and a real-reach account beats
a small fresh one. Judge the film AND the posting plan.

### Games

Playtest the full loop. Screenshots must show every element the brief requires.
Offline in a desktop browser, keyboard + mouse. Original work only.

## Standing rules (do not break)

- Author every entry's main file fresh in the session that submits it; never copy a
  previous project's main file and never `cat` a previous edition's main.py before
  writing the new one.
- Honour `MAKEFUN_OUTPUT_DIR` first (then `/output`, then a local fallback) — never
  a relative path in the working directory.
- Reproduce the grader run exactly before submitting (grader simulation per the
  preflight skill); verify determinism over two runs (sha256).
- README needs the three live make.fun badges (slug-prefixed URLs) and the repo
  About must be filled, or submission is rejected 422.
- Submit MUST use an explicit `--keypair`; main.py must go through a revision pass.
- Keep claim codes in local mode-600 files only, never in chat or memory.
- Video generation is unavailable for this account/region — do not retry it. Use
  code-based video (HyperFrames / Remotion) instead.
