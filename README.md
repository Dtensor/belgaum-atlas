# Belagavi — A Living Atlas 🏛️

**Live:** https://dtensor.github.io/belgaum-atlas/

## What we built

Imagine we took a real measuring-tape scan of the land around **Belagavi (Belgaum), Karnataka** — the exact plateau, the Markandeya river, the western edge where the ground climbs into the Western Ghats — and stretched a digital bedsheet over it. Then we painted that bedsheet like an old map, and taught it what **1900, dawn, monsoon, and night** feel like. That's this page.

It's **one HTML file**. No mapping app, no game engine, no internet needed once it loads. Every hill you see is the *real* hill, measured by a NASA radar from space (SRTM). Every road and river is real, from OpenStreetMap. Every fact in the little story cards was checked against the record before it went in.

Belagavi is a **tableland**, not a mountain town — it barely tilts (686 m to 1002 m across the whole map). So we were careful: the Western Ghats on the horizon are painted **low and honest**, only a few hundred metres higher than the plateau. No fake Himalaya.

## How I use it manually

Open the link, then play with the panel in the bottom-right:

- **Drag the map** → spin the land around. *Scroll* to zoom, *right-drag* to slide.
- **Era slider** → drag it left to **1900** and the living green terrain turns into an old Survey-of-India paper sheet, with the Pune–Bengaluru trunk road drawn in red dashes. Drag right for **Today**.
- **Hour slider** → drag to **05:47** for dawn mist in the valley, or past **19:30** to switch the town lights on.
- **▶ Story button** → six narrated chapters fly the camera around: the shape of the land, the 1204 oval fort, the 1924 Congress that Gandhi presided over, the cantonment, the winter capital, and dawn on the Ghat rim.

## What runs automatically

- The **sun and town lights follow the Hour slider** — no setup, it's all drawn live.
- Click any **labelled diamond** (Belgaum Fort, Kamal Basti, the Congress Well, Suvarna Vidhana Soudha…) and a card slides in with its real coordinates, elevation, and a short verified history.
- Keyboard: **1–6** jump to chapters, **N** resets north, **S** toggles a soft wind sound.

## Commands

| Command | What It Does | When I Use It |
|---|---|---|
| Open the live link | Loads the whole atlas in a browser | Any time, any device |
| Drag **Era** to 1900 | Morphs today's terrain into an old survey sheet | To see the town "then vs now" |
| Drag **Hour** to 05:47 | Dawn light + valley mist | For the prettiest view |
| Press **▶ Story** | Plays six guided history chapters | To learn the town in 3 minutes |
| Click a **diamond** | Opens that place's fact card | To read about the fort, temples, etc. |

## One real example

You're showing a friend where Belgaum is. You open the link, press **▶ Story**, and let it fly: it lands on the **oval fort of 1204**, drifts to the **Congress Well** where Gandhi presided over the only Congress session he ever chaired (December 1924), sweeps across the **cantonment** and out to **Sambra airfield**, then rises for **dawn on the Ghat rim** as the sun catches the plateau's western edge. Three minutes, no narration needed, all of it real.

---

*Grown-up note: built with the `/live-map` skill's 3D-terrain paradigm (the same engine behind [dtensor.github.io/kalimpong-atlas](https://dtensor.github.io/kalimpong-atlas)). Terrain: NASA SRTM via AWS Terrain Tiles (Mapzen terrarium), zoom 12, ~34 m/px. Roads/rivers/places © OpenStreetMap contributors (ODbL). Raw WebGL 1, single self-contained file, zero dependencies.*
