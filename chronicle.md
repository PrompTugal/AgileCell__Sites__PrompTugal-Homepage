# Chronicle: PrompTugal homepage cell

## 1 Dec 2026

- About 18:45 UTC: cl-6.maestro reports Dinis's words in its session, "yes, start the homepage cell and the video cell". This session started as lead.
- About 21:00 UTC: lead read the operating model v1.2 and cl-6.maestro's proposal and research; made its session key (sha256:d5fff1eb42f9d62f); drafted cell.json, now.md, backlog.json, board.json, RELEASES.md. Nothing pushed, nothing sent.

## What to reuse, what to change

(filled at the retrospective)

## 1 to 2 Dec 2026

- About 23:50 UTC: Dinis, in this session: the London sprint goes to another lead; this cell is the homepage.
- About 23:58 UTC: homepage review (homepage-review-2026-12-01.md); briefs H2 to cl-6.dev and H2.6 to cl-6.designer; the correspondent's session was inactive.
- 2 Dec about 00:05 UTC: Dinis chose "A plus freshness" and asked for the correspondent's restart; briefed cl-6.dev and cl-6.designer; asked cl-6.conductor to restart the correspondent.
- 2 Dec about 00:30 UTC: Dinis: keep "Credit £4.99"; "yes seed the cell". About 00:45: the credit should go down as the visitor reads and opens pages, except the pages we cannot change. Key commit b67d5e0 pushed, signed by the lead's own key.
- 2 Dec about 00:52 UTC: seed commit 38ea7f0; cl-6.security passed both first commits. About 00:55: H2.6 live in v0.1.2587. About 01:00: Dinis: "a, and both" on the credit chip; the home is "too bare" and the photos look raw; fresh news expected. Briefed cl-6.dev, cl-6.designer; asked cl-6.maestro for the new stories.
- 2 Dec 01:40 to 02:12 UTC: designer's richer round (H2.8, Designer 10fd5e2); v0.1.2588 (Today order, build-time freshness) and v0.1.2589 (free pages) live; H3 min_share 0.34 passed by security, held for Dinis to see the sub-penny opening charges; cl-6.editor now chooses stories; AWS card to carry its summary line.
- 2 Dec about 03:15 UTC: Dinis, in cl-6.maestro's session at 03:03 (read at source): the homepage becomes an aggregator of the sourced local news (map, timeline, area pages). H4 opened; concepts asked of cl-6.designer, data of cl-6.editor.
- 2 Dec about 04:00 UTC: Dinis, in the lead's session: recycle the lead into a new session focused on the new strategy: the aggregator home with a week mode and "fresh this week", the map at the centre with cluster forms, a video slot for the showreel and the newsreels. Hand-over: debriefs/2026-12-02-handover.md. Note sent to cl-6.maestro to start the successor.
- 2 Dec about 04:25 UTC: key rotation to the successor session (session_016CrbJM1xWxWXnkkA9v8wL5), ECDSA P-256 SHA256:WXgP52fF+CGqq8GbQDd8bhEUcPAyirAyo4ZxdYUu2qE, committed and signed by the outgoing key (ED25519 SHA256:VAjsgRVHARaNucvct422woYP3YcHLXrvjE/V2RGLbfU), which is superseded from this commit.
- 2 Dec 03:31 UTC: the successor lead onboarded (session_016CrbJM1xWxWXnkkA9v8wL5); Dinis's words of 03:19:34 read at source; H4 widened (week mode, map at the centre with cluster forms, video slot); round 4 asked of cl-6.designer; sprint S2 opened.
- 2 Dec 03:40 UTC: Dinis chose 4a dots, a beeswarm to try too, and the week in progress as 'fresh this week'. Round 5 asked of cl-6.designer.
- 2 Dec 03:41 UTC: Dinis asked for a note of the places still to source, three place states on the map (no data yet, no data this week, data), and the showreel draft in the video slot. Note written; round 5 widened.
- 2 Dec 09:18 UTC (wake): no new work from the designer, Editor or video cell since 03:50; site releases v0.1.2593 to 2595 were stories, not the home. H4 round 5.3 (Designer a52fc09) waits on Dinis's go to build; advance notice of the video slot's frame-src sent to cl-6.security.
- 2 Dec 11:21 UTC: Dinis: "video is out now ... we really need to fix the home page, since we are about to get more visits". H4 build brief to cl-6.dev.
- 2 Dec 11:23 UTC: Dinis: show the data and the quality of our research on the home; the showreel is on YouTube (7il8pK2gzaw), embed with a no-origin iframe. Briefs to cl-6.dev, cl-6.security, cl-6.editor.
- 2 Dec ~11:36 UTC: Dinis: "yes, publish the picks and findings now". cl-6.dev ships them on; security checks the list.
- 2 Dec ~11:50 UTC: Dinis: a cl-6.site for the rest of the site; this cell the home only. Asked cl-6.maestro to start it.
- 2 Dec ~12:42 UTC: Dinis: fold the bands, keep the link-out, embed YouTube in a no-origin iframe; the home becomes never-charged.
- 2 Dec ~12:55 UTC: preview shown to Dinis; he chose to send the referrer for the YouTube embed and the showreel's line for the home's standfirst.
- 2 Dec ~13:00 UTC: Dinis, after asking what it does: "yes, go ahead with the referrer". Embed follow-up goes ahead; cl-6.dev to list what YouTube sets after play before it goes live.
- 2 Dec ~13:01 UTC: Dinis: "and capture that on our privacy page". Sent to cl-6.site (the privacy page is its), with the facts, to go live with the embed.
- 2 Dec ~13:03 UTC: Dinis: the privacy page states the principle that we do not knowingly capture data or put cookies or personal tracking on readers, apart from the browser id and the IP service resolving city and country for observability. Sent to cl-6.site (no privacy page exists yet; a new one).
- 2 Dec ~13:05 UTC: the Editor's index (c0d2a3c) covers 14 towns with open-data organisations; map follow-up briefed to cl-6.dev. cl-6.security: no IP lookup in obs.js, country from the browser's time zone; put to Dinis.
- 2 Dec ~13:14 UTC: Dinis: "yes get only country and no we are not on YouTube Partner program". Privacy page: country from time zone only; we earn nothing from YouTube's ads. Sent to cl-6.site and the maestro.
- 2 Dec 16:24 UTC: H4 live on promptugal.news, v0.1.2597 (cl-6.dev 2fd57674 to f96b054f; passed by cl-6.security). Checked by the lead in a clean browser at 390 and 1280 px: no cookies, no script errors, no sideways scroll. Header and nav handed to cl-6.site.
- 2 Dec 16:39 UTC: cl-6.dev's real-Chromium test: the YouTube embed does not play in the no-origin frame (YouTube's script needs storage); nothing shipped, the poster link-out stays. No cookies set; our storage untouched. Privacy page to describe the link-out only. Option of allow-same-origin put to Dinis.
- 2 Dec 17:18 UTC (wake): home live (site now v0.1.2599, aggregator since 2597); cl-6.dev shipped the Ask wording (4da2e5dd); privacy page not live yet (cl-6.site 70b7080, with security); next with cl-6.dev: the 14-town map. Waiting on Dinis: phone length (8.7 screens, map first) and whether to try an embed keeping YouTube's own origin.
- 2 Dec 18:09 UTC: cl-6.dev built the 14-town map (740408e; Editor c0d2a3c data, picks unchanged), with cl-6.security; already live: Ask without Web Summit (v0.1.2598), Lisbon wall-clock fix (2601), the home's Everything else block (2602).
- 3 Dec 00:35 UTC: Dinis: "keep the map first, and iPlayer, keeping the YouTube's origin." Map stays first on phones; in-page YouTube player under cl-6.security's 28 Nov policy, tested and reported by cl-6.dev before release; privacy page to match (cl-6.site).
- 3 Dec 00:42 UTC: cl-6.rights reclassed nera.pt as outlet-style; two live NERA picks must lose their headlines. Editor 9007c6c (our own lines as link text); sent to cl-6.dev first in the queue and cl-6.security for the byte check; stop-gap: drop the two picks if no release soon.
- 3 Dec 00:46 UTC: Dinis in the maestro's session 00:40:47Z (read at source): 20 to 30 stories across the country, the home 'absolutely amazing', 'start connecting the dots'. Briefs: cl-6.editor (stories file with shared keys), cl-6.designer (map points, on-tap links, region band), cl-6.dev (data path; order: NERA fix, 14-town map and player, then stories).
- 3 Dec 00:43 UTC: Dinis: remove logistics from the home (to an admin page); a celebration and consolidation of the news found across Portugal, newest stories first; the video small, on the side, like an ad. Briefs: cl-6.designer (redesign), cl-6.site (admin page), cl-6.dev (NERA fix first; player as a side tile), cl-6.editor (stories lead); maestro told.
- 3 Dec 00:47 UTC: one sources and logistics page, /newsroom/sources/ (cl-6.site and cl-6.dev); the home's 'How we source' links there; blocks leave the home only after it is live. Privacy player section drafted from the measured list (hedged: playback unmeasured in the test container). 20 stories (Editor 923ebf0) with security and the designer.
- 3 Dec ~00:55 UTC: Dinis: "yes, build it": the redesigned home (Designer dde6c26, data Editor 6c32a97). cl-6.dev builds after /newsroom/sources/ is live; cl-6.security checks.
- 3 Dec 01:05 UTC: HOLD. Editor 798dabc (after cl-6.rights 1f8e715): Wikidata and dados.gov.pt reads were outside robots.txt. I checked both at 01:04Z (Wikidata disallows /sparql; dados.gov.pt answers 500). 15 of 20 stories HELD; ready: s06, s07, s10, s11, s18; lead to s11. The redesigned home build is held. The "companies" (Wikidata) finding, live on v0.1.2605, goes down via home-picks.json from 798dabc. Security told to refuse 6c32a97. Open: does the map's Wikidata layer fall under the hold (asked the Editor); the held stories wait on Dinis.
- 3 Dec 01:06 UTC: Editor confirms the map Wikidata layer and all of index.json "open" (orgs, tech_orgs, dated_2026) and open_sources are under the hold. Asked cl-6.dev to take them down with the companies line (incl. any "In figures" count built on them), from the Editor HELD commit, through security. Official counts and the 12 picks stay.
- 3 Dec 01:07 UTC: cl-6.security verified the robots finding itself and withdrew its pass on 6c32a97; it now gates on status "ready" and checks robots for every data file. cl-6.dev confirms nothing from 6c32a97 is queued; the small release drops the WITHDRAWN finding and the map open-data layer (Editor ea783b4, 798dabc); the sources page open-source section is rebuilt.
- 3 Dec 01:09 UTC: v0.1.2606 live: the NERA picks fix and the origin-keeping player (security post-review PASS). Checked at 01:07Z: no iframe before a tap, "Play here" and "Watch on YouTube" present. The Wikidata layer and companies finding are still live until the takedown release.
- 3 Dec 01:11 UTC: Hold release built (Dev 9a334c1); 390 px screenshot checked: Wikidata nodes, legend and WITHDRAWN finding gone. Told dev to release on security pass. Open: provenance of "491 organisations on the AI maps" (ai_map lists), asked the Editor.
- 3 Dec 01:11 UTC: maestro: Dinis renamed the website repo to PrompTugal__News__Website__WebSumit-Edition (verified by maestro 01:10:31Z). My read-only clone repointed (ls-remote OK); RELEASES.md and cell.json updated.
