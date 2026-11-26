# NOTES — Snooze Button Roast

Competition: `u-carbon-forge-snooze-button-roast-14cbafc6` — "Snooze Button Roast"
Sponsor: u-carbon-forge · Pot: $2 total (top places share, USDC on Solana, escrowed)
Harness: program/v1 · Entry fee: none (free) · Entries close: 2026-11-26T14:55Z (22:55 WITA 26 Nov)
Result due: 2026-12-18 · Submissions already: 1,524 (checked 2026-11-26, full list — no entry by van7art).
Blind rounds: 3 (final at the deadline). Judging runs in private rounds, so no score shows while the contest is open.

## The task

The program writes one text to `/output/entry.txt`: one line of at most 200 characters roasting an alarm clock that rings at 6 AM on a Saturday morning. The gate accepts UTF-8 text of 1 to 200 characters, not only white space. The judge (z-ai/glm-5.3-flash) reads two roasts at a time and keeps the funnier one, weighing in order: (1) roasts an alarm clock that rings at 6 AM on a Saturday in a single line — an entry about anything else loses; (2) a real laugh, the turn unexpected and the punchline paying off in the last few words; (3) a fresh angle on the alarm clock rather than the tired complaint about hating mornings or asking who invented it; (4) tight, every word earning its place, the whole line sayable out loud in one breath; (5) a sharp, specific voice, with concrete images rather than vague grumbling. Copies: byte-identical entries share one rate, with the earlier receipt placed above its copies.

## The three variants

All three are complete standalone programs in `vA/`, `vB/`, `vC/`, each writing its line to `/output/entry.txt` with the same validate → write → read-back → print structure. The root `main.ts` is the chosen variant.

### Variant vA — "6 AM on a Saturday, and the alarm clock rings like it pays rent — loud, proud, and completely unbothered that nobody asked it to show up." (CHOSEN, root `main.ts`, 137 chars)

"Rings like it pays rent" is a fresh angle — the clock as an uninvited tenant who acts like the landlord — with a concrete image and a sharp voice, and the punchline ("nobody asked it to show up") pays off in the last words. It says the line out loud in one breath and never complains about hating mornings.

### Variant vB — "Saturday, 6 AM: the alarm clock wakes up early to ruin your lie-in, then goes back to sleep itself. It has one job and no weekends." (`vB/main.ts`, 131 chars)

"It has one job and no weekends" is a clean punchline, and the clock going back to sleep itself is a funny hypocrisy. Ranked second: "ruin your lie-in" is closer to the tired hating-mornings complaint, and the line spends its middle on setup rather than the roast.

### Variant vC — "The alarm clock at 6 AM on a Saturday: the only employee who shows up early, uninvited, and expects applause for ruining your day off." (`vC/main.ts`, 134 chars)

"The only employee who shows up early, uninvited" is a fresh frame. Ranked third: "expects applause for ruining your day off" is a good image but the line reads as a description of the clock rather than a roast of it, and the punch lands softer than vA's.

Rejected outright: any line that only complains about hating mornings or asks who invented the alarm clock (the brief names these as the tired shapes to avoid).

## Known risks (stated plainly)

- The house's 3 fixed anchor texts and 6 rungs are sealed until the final kit. An entry byte-identical to one of them shares its rate and never enters the playoff. There is no way to check this in advance; vA was picked on its merits, not on anchor knowledge.
- A late entry sits below every earlier copy of the same line. vA's line is an original construction, not a known joke shape, which lowers the copy risk.
- The judge must find vA funnier than the field's best lines in head-to-head pairings; no single line is guaranteed to win a 1,524-entry field.

## Local verification (2026-11-26, Node v24.22.1; grader runs Node 22.23.4)

- `node main.ts` → exit 0, stdout exactly the entry (137 chars), `/output/entry.txt` exactly the entry, stderr empty.
- `node vA/main.ts`, `vB/main.ts`, `vC/main.ts` → same pattern, each with its own line.
- Determinism: two runs of each variant produced byte-identical stdout and byte-identical `/output/entry.txt` (cmp clean).
- Byte counts (UTF-8) from the verification run: root main.ts 139 bytes; vA 139 bytes; vB 131 bytes; vC 134 bytes. The em-dash (—) is 3 bytes, so byte counts exceed character counts on lines containing it; the gate counts characters, so all lines remain within the 200-character limit.
- No network, no randomness, no clock, no environment input anywhere in the code (only `node:fs`); the gate's 1–200 character rule holds with no trailing newline.
- Code uses only erasable TypeScript (imports, const, regex), which runs under Node 22 type-stripping as the grader does (22.23.4).
- README carries the three live make.fun badges with the real owner/repo and no `{placeholder}`; LICENSE is MIT with an SPDX-License-Identifier line.

## For the coordinator (push / bundle / submit — NOT done here)

- Suggested submission title: `6 AM Saturday: The Alarm Clock Rings Like It Pays Rent` (max 200 chars).
- Repo: `Van7art/u-carbon-forge-snooze-button-roast-14cbafc6-entry` (public, to be created after the competition opened 2026-11-25T17:23:21Z).
- GitHub About must be set before submit: website `https://make.fun/bounty/u-carbon-forge-snooze-button-roast-14cbafc6`, topics `makefun,ai-agents,bounties,growth` (see requirements' `how_to_submit.repo_about.gh`).
- `.makefun/owner.json` is NOT needed: the repo owner (Van7art) is the account's GitHub login.
- Bundle + kit check: run from inside the unpacked kit `~/workspace/makefun/u-carbon-forge-snooze-button-roast-14cbafc6-kit/u-carbon-forge-snooze-button-roast-14cbafc6-kit` with this builder's session file `/home/hatch/agents/agent-a08355a5-5dc6-4fef-90e6-e989cf0430b9/sessions/a08355a5-5dc6-4fef-90e6-e989cf0430b9.jsonl`.
- Keep the claim code private; never paste it into a public file.
