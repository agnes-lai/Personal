# Hanoi + Sapa guide — build notes

Working reference for whoever picks this up next (probably me). Trip facts, how the
file is put together, and the mistakes I actually made so they don't get repeated.

---

## Where things live

| | |
|---|---|
| Repo | `github.com/agnes-lai/Personal` → `Vietnam/` |
| Page | `Vietnam/index.html` — single self-contained file, ~1.3 MB |
| Summary | `Vietnam/Hanoi_Guide_V1.md` |
| Data | `Vietnam/data/trylist.xlsx`, `tabung.xlsx` — offline fallback only |
| Current | **v13** |
| Pages | **not enabled.** `agnes-lai.github.io/Personal/` returns nothing |

Built by stripping the Japan guide (4.7 MB → 1.3 MB): removed the Japan-only sections
and the 122 baked-in shopping photos, kept the machinery.

**Storage keys are namespaced `hanoiTrip*`** so this guide doesn't collide with the
Japan one in the same browser. Key list: `hanoiTripShop_v2`, `hanoiTripPack_v3`,
`hanoiTripSplit_v2`, `hanoiTripTabung_v1`, `hanoiTripMine_v1`, `hanoiTripNotes_v1`,
`hanoiTripReels_v2`, `hanoiTripPlaces_v1`, `hanoiTripPeople_v1`, `hanoiTripLang`.

---

## Trip facts

**4–8 Dec 2026 · Agnes + Jovie · independent**

| Day | Date | Day of week | Where |
|---|---|---|---|
| 1 | 4 Dec | **Friday** | Hanoi · sleeper out ~21:00 |
| 2 | 5 Dec | **Saturday** | Sapa — arrives **06:00** |
| 3 | 6 Dec | **Sunday** | Sapa · bus back, **assemble 21:30** |

**Sapa plan as settled.** Sat: Fansipan 08:00 (ahead of the 10:00 coach tours),
Stone Church, **Ô Quý Hồ for lunch** 13:30 (reserve — easier at lunch, and a hot stew
suits 13:30 better than 18:30), Alpine Coaster 15:00, check in 17:00, dinner loose.
Sun: Cát Cát 08:30, **Viettrekking brunch 11:30** (ahead of the lunch rush, and the
funicular passes the window), coffee workshop 14:00–17:00, bags 17:30, bus 21:30.
**Moana was cut** to make Sunday chill — it lives in the Optional section with a note
on how to slot it back at 07:00 if the morning is clear.
| 4 | 7 Dec | **Monday** | Hanoi |
| 5 | 8 Dec | **Tuesday** | Hanoi · fly 14:50 |

Flights **KUL→HAN 06:10–08:25**, **HAN→KUL 14:50–19:15**.

**Sleeper bus — HK Buslines.** Out: **4 Dec, 70 Nguyễn Hữu Huân, departs 23:30, be
there 23:00**, arrives Sapa 06:00. Back: **6 Dec, pickup at Tun Studios 22:05**
(waiting from 21:30), drops at the same office. **HK will hold bags**, which is what
makes the Day 1 evening work — collect from Pullman after dinner, drop at the office,
then walk the Friday streets unencumbered. Recurring review complaint both ways: the
**air conditioning is set brutally cold** and the vents above the bed don't close.
Sapa hotel **Tun Studios & Coffee, 125 Thạch Sơn**. Jovie's Hanoi hotel **Pullman, 40 Cát Linh**.

**Two nights are on the sleeper**, so there's no room on the nights of 4 and 6 Dec, and
no check-in before 14:00 on days 2 and 4. Bag storage is needed on Day 1 and Day 4.

### Day-of-week traps
- **Weekend walking streets / night market: Fri evening → Sun night.** Day 4 is a
  **Monday** — shut. Day 1 is the Friday, so that's the only chance.
- Everything else checked against real weekday hours: **nothing closes Monday.**
  Phở 10 shuts 21:00 Mon/Thu vs 21:45 other days — the only variation found.

### Corrections already made, don't reintroduce
- **Moana entry is 200,000₫** incl. a drink, not 100,000₫.
- **Cát Cát is cash only** — village, slide, drone, everything.
- Cát Cát total is ~**290,000₫ each** (150k entry + 40k slide + 100k drone).
- Alpine Coaster and the Cát Cát slide are **different places, 4.6 km apart** — coaster
  at Lao Chải (east, same valley as Fansipan), slide inside Cát Cát (west).

---

## Page architecture

### Two card patterns — using the wrong one breaks the layout silently
```
details.day  + summary.top   → the five day cards (.num badge, h3, .meta, .wx)
details.ref  + summary.sec   → every other section
```

### Sections
Days 1–5 · Money (`#split`) · Pack (`#pack`) · Shopping/To-try (`#shop`) ·
My notes (`#notes`) · Reference links (`#film`)

Removed at v16: the **route calculator** (panel, six CSS rules, and 10 kB of Japan
coordinates in `RC_LOCS`) and the **Optional** section. The cafés that lived in
Optional — C.O.C Legacy, Loading T, Cộng and Moana — are all in the To-try list with
hours and map links, so nothing was lost.

