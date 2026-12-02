<div align="center">

# 🌙 PIP'S STARFALL — THE SHATTERED MOON

**Four heroes · Six Moonheart fragments · One sky to restore**

An original, family-friendly **16-bit Sega Genesis / Mega Drive adventure** from Serrano Development.

**[← BACK TO SERRANO DEVELOPMENT](https://github.com/guardian6b-lgtm)** · **[EXPLORE COIN HOPPER](COIN_HOPPER.md)**

</div>

> **Development preview — December 1, 2026.** The four-hero, two-world game is playable in private development builds, not publicly released. The new title screen pictured below is a **proposed B2 prototype**, locally tested but not yet integrated into the normal ROM. No public ROM, source download or physical-handheld approval is offered here.

---

## ✨ Latest preview — the four heroes together

<div align="center">
  <img src="https://raw.githubusercontent.com/guardian6b-lgtm/guardian6b-lgtm/main/showcase/images/Pips_Starfall_Four_Hero_Title_B2_Sharp.png" alt="Authentic frame from the proposed animated title showing Pip, Mira, Rivet and Flick together, the Shattered Moon logo and readable menu." width="640" />

  **THE FOUR-HERO TITLE — proposed B2 development capture**
</div>

This still comes from the **actual 20-second Sega Genesis title-screen recording**, not generated concept art. Pip, Mira, Rivet and Flick appear together and animate in turn while the logo and menu remain legible. The public image is a crisp 4× nearest-neighbor enlargement of the authentic 320×224 Genesis capture; the individual game pixels remain intact.

The proposed title was optimized to avoid four animation frames uploading at once. Local tests measured a **1,425-byte peak transfer frame**, down from 2,985 bytes in the earlier title prototype, with **no dropped frames** in Genesis Plus GX or PicoDrive over the measured title loops. These results describe the *local title proposal*—they do not mean it has shipped.

### Meet the crew

| Hero | Character identity | Play style |
| :-- | :-- | :-- |
| **Pip — Astral Starling** | A recognizable bird adventurer with a feather crest and signature scarf | Balanced running, jumps and star-catching |
| **Mira — Moon Rabbit** | A rabbit explorer whose cape opens into a glide wing | Higher jumps and **Moon Float** |
| **Rivet — Repair Bot** | A distinctive azure-and-brass hovering mechanical companion | Slower, deliberate control; **thruster hover** and **stars-only magnet** |
| **Flick — Comet Sprite** | A glowing comet spark with an expressive flame tail | Fast movement and a once-per-jump **Comet Dash** |

The four heroes are more than cosmetic variants. Rivet rewards precision and positioning; Flick emphasizes speed; Mira's glide and Pip's balanced handling give players different routes through the same worlds. **All four are selectable in the private Milestone A development ROM.**

---

## 1. The story — why the moon shattered

A mysterious comet strikes the Moonheart, fracturing it into **six fragments** and scattering stars, lunar rock and other celestial debris into the world below.

The team must recover the pieces, cross six planned worlds, survive each world's hazards and learn what caused the comet's flight. The adventure aims for mystery and empathy rather than a purely destructive final confrontation.

## 2. Explore the worlds

**Two worlds and eight stages are built** in the private development candidates. Worlds 3–6 are design plans, not playable levels.

| World | In-game stages | Finale / status |
| :-- | :-- | :-- |
| **World 1 — Starlight Meadow** | **1-1** Starlight Meadow · **1-2** Moonpetal Hills · **1-3** Comet Trail · **1-4** Fallen Star Crater | Boulderback, fragment 1; playable development build |
| **World 2 — Crystal Caverns** | **2-1** Glimmer Grotto · **2-2** Dark Hollow · **2-3** Cave-In Run · **2-4** Golem's Hollow | Crystal Golem, fragment 2; playable development build |
| **World 3 — Skyfall Heights** | Planned aerial challenges and falling debris | Not built |
| **World 4 — Orbital Graveyard** | Planned wreckage, low gravity and electrical hazards | Not built |
| **World 5 — The Broken Moon** | Planned fractured terrain and gravity shifts | Not built |
| **World 6 — Moonheart Nexus** | Planned final journey to restore the Moonheart | Not built |

The adventure combines character-specific traversal with star-catching objectives, meteor telegraphs, collapsing platforms that respond to the player's weight, glowing cave hazards and distinctive bosses.

## 3. Play the adventure your way

| Mode | Experience |
| :-- | :-- |
| **Adventure Mode** | Choose a hero, complete stages, light lanterns, find optional items, defeat bosses and restore fragments |
| **Arcade Mode** | Catch falling stars, dodge meteors, build combos and improve high scores |
| **Kids / Normal** | More forgiving hearts and hazards for younger players, or a more demanding run |

The game uses a three-button Genesis controller: D-pad to move, A/B/C to jump, START to pause. Pressing jump again while airborne triggers the selected hero's special ability when available.

## 4. Authentic development, measurable progress

Pip's Starfall is a **native Genesis cartridge ROM made in C with SGDK**, not an HTML game styled to resemble the 1990s.

- **Four-hero playable milestone:** GitHub Actions [full regression run 46338825345](https://github.com/guardian6b-lgtm/pips-starfall/actions/runs/46338825345) passed all six jobs on November 30, 2026, including ROM integrity, regression shards, replays and save compatibility. The development repo remains **private**, so some CI details may require authorized access.
- **Four-hero title proposal:** B2's local Genesis Plus GX and PicoDrive tests reported zero dropped frames and a 1,425-byte peak during measured title frames. It is *separate* from that passing four-hero gameplay build.
- **Save integrity:** Normal and diagnostic development ROMs use separate save identities, and previous reviewed ROMs remain preserved.
- **Physical test pending:** The **SF3500 handheld** was expected December 6, 2026. Emulator results alone do not establish successful execution on that device.

Automated tests provide confidence in repeatable behavior; final art, feel, audio and hardware compatibility still require hands-on approval.

---

## 5. Look back — the early adventure

<div align="center">
  <img src="https://raw.githubusercontent.com/guardian6b-lgtm/guardian6b-lgtm/main/showcase/images/Pips_Starfall_Early_Adventure_Showcase.jpg" alt="Four genuine early V3-A2 gameplay and map captures showing Starlight Meadow traversal, an arena, Starfall Rush and the progress map." width="920" />

  **THEN — the early Starlight Meadow adventure (V3-A2)**
</div>

These are genuine historical game captures, kept as a **then-and-now** reference. They show the original Starlight Meadow traversal, star-catching arenas, Starfall Rush and the six-world progress map. They are **not** screenshots of the later Crystal Caverns or the latest four-hero title.

| Earlier scene | What it introduced |
| :-- | :-- |
| Starlight Meadow traversal | Moonlit paths, parallax scenery, collectibles and lanterns |
| Star-catching arena | Falling stars and learnable hazards |
| Starfall Rush | A timed catch-and-dodge challenge |
| World map | The six-fragment Moonheart journey |

## 6. What's next

We are refining and reviewing the private development builds before any public ROM release. Next goals include final owner approval of the four-hero presentation, a physical SF3500 test, and eventual expansion into **Skyfall Heights**.

**What you can see here:** authentic game development stills and the latest proposed team title. **What you cannot download here:** the private ROMs, source, or a finished commercial release.

---

<div align="center">

### Every star brings the moon one step closer to whole.

**[← BACK TO SERRANO DEVELOPMENT](https://github.com/guardian6b-lgtm)** · **[EXPLORE COIN HOPPER](COIN_HOPPER.md)**

<sub>© 2026 Serrano Development · Original proprietary game in development · Captures are from identified development milestones.</sub>

</div>
