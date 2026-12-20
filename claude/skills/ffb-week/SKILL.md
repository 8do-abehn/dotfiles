---
name: ffb-week
description: Weekly fantasy football high score post for the Yahoo league. Use when the user says /ffb-week, asks who had the high score this week, or wants the weekly FFB update for the Facebook group.
argument-hint: "[week number | recap | midseason | funfacts]"
allowed-tools: Bash(cat ~/.config/ffb-week/*), Bash(~/.claude/skills/ffb-week/ffb-config.sh init), Bash(pbcopy), Bash(open -a "Brave Browser" *)
---

# Weekly FFB high score

Finds the week's high score in the Yahoo league, writes the Facebook post in
Adam's usual one-line style, and records the weekly payout in the season's Google
Sheet. The league ID, group URL, sheet ID and owner names live in
`~/.config/ffb-week/`, not in this repo, because the dotfiles repo is public.

## 1. Load the local config

```
cat ~/.config/ffb-week/config.env ~/.config/ffb-week/owners.tsv
```

- `config.env` has `YAHOO_LEAGUE_ID`, `FB_GROUP_URL`, `SHEET_ID` (this season's
  "FFB - Draft Party 'YY" sheet) and `WEEKLY_PAYOUT` (dollars per weekly win).
- `owners.tsv` maps the Yahoo team name to the name used in the post. Lines starting
  with `#` are comments. If a team is missing, use the Yahoo manager name and tell
  the user so they can add it.

If the config is missing, run `~/.claude/skills/ffb-week/ffb-config.sh init` to
create it from the templates, then ask the user to restore it from Bitwarden
(`ffb-config.sh restore`, which they run after `bw unlock`) or to give you the
league ID, group URL and sheet ID. A new season needs a new `SHEET_ID` and
`YAHOO_LEAGUE_ID`; check both in August. When the league ID changes, also relink
the team names in the Payout tab's column B (see step 4): they point at
`/f1/<league>/<team #>`, and last season's links open Yahoo's "There was a
problem" page.

## 2. Read the scores from Yahoo (Claude in Chrome)

Load the chrome-browser skill first. Open a new tab on
`https://football.fantasysports.yahoo.com/f1/<YAHOO_LEAGUE_ID>` (the user is
already signed in to Yahoo in Chrome), then run this with `javascript_tool`.
Replace `LEAGUE` with the league ID and `WEEK` with the week number the user asked
for, or `0` for the latest finished week.

```js
const league = LEAGUE, want = WEEK;
const base = '/f1/' + league;  // a past season: '/YYYY/f1/' + that season's league ID
async function week(w) {
  const html = await fetch(base + '?matchup_week=' + w + '&module=matchups&lhst=matchups',
    {credentials: 'include'}).then(r => r.text());
  const d = new DOMParser().parseFromString(html, 'text/html');
  const rows = [];
  d.querySelectorAll('li.Linkable.Listitem').forEach(li => {
    // Leaf numbers per matchup: team A actual, A projected, team B actual, B projected
    // (2007-2011 scored whole numbers, and a bad week can go negative)
    const n = [...li.querySelectorAll('*')]
      .filter(e => e.children.length === 0 && /^-?\d+(\.\d+)?$/.test(e.textContent.trim()))
      .map(e => +e.textContent.trim());
    const t = [...new Set([...li.querySelectorAll('a')].map(a => a.textContent.trim())
      .filter(x => x && x !== 'View Matchup' && !/^[\d.]+$/.test(x)))];
    rows.push({team: t[0], score: n[0], opp: t[1], oppScore: n[2]},
              {team: t[1], score: n[2], opp: t[0], oppScore: n[0]});
  });
  return {final: html.includes('Final results'), rows: rows.sort((a, b) => b.score - a.score)};
}
const pause = () => new Promise(s => setTimeout(s, 5000));
let w = want, r;
if (w) { r = await week(w); }
else {
  // Guess the latest finished week from the date (week 1 ends mid-September), then
  // step a week at a time, so it's 2-3 paced fetches instead of a walk from week 1
  const now = new Date(), sep1 = new Date(now.getFullYear() - (now.getMonth() < 2), 8, 1);
  w = Math.min(18, Math.max(1, Math.floor((now - sep1) / 864e5 / 7) - 1));
  r = await week(w);
  while (r.final && w < 18) { await pause(); const x = await week(w + 1); if (!x.final) break; w++; r = x; }
  while (!r.final && w > 1) { await pause(); w--; r = await week(w); }
}
// The extension blocks output that looks like query strings, so keep = & ? out of it
('WEEK ' + w + (r.final ? ' FINAL' : ' NOT FINAL') + '\n' +
  r.rows.map(x => x.team + ' | ' + x.score + ' | vs ' + x.opp + ' ' + x.oppScore).join('\n'))
  .replace(/[=&?]/g, ' ')
```

Fetch Yahoo pages one at a time, as these loops do. Never fire many at once
(`Promise.all` over weeks or seasons): Yahoo answers with status 999 and blocks
the user's own signed-in session for up to an hour. For a big pull, such as
several seasons, wait 5 seconds between requests, and stop for 30 minutes if a
999 comes back.

Close the tab when done. If the asked-for week is NOT FINAL, say so and stop
(Monday night games or stat corrections can still change it).

Check the result: 14 teams, and every score is a number. If the parse looks wrong,
fall back to `get_page_text` on the matchups URL. On that page each matchup lists
team A, then A's actual and projected scores, then B's actual and projected, then
team B.

## 3. Write the post

Adam's format from past seasons (one line, owner name, not team name):

```
High Score - Week <N> - <owner name> - <score> #winnings
```

Always show scores with two decimals (the snippet prints 107.90 as 107.9). If two
teams tie for the top score, list both owners joined with "and".

Copy it to the clipboard and open the group in Brave, where Adam is signed in to
Facebook:

```
printf '%s' '<post text>' | pbcopy
open -a "Brave Browser" "<FB_GROUP_URL>"
```

Then show the user the post text, the runner-up and the low score (for any
trash talk they want to add), and tell them it's on the clipboard.

## 4. Record the payout in the sheet

The sheet's **Payout** tab has one row per manager (column A = full name, B = team
name, C = Total) and one column per week: week 1 is column D, week N is the column
N-1 letters after D (D=1, E=2 ... Q=14). The weekly winner gets `WEEKLY_PAYOUT` in
their row under that week. Total and the owed columns are formulas, so don't touch
them.

1. Read the tab first: Drive `download_file_content` with
   `exportMimeType: "text/csv"` exports the first tab, which is Payout. Find the
   winner's row by the full name from `owners.tsv`. Rows start at 3.
2. If that week's column already has a value in any row, stop and show it; the week
   was already recorded.
3. Write the cell. With the Google Sheets connector, write the value directly
   (read the google-workspace skill first). Without it, use Claude in Chrome: open
   `https://docs.google.com/spreadsheets/d/<SHEET_ID>/edit`, wait about 5 seconds
   and take a screenshot to confirm the grid has loaded (a click while it loads
   lands on the Sheets home logo and leaves the file), then click the Name Box (the
   cell-address box left of the formula bar), type the cell (e.g. `I11`), Enter,
   type the amount, Enter.
4. Export the CSV again and check that the cell and the winner's Total changed.
5. Close the tab. If Chrome refuses because the page asks to confirm leaving,
   Sheets is still saving: wait a few seconds and retry, or leave it open and tell
   the user.

If column B has a team name that doesn't match Yahoo (teams get renamed each
season), mention it and offer to fix it. Typing over a team name drops its link.

Each team name in column B links to that team's Yahoo page,
`https://football.fantasysports.yahoo.com/f1/<YAHOO_LEAGUE_ID>/<team #>`. Get the
team numbers from the league page's own links (`a[href]` ending in
`/f1/<league>/<n>`, read with `javascript_tool`). To set a link without changing
the text: select the cell with the Name Box, press Cmd+K, type the URL, wait a
second, Enter. On a cell with no link, Cmd+K focuses the URL field. On a cell that
already has one it focuses the text field, so focus the URL field with
`javascript_tool` before typing:

```js
const u = [...document.querySelectorAll('input')]
  .find(i => i.offsetParent && i.value.includes('fantasysports'));
if (u) { u.focus(); u.select(); }
u ? 'FOCUSED' : 'NO URL INPUT'
```

Never click the URL field by screen position: the editor opens below the cell
or at the top of the screen depending on the row, and a missed click sends the
typed URL into a cell (it overwrote three team names and two blank cells once).
Old links can point to several past leagues, not just last season's.

To read a link's URL, open Cmd+K on the cell and read the visible inputs' values
with `javascript_tool`; the cell text and the CSV export don't include it. After
link work, export the CSV and compare it with the first export to catch any
stray typing.

## Recap mode (`/ffb-week recap`)

For an end-of-season (or any time) summary instead of a single week:

1. Run the step 2 snippet once per finished week (or loop `week(w)` over 1..N in
   one call) and keep each week's top score.
2. Export the Payout tab (step 4) and read each manager's Total in column C.
3. Write one post, copied to the clipboard like step 3:

```
FFB High Scores - <year> season so far
Week 1 - <owner> - <score>
...
Most weekly wins: <owner> (<n>)
Season high: Week <N> - <owner> - <score>
Weekly winnings: <owner> $<total>, ... (only people with winnings, highest first)
```

Don't write to the sheet in recap mode.

## Midseason mode (`/ffb-week midseason`)

The regular season is 14 weeks (playoffs are weeks 15-17), so this is meant for
after week 7 finishes. Run the normal weekly flow first if that week isn't posted
yet; midseason itself doesn't write to the sheet.

1. Get each week's high score and the winnings exactly as in recap mode.
2. Run this with `javascript_tool` on a league page for the season awards. Set
   `last` to the last week to include, or `0` for every finished week.

```js
const league = LEAGUE, last = 0;
const base = '/f1/' + league;  // a past season: '/YYYY/f1/' + that season's league ID
async function matchups(w) {
  const html = await fetch(base + '?matchup_week=' + w + '&module=matchups&lhst=matchups',
    {credentials: 'include'}).then(r => r.text());
  const d = new DOMParser().parseFromString(html, 'text/html');
  const games = [];
  d.querySelectorAll('li.Linkable.Listitem').forEach(li => {
    // Leaf numbers per matchup: A actual, A projected, B actual, B projected
    // (2007-2011 scored whole numbers, and a bad week can go negative)
    const n = [...li.querySelectorAll('*')]
      .filter(e => e.children.length === 0 && /^-?\d+(\.\d+)?$/.test(e.textContent.trim()))
      .map(e => +e.textContent.trim());
    const t = [...new Set([...li.querySelectorAll('a')].map(a => a.textContent.trim())
      .filter(x => x && x !== 'View Matchup' && !/^[\d.]+$/.test(x)))];
    games.push({w, a: {team: t[0], score: n[0], proj: n[1]}, b: {team: t[1], score: n[2], proj: n[3]}});
  });
  return {final: html.includes('Final results'), games};
}
const all = [];
let w = 1;
for (; w <= (last || 18); w++) { const x = await matchups(w); if (!x.final) break; all.push(...x.games); }
const weeks = w - 1;
const games = all.map(g => {
  const [win, lose] = g.a.score >= g.b.score ? [g.a, g.b] : [g.b, g.a];
  return {w: g.w, win, lose, margin: win.score - lose.score};
});
const sides = all.flatMap(g => [{w: g.w, ...g.a}, {w: g.w, ...g.b}]);
const max = (arr, f) => arr.reduce((m, x) => f(x) > f(m) ? x : m);
const blow = max(games, g => g.margin);
const heart = max(games, g => g.lose.score);
const over = max(sides, s => s.score - s.proj);
const low = max(sides, s => -s.score);
const f = x => x.toFixed(2);
const bad = sides.length !== weeks * 14 || sides.some(s => !Number.isFinite(s.score) || !Number.isFinite(s.proj) || !s.team);
['WEEKS ' + weeks + (bad ? ' PARSE CHECK FAILED' : ' ok'),
 'BLOWOUT | W' + blow.w + ' | ' + blow.win.team + ' ' + f(blow.win.score) + ' over ' + blow.lose.team + ' ' + f(blow.lose.score) + ' | by ' + f(blow.margin),
 'HEARTBREAKER | W' + heart.w + ' | ' + heart.lose.team + ' ' + f(heart.lose.score) + ' lost to ' + heart.win.team + ' ' + f(heart.win.score),
 'OVERACHIEVER | W' + over.w + ' | ' + over.team + ' ' + f(over.score) + ' vs proj ' + f(over.proj) + ' | +' + f(over.score - over.proj),
 'LOW SCORE | W' + low.w + ' | ' + low.team + ' ' + f(low.score)
].join('\n').replace(/[=&?]/g, ' ')
```

   The awards are for the whole season so far, not one week: biggest winning
   margin, highest score in a loss, most points over Yahoo's projection, and lowest
   score. If two tie, name both.
3. Map team names to owners with `owners.tsv` and write one post, copied to the
   clipboard like step 3:

```
FFB Midseason Report - <year> (Weeks 1-<N>)

Weekly high scores:
Week 1 - <owner> - <score>
...

Midseason awards:
💥 Biggest blowout: Week <N> - <winner> beat <loser> by <margin> (<score> to <score>)
😬 Heartbreaker: Week <N> - <loser> scored <score> and still lost to <winner>
🚀 Overachiever: Week <N> - <owner> scored <score>, <diff> over projection
🚽 Low score: Week <N> - <owner> - <score>

Weekly winnings: <owner> $<total>, ... (only people with winnings, highest first)
```

If a margin is under 1 point, say so in the heartbreaker line (e.g. "lost by 0.12").

## Fun facts mode (`/ffb-week funfacts`)

Season superlatives for the group, best after week 14 when the regular season
ends (playoff weeks only include the teams still playing, so leave them out).
Doesn't write to the sheet.

1. Start the fetch in the background with `javascript_tool` on a league page. 14
   paced weeks take over a minute, longer than the tool's 45 second script limit,
   so the loop stores its results on `window` instead of returning them. Set `last`
   to the last week to include.

```js
const league = LEAGUE, last = 14;
window.__ff = {done: false, games: [], err: null, w: 0};
(async () => {
  const base = '/f1/' + league;
  const pause = () => new Promise(s => setTimeout(s, 5000));
  for (let w = 1; w <= last; w++) {
    if (w > 1) await pause();
    window.__ff.w = w;
    const res = await fetch(base + '?matchup_week=' + w + '&module=matchups&lhst=matchups',
      {credentials: 'include'});
    if (res.status === 999) { window.__ff.err = 'BLOCKED 999 at W' + w; break; }
    const html = await res.text();
    if (!html.includes('Final results')) { window.__ff.err = 'W' + w + ' NOT FINAL'; break; }
    const d = new DOMParser().parseFromString(html, 'text/html');
    d.querySelectorAll('li.Linkable.Listitem').forEach(li => {
      // Leaf numbers per matchup: A actual, A projected, B actual, B projected
      const n = [...li.querySelectorAll('*')]
        .filter(e => e.children.length === 0 && /^-?\d+(\.\d+)?$/.test(e.textContent.trim()))
        .map(e => +e.textContent.trim());
      const t = [...new Set([...li.querySelectorAll('a')].map(a => a.textContent.trim())
        .filter(x => x && x !== 'View Matchup' && !/^[\d.]+$/.test(x)))];
      window.__ff.games.push({w, a: {team: t[0], score: n[0], proj: n[1]},
                                 b: {team: t[1], score: n[2], proj: n[3]}});
    });
  }
  window.__ff.done = true;
})();
'started'
```

2. Wait about 5 seconds per week (a few `computer` `wait` calls), then check it:
   `'done ' + __ff.done + ' w ' + __ff.w + ' games ' + __ff.games.length + ' err ' + __ff.err`.
   Expect 7 games per week. If `err` says 999, stop for 30 minutes.

3. Compute the stats. The tool cuts results off at about 1000 characters, so run
   this twice: `part = 'games'`, then `part = 'teams'` (and `'teams2'` for the rest).

```js
const part = 'games', all = window.__ff.games, f = x => x.toFixed(2);
const sides = all.flatMap(g => [{w: g.w, ...g.a, opp: g.b}, {w: g.w, ...g.b, opp: g.a}]);
const weeks = new Set(all.map(g => g.w)).size, n = sides.length / weeks;
const bad = sides.some(s => !Number.isFinite(s.score) || !Number.isFinite(s.proj) || !s.team);
const games = all.map(g => {
  const [win, lose] = g.a.score >= g.b.score ? [g.a, g.b] : [g.b, g.a];
  return {w: g.w, win, lose, margin: win.score - lose.score};
});
const by = (arr, k) => [...arr].sort((a, b) => k(b) - k(a));
const L = [];
if (part === 'games') {
  L.push((bad ? 'PARSE CHECK FAILED' : 'ok') + ' weeks ' + weeks + ' teams ' + n);
  const g2 = (tag, g) => L.push(tag + ' W' + g.w + ' ' + g.win.team + ' ' + f(g.win.score) +
    ' over ' + g.lose.team + ' ' + f(g.lose.score) + ' by ' + f(g.margin));
  by(games, g => g.margin).slice(0, 2).forEach(g => g2('BLOWOUT', g));
  by(games, g => -g.margin).slice(0, 2).forEach(g => g2('CLOSEST', g));
  by(games, g => g.lose.score).slice(0, 2).forEach(g => g2('HEARTBREAK', g));
  by(games, g => -g.win.score).slice(0, 2).forEach(g => g2('UGLYWIN', g));
  const s2 = (tag, s) => L.push(tag + ' W' + s.w + ' ' + s.team + ' ' + f(s.score) + ' proj ' + f(s.proj));
  by(sides, s => s.score - s.proj).slice(0, 2).forEach(s => s2('OVERPROJ', s));
  by(sides, s => s.proj - s.score).slice(0, 2).forEach(s => s2('UNDERPROJ', s));
  by(sides, s => s.score).slice(0, 2).forEach(s => s2('HIGH', s));
  by(sides, s => -s.score).slice(0, 2).forEach(s => s2('LOW', s));
  const avg = w => sides.filter(s => s.w === w).reduce((a, s) => a + s.score, 0) / n;
  const wk = [...new Set(all.map(g => g.w))].sort((a, b) => avg(b) - avg(a));
  L.push('BESTWEEK W' + wk[0] + ' ' + f(avg(wk[0])) + ' WORSTWEEK W' + wk.at(-1) + ' ' + f(avg(wk.at(-1))));
  L.push('O150 ' + sides.filter(s => s.score >= 150).length + ' U100 ' +
    sides.filter(s => s.score < 100).length + ' AVG ' + f(sides.reduce((a, s) => a + s.score, 0) / sides.length));
} else {
  // Per team: record, points for/against, all-play record (vs every team every week),
  // luck = wins minus all-play expected wins, weekly highs/lows, std dev, W/L string,
  // total points vs Yahoo projection, best and worst week
  const T = {};
  sides.forEach(s => {
    const t = T[s.team] ||= {team: s.team, pf: 0, pa: 0, w: 0, apw: 0, hi: 0, lo: 0, wl: '', op: 0, sc: []};
    t.pf += s.score; t.pa += s.opp.score; t.op += s.score - s.proj; t.sc.push(s.score);
    const won = s.score > s.opp.score; if (won) t.w++; t.wl += won ? 'W' : 'L';
    const wk = sides.filter(x => x.w === s.w);
    t.apw += wk.filter(x => x !== s && x.score < s.score).length;
    if (Math.max(...wk.map(x => x.score)) === s.score) t.hi++;
    if (Math.min(...wk.map(x => x.score)) === s.score) t.lo++;
  });
  const g = x => x.toFixed(1), rows = Object.values(T).sort((a, b) => b.pf - a.pf);
  (part === 'teams' ? rows.slice(0, 7) : rows.slice(7)).forEach(t => {
    const m = t.pf / weeks, sd = Math.sqrt(t.sc.reduce((a, x) => a + (x - m) ** 2, 0) / weeks);
    L.push([t.team.slice(0, 14), 'r' + t.w + '.' + (weeks - t.w), 'pf' + g(t.pf), 'pa' + g(t.pa),
      'ap' + t.apw + '.' + (weeks * (n - 1) - t.apw), 'luck' + g(t.w - t.apw / (n - 1)),
      'hi' + t.hi, 'lo' + t.lo, 'sd' + g(sd), t.wl, 'vp' + g(t.op),
      'max' + g(Math.max(...t.sc)), 'min' + g(Math.min(...t.sc))].join(' '));
  });
}
L.join('\n').replace(/[=&?]/g, ' ')
```

4. Map teams to owners with `owners.tsv` and pick the best lines from the output.
   The streaks come from each team's W/L string. Write one post, copied to the
   clipboard like step 3:

```
FFB <year> Regular Season Fun Facts

💥 Biggest blowout: Week <N> - <winner> beat <loser> by <margin> (<score> to <score>)
😅 Closest game: Week <N> - <winner> beat <loser> <score> to <score> (by <margin>)
😬 Heartbreaker: Week <N> - <loser> scored <score> and still lost (to <winner>'s <score>)
🍀 Ugliest win: Week <N> - <owner> won with <score>
🎯 Season high: Week <N> - <owner> - <score>
🚀 Biggest projection beat: Week <N> - <owner> scored <score>, projected <proj> (+<diff>)
🚽 Low score: Week <N> - <owner> - <score>

📈 Most points: <owner> (<pf>)
🥊 Toughest schedule: <owner> (<pa> points scored against them)
🛋️ Easiest schedule: <owner> (<pa> against)
😤 Unluckiest: <owner> went <record> but would be <all-play> playing everyone every week
🍀 Luckiest: <owner> went <record> with the <rank> most points
🔥 Hot streaks: <owner> won <n> straight (Weeks <a>-<b>), ...
🥶 Cold streaks: <owner> started <x-0> then went <y-z>, ...
🧊 Mr. Consistent: <owner>, every week between <min> and <max>
🔮 Beat Yahoo's projections: <owner> by <vp> points on the season. Missed them most: <owner> by <vp>
🚽 Most weekly low scores: <owner> (<n>)

League average: <avg> a week. <n> scores of 150+, <n> under 100.
```

Only quote numbers at the precision the script printed (the team rows round to one
decimal). Skip a line when nothing stands out, and list the runners-up you left out
for the user to swap in. Some lines call people out, so remind the user to cut
anything that would land wrong with the group.

## Config backup

The local config isn't in git. After changing it, remind Adam to back it up himself
(the vault needs his unlock):

```
bw unlock   # then export the BW_SESSION it prints
~/.claude/skills/ffb-week/ffb-config.sh backup
```

`restore` writes both files back on a new machine. Never run `bw unlock` or handle
the master password yourself.

## Rules

- Never post to Facebook yourself. Adam pastes it and clicks Post.
- Writing the weekly payout to the sheet is part of the command; don't edit any
  other cells unless Adam asks.
- Read-only on Yahoo: don't click anything in the league, only read pages.
- Don't save owner emails anywhere. Yahoo's Managers page shows them; they aren't
  needed.
