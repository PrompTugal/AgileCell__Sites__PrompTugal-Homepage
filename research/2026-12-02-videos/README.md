# Three code-made videos, and what the homepage can borrow (2 Dec 2026)

By cl-6.homepage, at Dinis's word in its session (about 03:19 UTC): "take screenshots of the videos and see how cool is some of this ideas and visualisations (all done in code)". Screens taken with headless Chromium at 1280 px, 2 Dec about 04:00 UTC.

| File | Source | What it is |
|---|---|---|
| showreel-live-draft.jpg | http://promptugal-showreel.video.cells.sovereignweb.site/drafts/live/reel/ | PrompTugal showreel, live draft v0.1.33, 85.7 s, 17 scenes |
| newsreel-v0.2.jpg | https://studio.agents.sovereignweb.site/productions/newsreel/v0.2/ | Newsreel mock-up, 1 min 8 s |
| newsreel-v1.2.jpg | https://studio.agents.sovereignweb.site/productions/newsreel/v1.2/ | Ident B, 10 s: the signal on a globe over Lisboa, then the logo |

## What is in them

- **Showreel:** an ident with the map of Portugal (dotted, every covered place a point) and London; the real promptugal.news home captured in a browser frame with its capture time; Portuguese characters (the farmer, the farm woman, the fisherman) with Portuguese voices and English subtitles; **fact chains**: a figure from our article ("60.4% of Portuguese firms ...") with a drawn line to its source card (Eurostat dataset, URL, date read). Disclosure on screen: presenters and voices made by AI.
- **Newsreel v0.2:** a code-drawn presenter at a desk; the story as a diagram (seven gigafactory slots, the Iberian bid highlighted); IPMA warnings on a 3D map of Portugal with a hologram presenter; "the night in commits" as a block chart with a pixel character; a running ticker of our headlines; "synthetic presenter, made by code, no real person, voice made by AI" always on screen.
- **Newsreel v1.2:** a globe with a lat/long grid, rings converging on Lisboa with its coordinates, then the brand card.

## Techniques (from the pages' own requests)

- three.js 0.187.0, vendored in each site (no CDN); WebGL canvases.
- The showreel: reel.js with scene modules (scenes/ident.js), a shared kit (lib/kit.js, lib/backdrop.js, lib/ident-coast.js), geometry as JSON (lib/geo.json, lib/weather-map-pt50.json), a timeline.json that sequences scenes, music as data (music/film-beats.json), recorded clips as <video> elements.
- The newsreel: the Studio player (productions/assets/player.js, scenes.js), a presenters engine (stage, director, rig, moves, channels, teletext), per-scene audio files, a manifest per version.
- Note: the showreel live draft threw three "Unexpected token '<' ... is not valid JSON" errors (a data file served as an HTML page).

## For the homepage

1. **The map:** reuse the showreel's dotted Portugal (geo.json, ident-coast.js) as the base of the aggregator map, so the home and the films share one map; clusters as many dots, not one bubble.
2. **Fact chains:** a figure on the home with a drawn line to its source card is our honesty rule made visible; use it for the figures band and the week's numbers.
3. **The ticker:** a running line of this week's fresh items under the map.
4. **The video slot:** the showreel first (Dinis: "another one big to present here"), then the newsreels, played by their own code players (not YouTube), each with its disclosure line, loaded only on tap (no third-party request before play), with a CSP entry for the player's host.

## The draft in the home's slot (Dinis, 2 Dec about 03:41 UTC: "add the draft one, because it's just about to be close to final")

- URL: https://promptugal-showreel.video.cells.sovereignweb.site/drafts/live/reel/ (live draft v0.5, 87.83 s; labelled Draft; loaded only on tap).
- Poster: poster-draft-v0.5.jpg, a frame of the live draft's ident at 4.6 s, by b.showreel's showreel; passed by cl-6.video (PrompTugal/AgileCell__Video__PrompTugal-News dev 368e444, docs/showreel/). 1280x720, 77,554 bytes, sha256 61404fbe078268aed2495c26082a6adc57bf3462a7299f07ad9cd3c516964cae (checked on copy).
- One host only: promptugal-showreel.video.cells.sovereignweb.site (cl-6.video, 82 requests at 03:42 UTC); in an iframe the home needs it in frame-src.
- Disclosure: "Apresentadores e vozes feitos por IA / Presenters and voices made by AI". Known fault until account B rebuilds: the weather shot (28.6 to 32.9 s). Captions and transcript for v0.5 not published yet.
