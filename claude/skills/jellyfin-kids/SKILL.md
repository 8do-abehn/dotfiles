---
name: jellyfin-kids
description: Control what the kids can watch on Jellyfin (jellyfin01). Covers auditing the `kids` and `littles` profiles, hiding or allowing a title by giving it a rating, re-applying ratings after files move or get published, and changing a profile's cap, schedule or libraries. Use when the user asks what the kids can see, wants titles reviewed for whether they suit the kids' ages, wants something hidden from or shown to the kids, asks why a kid could see a title, mentions the kids' Jellyfin profiles, bedtime or parental controls, or after moving, renaming or publishing files in the Jellyfin library (riplab, borrowed/).
argument-hint: [review | audit | hide <title> | allow <title> | after-move | why <profile> <title> | profile <name>]
allowed-tools: Bash(~/.claude/skills/jellyfin-kids/jf.py:*), Bash(~/8do/riplab/bin/jellyfin_ratings.sh:*), Bash(~/8do/riplab/bin/jellyfin_kids_audit.sh:*)
---

# Jellyfin kids profiles

jellyfin01 (`http://10.150.70.14:8096`) hides titles from the kids **by parental rating
alone**. The source of truth is riplab's `docs/jellyfin-ratings.json`, and the full
background is `docs/jellyfin-kids.md` in `~/8do/riplab`. Read it if anything here is unclear.

| Profile | Cap | Unrated | Schedule |
|---|---|---|---|
| `kids` (older kids) | PG / TV-PG (10) | blocked | 6am–7:30pm |
| `littles` (youngest) | G / TV-Y7 (7) | blocked | 6am–7pm, Fri and Sat to 8pm |
| `barbie` (grandparent) | none | shown | none. **Unrestricted on purpose. Never "fix" it.** |

So a rating in the JSON means: **G = both see it, PG = `kids` only, PG-13 or higher = neither.**
Unrated is hidden from both, which is the safe default for new rips. A title whose `rating`
equals its `was` was **reviewed and kept**; anything a kid can see that isn't in the JSON has
never been judged by anyone.

## Tools

- `~/.claude/skills/jellyfin-kids/jf.py`: read-only lookups
  - `find <text>`: exact name, year, rating and path (use these exact values in the JSON)
  - `sees <profile> <text>`: visible or hidden, and why
  - `policy <profile>`: cap, unrated blocks, schedule, libraries
- `~/8do/riplab/bin/jellyfin_ratings.sh [--dry-run] [--scan]`: sets and locks every rating
  in the JSON, including every season and episode of a series. Idempotent. `--scan` has
  Jellyfin scan the library and waits for it first, so just-moved files exist as items.
- `~/8do/riplab/bin/jellyfin_kids_audit.sh --no-notify`: read-only report into
  `~/Documents/jellyfin-audit/YYYY-MM-DD.md`. Point `AUDIT_STATE_DIR`/`AUDIT_REPORT_DIR` at
  the scratchpad for ad-hoc runs, so the monthly "new since last audit" baseline is left alone.

## Workflows

**review (the main job):** judge titles a kid can see that nobody has reviewed yet. A rating
under the cap isn't enough: a 1984 PG can be far too much for a young child.
1. Read the kids' ages from `docs/jellyfin-kids.md` ("Ratings decide everything"). Judge
   `kids` for its youngest child and `littles` for the youngest there.
2. Run the audit into the scratchpad and take each profile's "Not reviewed yet" list. Do PG
   and TV-PG first (`kids` only), then G and TV-Y/Y7 (both profiles).
3. For each title, judge from what you know of it: violence and peril, scariness, language,
   sexual content, drugs and drinking, dark themes such as death or suicide, and whether it's
   a pre-1984 PG (before PG-13 existed). Calibrate on the JSON's existing `why` notes.
4. Show the user a table of the ones to hide, each with a one-line reason, then a short line
   naming the rest to keep. Ask about any title where the age makes it a close call, and
   flag versions you can't tell apart (a PG cut vs an uncut release).
5. On approval, add every reviewed title to the JSON: hidden ones raised (PG-13 for a movie
   or a cartoon series, TV-14 for a live-action series; G titles that are fine for `kids`
   but not `littles` go to PG), kept ones with `rating` = `was` and a `why` saying they were
   reviewed. Never lower a rating.