The To-try list's internal mode is **`daily`**, not `try`. Souvenirs is `souv`.

### Version bump — five places, every time
`GUIDE_VERSION` · `GUIDE_UPDATED` {en, zh} · header chip text *and* its `data-zh` ·
footer EN *and* ZH. Then grep for stray dates and confirm one remains.

---

## Shared data

```js
SHARED_API_URL = "https://script.google.com/macros/s/AKfycbwWgG…/exec"
SHARED_SHEET_IDS = { trylist: "1m2YyD-…", tabung: "1VRmPnhR…" }
```

Passwords are stored as **base64 of the password**, checked locally, then the plain
value is sent to the Apps Script. Must match `SHEETS` in the script:
**trylist = `Halo`**, **tabung = `Agong`**.

Sheet tabs must be exactly `TryList` + `Meta`, and `Members` + `Moves` + `Meta`.

**Known open problem:** the Apps Script `/exec` returns *"You need access"* to an
anonymous request, so every sync fails and the panel reports "offline". Fix is in the
deployment: **Manage deployments → edit → Execute as Me, Who has access *Anyone*.**
"Anyone with a Google account" is not enough. Edit the existing deployment (pencil) to
keep the same URL; a new deployment issues a new one.

`fetchFiles(false)` **skips cloud-backed lists**, so dropping a file in `data/` won't
show while the cloud path is configured. Don't debug for an hour like I did.

---

## Adding a field to the To-try list

Six edits, and missing any one fails quietly:

1. `SL_FIELDS`
2. `SF.TRY_COLS`
3. blank item in `slBlank`
4. `slDup` carry-over
5. sheet → item in `SF.parsers.trylist`
6. item → sheet in `SF.toSheets.trylist` — **positional array**, order matters
7. …and `ws["!cols"]` in `SF.serializers.trylist`, or the widths shift

Current extras beyond the original set: **`hours`**, **`maplink`**.

**Never name a field `map`.** Rows are arrays, so `row.map` resolves to
`Array.prototype.map` and reads as `function map() { [native code] }`. Cost me a
debugging round. The reader still accepts a legacy `map` column.

### Pasted photos
`photo` takes a URL *or* a pasted screenshot. On paste the image is resized and
re-encoded, stepping through sizes 620→280 px and quality 0.72→0.4 until the data URL
is **under 30,000 characters**. That ceiling exists because **an Excel cell caps at
32,767 characters** — an uncompressed paste silently corrupts the sheet. Flat UI
screenshot ≈ 4 kB, detailed photo ≈ 26 kB.

---

## Mistakes made in this build

**`data-zh` needs `&quot;`.** Generated attributes containing `class="badge add"` end
the attribute early — every add row rendered **blank in Chinese** while English looked
perfect. Shipped once before catching it.

**Dynamic HTML uses `T()`, not `data-zh`.** `applyLang`'s attribute pass has already run
by the time a render function builds markup, so `data-zh` on freshly-drawn elements is
never swapped. The roster bar stayed English until switched to `T()`.

**CSS classes don't carry over from standalone pages.** `.todo` and `.clus` were both
copied in from reference pages that have their own stylesheets; neither existed here, so
the blocks rendered as flat unstyled text. Check the class exists before using it.

**Replacing a block can delete functions inside it.** Rewriting the photo-shrink block
removed `slPhotoField`, which sat between the two markers. Console said
`slPhotoField is not defined`.

**Insertion anchors need the *right* closing tag.** `'\n</div>\n</details>'` matched a
later day, so both copies of the optional block landed in Day 5. Use brace/tag matching
from the known start, not a string search.

**Verify the day of the week with `date()`.** I assumed 4 Dec 2026 was a Thursday. It's
a Friday — every label was one day out from V1 to V12, and it put the night market on a
day it doesn't run.

### Testing traps — these produced false failures
- **Collapsed rows hide their detail from `innerText`.** Expand with
  `[data-foldall="open"]` before asserting on row content.
- **Hidden elements return `''` for `innerText`.** Use `textContent` for anything in a
  closed `<details>` or an inactive tab.
- **Inputs aren't text.** `<input value>` doesn't appear in `innerText` — read `.value`.
  Pack category headers are editable inputs too.
- **Each `change` re-renders the card.** Sequential `pg.fill()` calls race against the
  redraw; set fields on the object then call `slSave(); slRenderAll()` once.
- **Python surrogate pairs** (`\ud83d\udccd`) break the utf-8 write. Use `\U0001f4cd`
  or the literal emoji.

---

## Still open

1. **Apps Script deployment** — the blocker for all shared sync.
2. **GitHub Pages** — not enabled. Would give a shareable link and fix the page origin.
3. **Which Maison d'Hanoi.** There are two, 15 min apart — **46 Nguyễn Văn Tố** (4.1★,
   by Train Street) and **35–37 Mã Mây** (3.3★, beside a nightclub, reviewers report
   music until 4am). Day 4 assumes neither; the row carries both addresses.
5. Local dress rental has no slot now that Moana is cut. It was the natural pairing.
6. `links` and `photo` on the 33 To-try rows are deliberately empty — user fills them.
