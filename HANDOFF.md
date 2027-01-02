# TF2 demo fixer: handoff

You need two files: this one and `index.html`. It is the homepage of the website, and people who download it get the same file
named `tf2_demo_fixer.html`. The HTML is the whole project. There is no build step, no
library and no other source. Edit it, reload the browser, done.

The page does three separate things to a TF2 demo, each with its own checkbox. The first two are on by default:

- **Make old demos load.** Demos from before 25 July 2023 fail in current TF2 with `CreateDecoders failed`. This rewrites
  them so they load. POV and SourceTV.
- **Fix stutter.** Evens out badly timed POV recordings. This is kindredtf's
  [tf2-pov-demo-fix](https://github.com/kindredtf/tf2-pov-demo-fix) (MIT). Its licence text is at the top of the HTML and
  has to stay there.

- **Remove recorded commands.** A demo replays the console commands of whoever recorded it, settings included. This
  overwrites all of them with zeros, like [PurgeDemoCommands](https://github.com/eisbaer66/PurgeDemoCommands) by Pazer and
  eisbaer66 (v0.2.1-purge.1+9). That repository has no licence, so this is new code with the same behaviour. Off by
  default. If a demo runs 100 or more commands at the start, the log suggests it in one line. Most demos run under 70, one
  that loaded a whole mastercomfig setup ran 1217.

It also works out when a demo was recorded, and shows a warning if the map has changed too much since then.

It writes a new file. The original demo and the game are never modified, so TF2 does not need `-insecure`.

## Inside the HTML

There are two scripts. `<script id="core">` does all the demo work and has no page code in it, because it also runs in a
Worker and in Node. The second script is the page. In the core, top to bottom:

| Name | Job |
|---|---|
| `BitReader`, `BitWriter` | Everything in a demo packet is packed by the bit, not the byte |
| `readTables`, `writeTables` | The demo's data tables: every networked class and property the game had that day |
| `readEntries`, `readHeader` | Split the file into its entries, read the 1072-byte header |
| `BREAKS` | **The list of what Valve changed. Most future fixes are one new line here** |
| `upgradeTables` | Applies `BREAKS` to the data tables |
| `flatten` | Puts a class's properties in the order the game numbers them |
| `skipProp`, `applyEdits` | Step over one property value; make changes at bit positions |
| `Walker` | Goes through every network message and rewrites the values whose size changed |
| `fixLoading` | Runs all of the above on one demo |
| `fixStutter` | kindredtf's code. Changes: it accepts older demos, counts freezes and jumps for the log, and one error message mentions the tick boxes |
| `describe` | Finds the recording date, the TF2 build, the map check and the number of commands |
| `purgeCommands` | Removes the recorded commands |
| `fixDemo` | Calls all of it and writes the log. The page uses only this |
| `MAPS_NOW`, `BUILDS`, `PARTICLES`, `TABLES_2007` | Lists at the end of the core script |

In the page script, `VERSIONS` is the version history. The first entry is what the title bar and About box show. Add
an entry for every release. Saved demos get it in their name too, `match_fixed_v1_3.dem`, so you can tell which ones
to redo after a fix. Keep the dot out of file names, `playdemo` may read it as a file extension. The credit for the
stutter fix is in the About box and in the licence text at the top of the file.

`fixLoading` must run before `fixStutter`. The oldest demos use 5-bit message numbers and `fixStutter` reads 6-bit ones.

## Why old demos fail

A demo carries its own copy of the game's data tables. When it loads, TF2 matches them against its own:

- Property missing from the game: `Missing RecvProp` warning, value ignored, demo plays.
- **Array with a different size: demo refused.** This is what broke in July 2023, when TF2 went to 100 players.
- **Property with a different type, or a class whose table is gone: demo refused.**
- **Nested table or parent the class no longer has: TF2 crashes, maybe minutes later.** The game finds nested tables by the
  table's name, even when the property leading to it is unknown. It then writes that data at the wrong place in memory.
  Such demos sometimes play fine by luck, so one good playthrough proves nothing here. `check.js compare` finds these.

An item count is stored in `floor(log2(size)) + 1` bits. Changing 33 to 101 turns a 6-bit count into 7 bits, so every
packet containing that array has to be rewritten, not only the table.

### The changes it knows about

These stop a demo loading (`resize` in `BREAKS`):

| Table | Array | Was | Now |
|---|---|---|---|
| `DT_Team` | `"player_array"` | 33 | 101 |
| `DT_TFTeam` | `"team_object_array"` | 198, or 132 in 2009 and early 2010 | 606 |
| `DT_ObjectDispenser` | `"healing_array"` | 33 | 101 |
| `DT_TFLocalPlayerExclusive` | `"player_object_array"` | 4 in 2009 and early 2010 | 6 |
| `DT_Team`, `DT_ObjectDispenser` in 2007 and 2008 | same arrays | 32 | 101 |

These stop or crash it too, only in the oldest demos:

| Kind | Change | Demos from |
|---|---|---|
| `table` | `DT_WeaponSMG` is now `DT_TFSMG` | 2007, 2008 |
| `split` | `m_vecOrigin` of players was one 3-part value, now 2 parts plus `m_vecOrigin[2]` | to mid 2009 |
| `parents` | Grenades were built on the character class, now on the projectile class. Crash | to mid 2009 |
| `wrap` | `DT_ScriptCreatedItem.m_Attributes` now sits inside `DT_AttributeList`. Crash risk | 2009, 2010 |
| `table` | Demoman's shield, class and table renamed | 2010 |

`split` adds a property, which moves the number of every property after it. `Walker.props` then writes the whole update
again in the new order. All other kinds must keep the numbering exactly as it was.

These load without help but lose something:

| Kind | Change | What you would lose |
|---|---|---|
| `handle` | `DT_TEPlayerAnimEvent.m_iPlayerIndex` is now `m_hPlayer` | Other players' shooting, reloading and jumping animations |
| `handle` | `DT_TFRagdoll.m_iPlayerIndex` is now `m_hPlayer` | Bodies and gibs matched to their player |
| `handle` | `DT_TFPlayerShared.m_iDisguiseTargetIndex` is now `m_hDisguiseTarget` | Spy disguises |
| `entity` | `DT_Local.m_audio.ent` is now `m_audio.entIndex` | Soundscapes |
| `rename` | `m_nHalloweeenBombHeadStage` lost its extra e | Halloween bomb head |
| `parent` | `DT_TFWeaponBottle.m_bBroken` moved to `DT_TFWeaponBreakableMelee` | Broken bottle |
| `vector` | `m_Attributes`, `m_ConditionData`, `m_aBonusPlayerRoll` have their size in their name: now 20, 131, 101 | Item attributes, player conditions |

A handle is `player number + serial * 2048` in 21 bits, and all ones means nobody. The serial comes from the packet where
that player entity last appeared, so `Walker` keeps track of it.

Differences in the file format itself:

- Demos up to at least January 2010 have 5-bit message numbers. The game now reads 6. The header says version 15 either
  way, so `Walker` tries both on the first packet and keeps the one that finds the version number.
- Demos from 2007 and 2008 store a property's size in the data tables in 6 bits, now 7.
- Property types were numbered differently until August 2009.
- TF2 refuses network version 11 (October 2007) by its number alone. The layout matches 14, so the file is relabelled 14.
- The string table snapshot near the start has room for 512 KB. On servers with a lot of custom content the end was cut off
  while recording. `Walker.snapshot` uses what is there and keeps the size. Seen with a 2015 demo on a custom map.
- SourceTV demos from the October 2007 launch build have their data tables cut off at 64 KB. The tables are the same in
  every demo from one build, so `TABLES_2007` at the end of the core script holds the missing end, taken from a POV demo of
  that build. `readTables` adds it, but only if a checksum of everything before it matches. For another build with the
  same fault you need a POV demo from that exact build. Without a match the page says it cannot be fixed.

[Tf2DemoSalvage](https://github.com/PinKushin/Tf2DemoSalvage) (MIT) has good notes on the oldest formats and sample demos
recorded with old versions of the game. Download the demos from [archive.org](https://archive.org/details/tf2-demo-salvage-demos), not from
GitHub: the GitHub copies have a monthly download limit that the project's own tests also use.

## The date and the map warning

Demos have no date in them. `describe` uses these, and believes a file name only if one of the other two agrees:

- **TF2 build.** POV demos contain the server's greeting with `Build: 5799494`. `BUILDS` has the day each build came out, from
  December 2016 on. Until March 2013 the number was a count of days since 7 November 1998. SourceTV demos have no greeting.
- **Number of particle effects.** It only ever goes up: 224 in 2007, 2852 in April 2020, 6057 in October 2026. `PARTICLES`
  turns it into a date, usually right to within three months. For SourceTV demos this is all there is.
- **A date in the file name, in a recorded command, or the date of the file.** Exact, but files get renamed and copied.

The map warning does not use the date. The demo names every brush model (door, trigger and so on) it needs, and `MAPS_NOW`
has how many today's version of each map has. If the demo needs more, TF2 stops with `bad inline model number`. On about
110 different demos it picked out exactly the two that really fail, both pl_badwater from before 2014. It says nothing about
custom maps, or about maps that changed but still have enough brush models.

DepotDownloader is only mentioned inside that warning. That is on purpose.

### Keeping the lists up to date

- `MAPS_NOW`: after an update that changes maps, run `node check.js maps "C:\...\Team Fortress 2\tf\maps"` and paste the result.
- `BUILDS`: add `build:YYYYMMDD` at the end. `PatchVersion` in `tf/steam.inf` is the build. Older ones are in the history of that
  file in [GameTracking-TF2](https://github.com/SteamDatabase/GameTracking-TF2).
- `PARTICLES`: add a line now and then. `node check.js about demo.dem` prints the count.

If the lists are old, nothing breaks. New demos get an earlier date, and new maps get no warning.

## When a TF2 update breaks it again

1. Record a few seconds in the updated game (`record test`, `stop`).
2. Compare that demo with one that stopped loading: `node check.js compare test.dem old.dem`. Give it the fixed copy of the
   old demo and only the problems that are still open show up.
3. Every line marked `STOPS IT LOADING` with a new size needs a `resize` line in `BREAKS`. Set `to` to the new size. If the array is
   already listed, change its `to`.
4. Lines under "gone from the game" are optional. If something with a similar name and purpose appeared in the new demo,
   it was probably renamed. Add a `rename`, or a `handle` if a player number became a handle.
5. `CLASS OR TABLE GONE` lines need a `table` entry. `CRASH` lines need `parents` or `wrap`.
6. For `m_ConditionData` and friends, compare the numbers in the `_ST_..._131` table names and update `to`.
7. Run `node check.js fix old.dem out.dem`, then play `out.dem` in TF2.

Demos recorded between July 2023 and the update may need the new entry too. They go through the same code.

Other Source games need their own list in `BREAKS`, keyed by game folder (`tf` is the only one now). Half-Life 2:
Deathmatch had the same `player_array` change from 33 to 101. The message reader was only tested on TF2.

## check.js

Save this next to the HTML. It needs Node and nothing else.

```js
// node check.js fix IN.dem [OUT.dem]        run both fixes, then check that the result reads back cleanly
// node check.js compare NEW.dem OLD.dem     list what changed between two versions of the game
// node check.js about IN.dem                date, build, map and commands of a demo
// node check.js maps TF_MAPS_FOLDER         print a new MAPS_NOW list
const fs = require('fs'), path = require('path');
const html = fs.readFileSync(path.join(__dirname, 'index.html'), 'utf8');
const start = html.indexOf('<script id="core">') + 18;
const core = new Function(html.slice(start, html.indexOf('</script>', start)) +
  ';return { fixDemo, fixLoading, readEntries, readTables, readHeader, describe }')();
const load = f => new Uint8Array(fs.readFileSync(f));
const [mode, a, b] = process.argv.slice(2);

if (mode === 'fix') {
  const r = core.fixDemo(load(a), { loading: true, stutter: true });
  console.log(`${r.header.map}, network version ${r.header.net}. Loading: ${r.loading}. Stutter: ${r.stutter}.`);
  console.log(r.log.join('\n'));
  const again = core.fixLoading(r.bytes, { mode: 'full' }); // throws if any packet is damaged
  console.log(again.notes.length ? 'PROBLEM: the result still needs fixing' : `Reads back cleanly, ${again.stats.props} values`);
  if (b) fs.writeFileSync(b, r.bytes);
} else if (mode === 'compare') {
  const tables = f => {
    const d = load(f), e = core.readEntries(d).C.find(x => x.c === 6);
    return core.readTables(d.subarray(e.p, e.b));
  };
  const props = doc => {
    const out = new Map();
    for (const t of doc.tables)
      for (const p of t.props) if (!(p.flags & (64 | 256))) out.set(`${t.name}.${p.name}`, p); // not excluded, not an array's element
    return out;
  };
  const A = tables(a), B = tables(b), now = props(A), old = props(B);
  const has = new Set(A.tables.map(t => t.name)), by = doc => new Map(doc.tables.map(t => [t.name, t]));
  const parents = (m, n) => {
    const list = [];
    for (; n; n = m.get(n)?.props.find(p => p.name === 'baseclass' && !(p.flags & 64))?.ref) list.push(n);
    return list;
  };
  const nowClass = new Map(A.classes.map(c => [c.name, c.table])), mA = by(A), mB = by(B);
  for (const c of B.classes) {
    const t = nowClass.get(c.name);
    if (t !== c.table) console.log(`CLASS OR TABLE GONE  ${c.name} ${c.table} -> ${t ?? 'nothing'}`);
    if (!t) continue;
    const kept = parents(mA, t);
    const lost = parents(mB, c.table).filter(n => has.has(n) && !kept.includes(n) && mB.get(n).props.some(p => p.name !== 'baseclass' && !(p.flags & 64)));
    // today's game still has these two for old demos, they are safe
    const bad = lost.filter(n => n !== 'DT_BaseAttributableItem' && n !== 'DT_TFWearableItem');
    if (bad.length) console.log(`CRASH  ${c.name} no longer has parent ${bad.join(', ')}`);
  }
  for (const [k, p] of old)
    if (p.type === 6 && !k.endsWith('.baseclass') && has.has(k.split('.')[0]) && !now.has(k) && has.has(p.ref)) console.log(`CRASH  ${k} is gone but its table ${p.ref} is not`);
  for (const [k, p] of old) {
    const n = now.get(k);
    if (n && (n.type !== p.type || n.count !== p.count)) console.log(`STOPS IT LOADING  ${k}  size ${p.count} -> ${n.count}  type ${p.type} -> ${n.type}`);
  }
  console.log('\nIn the old demo, gone from the game:');
  for (const k of old.keys()) if (!now.has(k)) console.log('  ' + k);
  console.log('\nNew in the game:');
  for (const k of now.keys()) if (!old.has(k)) console.log('  ' + k);
} else if (mode === 'about') {
  console.log(core.describe(load(a), { name: path.basename(a), modified: fs.statSync(a).mtimeMs }));
} else if (mode === 'maps') {
  const list = [];
  for (const f of fs.readdirSync(a).sort()) {
    if (!f.endsWith('.bsp')) continue;
    const head = Buffer.alloc(1032), h = fs.openSync(path.join(a, f));
    fs.readSync(h, head, 0, 1032, 0);
    fs.closeSync(h);
    // lump 14 is the list of brush models, 48 bytes each. If it is compressed, the last field has the real size
    if (head.toString('latin1', 0, 4) === 'VBSP') list.push(`${f.slice(0, -4)}:${(head.readInt32LE(244) || head.readInt32LE(236)) / 48}`);
  }
  console.log(list.join(' '));
} else console.log('node check.js fix IN.dem [OUT.dem]\nnode check.js compare NEW.dem OLD.dem\nnode check.js about IN.dem\nnode check.js maps TF_MAPS_FOLDER');
```

## Things that already went wrong once

- **Reading back cleanly is not proof.** The game is stricter than this code. Always play the result in TF2.
- **String tables must be the exact length in bits.** The game compares what it read with the stated length. A few spare
  padding bits make it drop the rest of that packet without a message, then crash. `createTable` checks for this.
- **`Could not find table "..."` in the console is normal.** TF2 prints it for every table, found or not. If the names
  turn into garbage, a table really is missing.
- **`bad inline model number`** means Valve changed the map after the demo was recorded. It is not a demo fault. The old
  version of the map is needed. Seen with pl_badwater demos from 2011 and 2013. A map in `tf/custom/ANYNAME/maps` is used
  instead of the game's own, which was tested. All of TF2's maps are in depot 441 (checked December 2026). Depot 440 holds
  7 small files and 232251 is the Windows program. The `download_depot` steps in the sidebar were not tried.
- **`playdemo` from inside a playing demo can crash TF2.** Test one demo at a time.
- **Do not change the network version in the header**, except 11 to 14. The game uses it to choose how to read sounds and
  other messages.
- **The console log can run ahead of a crash.** When looking for the tick where TF2 crashes, use the crash dump. The names on
  its stack showed which class was at fault.

## The mainline stutter fixer

The stutter code matches `pov_demo_fixer.html` in kindredtf's repository as of 30 December 2026 (commit c956bef). To take over a
later change, compare their file with that commit, not with `fixStutter`, which has the changes listed above. The three
before and after clips are theirs. They play from a `clips` folder next to the HTML if there is one, otherwise from their
website. Only the thumbnails are in the HTML. The Content-Security-Policy at the top allows that one website for video and
nothing else.

## If a packet cannot be read

`fixLoading` falls back to renaming the mismatched arrays (`mode: 'safe'`). TF2 ignores arrays it does not know, so the
demo loads without team lists and dispenser beams. The page shows "Partly fixed". A 2011 demo played to the end this way.
No demo in the test set needs it.

## What has been tested

93 different demos went through this page and were then played in the real game, TF2 as of December 2026 on Linux. All 93
load and play. 81 were played to their last tick. The other 12 were stopped on purpose after 6000 to 20000 ticks.

| Recorded | Network version | Demos | Kind |
|---|---|---|---|
| October 2007 | 11 | 2 | POV, SourceTV |
| March 2008 | 14 | 2 | POV, SourceTV |
| 2009 | 15 | 5 | POV, SourceTV |
| 2010, early 2011 | 15 | 8 | POV, SourceTV |
| 2011 | 16, 17, 18, 19 | 7 | POV, SourceTV |
| Late 2011 to 2012 | 21, 22 | 12 | POV, SourceTV |
| 2012 or 2013 | 23 | 1 | POV |
| 2013 to 2019, some undated | 24 | 36 | POV, SourceTV |
| April 2020 | 24 | 1 | POV |
| 2021 | 24 | 3 | POV |
| September 2022 | 24 | 2 | SourceTV |
| January 2023 | 24 | 1 | POV |
| October 2023 to 2025 | 24 | 13 | POV, SourceTV, loaded fine already |

Every year from 2007 to 2025 is in there. Playback was sped up, and a demo passed when the game reached the last tick
of the test without an error or a crash. Nobody watched all of them from start to end.

One 2022 demo crashed TF2 near the end on its first run. The crash was in the test machine's software graphics driver, and
the same demo played to its last tick on the second run.

Nine of the 93 were recorded on custom maps that could not be found, so another map was used under the same name. That still
tests whether the demo loads and plays, but players appear in the wrong surroundings. If the replacement has too few
moving parts, TF2 stops with `bad inline model number`. That happened with two of them and went away with a bigger map.

Not tested:

- Network versions 12, 13 and 20. None turned up.
- Windows. The game was only run on Linux.
- How smooth the stutter fix looks in the game. Only the numbers the page prints were checked.

Version 1.4 gives the same bytes as 1.3 on 16 newer demos. A 2015 demo with cut-off string tables is now fixed fully. It
loads in TF2 on Windows, but crashes the game a few minutes in. The original crashes at the same point when TF2 is patched to
load it, so the fixer is not the cause. Whether it does so on Linux is not known.

Version 1.3 gives exactly the same bytes as 1.2 with the first two boxes on, checked on 132 demo files. With command removal on,
three demos were played for 6000 ticks each, one of them the demo with 1217 commands at the start. The steps for getting an
old map were not tried from start to end.

The "Tested demos" button on the page lists download links for 77 of them (`TESTED` in the page script). One more was left out because of its file name. The other 15 are modern
demos, sourced via Cider, and have no links. The links were found in December 2026. The ones on nom-nom-nom.us were not checked
again since, because that site does not want automated visits. Do not write a script that downloads from it.

How the log counts: it looks at how far the player moved each tick. A freeze is under 40% of the ticks on both sides, a jump
is over 160% of both. It is worked out from the file, not measured in the game.

Known gaps:

- On one MGE demo the stutter fix made things worse by that count (371 hitches became 1139). When the count goes up by more
  than 10, `fixDemo` keeps the recorded timing and the page says "Left alone". Typing in the tick boxes overrides that.
- A paused match is not a restart: the server clock stands still while the demo ticks run on, then continues from where it stopped.
  Since 1.5 `fixStutter` spots this (the clock falls more than 100 ticks behind) and adds the length of the pause to every
  later clock value. Checked on three demos with pauses of 11, 25 and 163 seconds, one of them played to the end in TF2.
- The stutter fix stops if the server clock restarts mid-demo. The page says at which tick. Use the tick boxes to do each part.
- Some demos lack a starting value for a weapon class and fail with `GetDynamicBaseline ... CTFRocketPack`. Not handled.
  None of the test demos had it.

## Demo safety

Demos can contain console commands that run on playback, and they contain player names, chat and server addresses. Be
careful with demos from strangers and ask before posting somebody's demo.
