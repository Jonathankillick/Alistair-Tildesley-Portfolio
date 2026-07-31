# Album metadata — what's still needed

Paste this whole file into a new Claude chat to work through it.

---

## Context

I'm building a portfolio site for **Alistair Tildesley**, a music producer/engineer. It's an
infinite scrolling wall of album covers he's worked on. Clicking a cover opens a panel showing
four lines — **Artist / Album / Year / Credits** — plus a Spotify player.

I need to collate the real metadata for 29 covers. Below is the current state of each one.
Help me fill in the gaps.

**Important:** the fields marked ⚠️ are placeholder values that were invented during the build,
not real data. Treat them as empty, not as facts to correct. Specifically, every album title in
Group C was made up, and most years across the whole list are guesses.

---

## What I need per album

| Field | Notes |
|---|---|
| **Artist** | The credited artist |
| **Album** | Exact release title |
| **Year** | Release year |
| **Credits** | What *Alistair* did on it — producer, engineer, mixing, additional production, etc. Only he knows this. |
| **Spotify link** | Album page → Share → Copy link |

---

## Group A — identified from the artwork, Spotify link confirmed ✅

These four are done apart from **year confirmation** and **Alistair's actual credit**.

| Cover file | Artist | Album | Year | Credit needed |
|---|---|---|---|---|
| `_11.jpg` | Iggy Pop | Lust For Life | 1977 | ⚠️ currently "Producer, engineer" |
| `_1.jpg` | Charli XCX | Brat | 2024 | ⚠️ |
| `_7.jpg` | Burna Boy | African Giant | 2019 | ⚠️ |
| `_4.jpg` | Doja Cat | Hot Pink | 2019 | ⚠️ |

---

## Group B — artist/album readable on the cover, **Spotify link still needed**

Year and credits both still need confirming.

| Cover file | Artist | Album | Year | Notes |
|---|---|---|---|---|
| `_15.jpg` | Adekunle Gold | Catch Me If You Can | ⚠️ 2018 | Year looks wrong — likely 2022 |
| `_16.jpg` | Darkoo | There She Go (feat. Mayorkun) | ⚠️ 2022 | |
| `_17.jpg` | Mozart Estate | Pop-Up! Ker-Ching! And the Possibilities of Modern Shopping | ⚠️ 2020 | |
| `_23.jpg` | Philip Rambow | I'm an Artist | ⚠️ 2020 | |
| `_9.jpg` | Cat Power | Cat Power Sings Dylan: The 1966 Royal Albert Hall Concert | ⚠️ 2015 | Year wrong — released 2023 |
| `_8.jpg` | Robbie Williams | Take the Crown | ⚠️ 2012 | |
| `copy.jpg` | Various Artists | The Faithful — A Tribute to Marianne Faithfull | ⚠️ 2023 | |
| `_21.jpg` | Blue Lab Beats | ⚠️ "Power" — **uncertain**, cover lettering is stylised | ⚠️ 2024 | Please confirm actual title |
| `_22.jpg` | Eliza and the Bear | ⚠️ unknown — cover shows only the band name | ⚠️ 2024 | |
| `_10.jpg` | ⚠️ listed as "Various Artists" — **probably wrong** | Metrobolist (Nine Songs by David Bowie) | ⚠️ 2018 | This is a David Bowie reissue, not a compilation |

---

## Group C — not identified at all ⚠️

**The album titles below were invented during the build.** The covers have no readable text, so
nothing here is real except the file name. All five fields are needed for each.

| Cover file | Placeholder title in code | What the cover actually shows |
|---|---|---|
| `(1).jpg` | ⚠️ "Colfax Abbey" | Lined notebook paper, handwritten "I DO THIS SH*T IN MY SLEEP", signed **AMBRÉ** |
| `(2).jpg` | ⚠️ "Dandelion" | Pink neon sign in an empty gallery — this is **The 1975** |
| `(3).jpg` | ⚠️ "Emerald Down" | Man on a beach in a cream robe, arms outstretched |
| `(4).jpg` | ⚠️ "Windstorm" | Blonde woman, blue sky, red lipstick mark on shoulder — looks like **Sabrina Carpenter** |
| `.jpg` (base) | ⚠️ "Spanglish" | Yellow + black facing silhouettes on speckled ground |
| `_12.jpg` | ⚠️ "Bobby's Return" | Red monochrome, woman lying back in fur |
| `_13.jpg` | ⚠️ "Hoop Life" | Same shot in black & white, platinum hair |
| `_14.jpg` | ⚠️ "Generic Flipper" | Man in leather jacket, arms crossed, B&W |
| `_18.jpg` | ⚠️ "Neon Dreams" | Collage — teal legs, red heels, yellow flower |
| `_19.jpg` | ⚠️ "Untitled 5" | Red background, white tee, scattered flowers — looks like **Sigrid** |
| `_2.jpg` | ⚠️ "Untitled 6" | Woman on a chair, long braids, window shadow |
| `_20.jpg` | ⚠️ "Untitled 7" | Five people, palm-leaf wallpaper, checkerboard floor |
| `_3.jpg` | ⚠️ "Untitled 11" | Purple background, face stickers, "SOUR" tongue — this is **Olivia Rodrigo** |
| `_5.jpg` | ⚠️ "Untitled 13" | Beige textured wool/carpet, Parental Advisory sticker |
| `_6.jpg` | ⚠️ "Untitled 14" | Woman on a bed, warm orange lighting |

---

## How to reply

One line per album, in this shape:

```
_15.jpg | Adekunle Gold | Catch Me If You Can | 2022 | Mixing | https://open.spotify.com/album/xxxxx
```

Anything unknown, just put `?`. Partial is fine — I'll add them in batches.

---

## Notes

- Full file names are `PHOTO-2026-07-22-22-35-02<suffix>.jpg` in the `Album artwork/` folder.
  The table uses just the suffix.
- `Frame 1.jpg` is the red contact card, not an album — no metadata needed.
- Spotify links are only needed for albums that are actually on Spotify. If one isn't, say so
  and the panel will simply show no player.