6. Dry run, apply, re-run the audit, then commit on a branch and open a PR. After it
   merges, deploy the JSON to jellyfin01 (see below).

Don't put the kids' names or ages in this skill (dotfiles is public); they live in riplab.

**audit:** run the audit and summarize. Problems first, then "Unrated and not in the JSON":
offer a suggested rating for each one so the user only has to correct you.

**hide / allow a title:**
1. `jf.py find` to get the exact type, name and year.
2. Suggest a rating with a one-line reason (hide = PG-13, or keep a higher real rating
   such as R; `kids` only = PG; both = G). Ask only if it's genuinely unclear.
3. Add or edit one line in `docs/jellyfin-ratings.json`: one title per line, with `was` set to
   the current rating and a short `why`.
4. `jellyfin_ratings.sh --dry-run`, then apply, then `jf.py sees` for both profiles.
5. Commit on a branch and open a PR. Never commit to main. After it merges, deploy.

**after-move:** `publish_to_library.sh --apply` re-applies ratings itself (riplab #134), so a
publish needs nothing more. A move or rename by hand does: run `jellyfin_ratings.sh --dry-run`
(show the count), then `jellyfin_ratings.sh --scan`, then the audit. Once lab #722 is deployed,
jellyfin01 also fixes them within 15 minutes; until then nothing does it for you. Check with
`ssh jellyfin01 systemctl list-timers jellyfin-kids-ratings.timer`. Moves are what break this; see below.

**why can a kid see X:** run `jf.py sees <profile> X`. If an *episode* leaks, the series is
missing from the JSON or its episodes kept their own lower rating: add the series and
re-run the ratings script.

**change a profile:** back up the policy JSON to the scratchpad, change only the field asked
for, and POST the whole policy to `/Users/{id}/Policy`. Then update `EXPECT` in
`jellyfin_kids_audit.sh` and the table in `docs/jellyfin-kids.md` in the same PR, or every
audit will flag it.

**deploy the JSON:** only once lab #722 (role `jellyfin_kids_ratings`) is deployed; check with
the timer command above, and skip this step if it isn't there. jellyfin01 then re-applies its
own copy of the JSON every 15 minutes, so a changed rating reverts within 15 minutes until the
new JSON is deployed. Once the riplab PR is merged and `~/8do/riplab` is on a pulled `main`, ask
the user to run this themselves, because it needs their vault password:
`! cd ~/8do/lab && ansible-playbook ansible/site.yml -l jellyfin01 --tags jellyfin_kids --ask-vault-pass`
Logs: `journalctl -u jellyfin-kids-ratings` on jellyfin01.

## Gotchas (each one has bitten before)

- **Jellyfin can match a folder to the wrong show** and take that show's rating. `tv/The Grinch`
  matched *Flinch* (2019) and came up TV-PG, hiding it from `littles`. When a rating looks off,
  `jf.py find` the title: a wrong name or year means a bad match. Fix the name, clear the
  provider ids and lock the metadata, then rate it in the JSON under the corrected name.

- **Moves wipe ratings.** Jellyfin keys items by file path and keeps ratings, locks and tags
  only in its database. The 2026-11-19 move of 1,312 files into `borrowed/` re-exposed the
  pre-Code cartoons for a week. Ratings live in the JSON, never only in the UI.
- **An episode's own rating beats its series'.** *The Office* is TV-14, but its TV-PG episodes
  were visible to `kids`. The ratings script rates every episode, so add the series to the JSON.
- **The bulk `/Items` listing can be stale** right after a save. Confirm with a single-item
  read, `/Users/{adminId}/Items/{id}`, or with `jf.py sees`.
- **Never lower a real rating** to hide something (Evil Dead Collection stays R). Raise only.
- **Keep the API key off command lines.** The scripts read `~/.api_jellyfin` and pass it in a
  curl config file or request header. Never echo it. If it's missing or revoked, ask the
  user to create one under Dashboard → API Keys and save it themselves.
- **The `no-kids` tag is retired.** Don't add tags or BlockedTags.
- **Don't move files to fix visibility.** Moving is what caused the problem.
