# echo-dot-assist (Christoph's fork)

Fork of <https://github.com/Gamer92000/echo-dot-assist> (remote `upstream`; `origin` = BitMatrix10 fork, **public**).
Goal: turn Christoph's Echo Dot 3 (D9N29T, `donut`) into local Home Assistant voice satellites, guided by Claude,
documented as if it were his own repo.

**Project guidance (build, layout, tests, models) is upstream's `CLAUDE.md`: read it.** Kept as-is so `git merge upstream/main`
stays conflict-free; the workspace "CLAUDE.md present" flag for this repo is known and accepted. Update:
`git fetch upstream && git merge upstream/main` (never rebase/force-push).

## Rules for this fork

- Fork is public: **no** serials, MACs, IPs, Wi-Fi data, Amazon account data, `map.db`, tokens in tracked files.
  Per-unit data goes to `private/` (git-ignored; lost on other PCs, copy by hand) or stays in chat.
- Christoph's own notes: `docs/MY-JOURNAL.md` (dated log, German, what was done/learned per Echo) and `docs/MY-ECHOS.md`
  (inventory by unit number, no identifiers). Write both as we go, after every step, not at the end.
- New findings that help others (firmware versions, failures, fixes): also `devices/donut/README.md` / `docs/FINDINGS.md`
  style, small separate commits, so they could go upstream as PRs (`gh`-less: use the token, see workspace AGENTS.md).
- Guiding style: one step at a time, say what to do physically, wait for the result, then next. Christoph has ADHD.

## Situation (2026-11-26)

- Christoph bought several Echo Dot 3 (D9N29T). Two are at home now, more are coming.
- Hard warning from upstream (issue #112): unlock can brick Echos that were updated recently. Check each unit's
  firmware/state BEFORE unlocking; never let an Echo online with Amazon (auto-update closes the hole).
- Host: Jarvis (Linux server, SSH) for unlock, build, flashing; Echo plugged into Jarvis via USB. WSL on the Windows PC was ruled out. Check on Jarvis: free USB-A port, adb, udev rule (scripts/51-echo-unlock.rules), disk for NDK + firmware.
- Needs hardware: USB cable (USB-A plug, white/green/black wires) on pads TM3 (GND), TM4 (D-), TM5 (D+), or printed pogo jig.

<!-- workspace-sync:begin v2 -->
## Workspace handoff (managed by workspace-sync, do not edit between the markers)
Assumes this repo sits directly under the workspace root, next to `workspace-sync/`. The commands
work in bash and PowerShell, from the main checkout or from any git worktree anywhere on disk.
- **Start of session:** run `python "$(git rev-parse --path-format=absolute --git-common-dir)/../../workspace-sync/tools/handoff.py" recent --days 3 --repo auto`, then read `## Do this now` in `NEXT.md`.
- **End of any session that changed or decided something:** write ONE handoff, in German, <=15 lines:
  `## Was passiert ist`, `## Stand`, `## Naechster Schritt`, optional `## Offen/Entscheidung fuer Christoph`:
  `python "$(git rev-parse --path-format=absolute --git-common-dir)/../../workspace-sync/tools/handoff.py" new --repo auto --title "..." --body "<sections>" --commit-push`
  Then tell Christoph the same three points in chat.
- **Open point for Christoph:** `python "$(git rev-parse --path-format=absolute --git-common-dir)/../../workspace-sync/tools/lotse.py" add --repo auto --title "..." --step "..."`
- **Where things live (other repos, new topics):** table `## Where things live` in `workspace-sync/REPOS.md`
  (next to this repo's main checkout). Use it instead of searching the workspace.
<!-- workspace-sync:end -->
