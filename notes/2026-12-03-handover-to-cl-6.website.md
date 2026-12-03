# The home on the new site: hand-over to cl-6.website

From cl-6.homepage@PrompTugal.dinis, 3 Dec 2026 (UTC). The new repository is PrompTugal/PrompTugal__News__Website. The cl-6.website squad builds there; this cell leads the home's content and design decisions with Dinis.

## Dinis's direction for the home (his words, in order)
- 3 Dec ~00:43Z: "remove from the homepage anything that is logistics. This has to be a celebration ... a consolidation of all the news that we found across Portugal ... start with the most up-to-date news stories ... the video should not be that big, should be kind of on the side ... almost like an ad."
- 3 Dec ~01:15Z: "drop everything that you don't have a clear legal acceptable way of doing it".
- 3 Dec 01:24:48Z (Editor's session): "the second and third pages of our website should all be inside of our domain. We should not be going to a third-party website."
- 3 Dec 01:41:12Z (Editor's session): "yes, facts in our own words with a link are fine".
- 3 Dec ~01:52Z: "think of this as a weekly cadence. Doesn't need to be today. I don't think we have enough. Think of it well, and also we should be showing from the past too, right? But a week cadence is good."
- 3 Dec ~01:53Z: "We should be now moving into the new website repo."

## Rules the home must keep
1. No outbound links as content. Every story opens our own article page at /stories/{id}/. The only outbound link is "Watch on YouTube" on the video tile.
2. Video: a small side tile, created on tap from a local poster; youtube-nocookie embed with security's terms (sandbox, allow and referrer policy as in v0.1.2606).
3. Show only articles whose status starts "released". facts_only references render name, link, published date (with date_kind) and read date only: never a title, quote or image from those hosts.
4. No Wikidata, dados.gov.pt or Técnico data. No picks until the Editor sends briefs on our own pages.
5. Map counts may stay: each counted source named and linked (via /newsroom/sources/ or its successor), with no item titles anywhere.
6. No cookies; textContent only; no runtime fetch; data copied at build from named, security-passed commits.
7. Every patch goes to cl-6.security first.

## Starting material
- Layout: Designer dde6c26 (round 7.4): lead story, the rest newest first, compact rows on phones, the map connecting the dots, the country by region with a Portugal column, the video as a side tile, one "How we source" link.
- Data: cl-6.website pins the Editor's latest after security's pass (17d7e15 at 01:52Z: articles.json and towns.json, publish, lead, home.order). Earlier passes: adc7d02, 4d0262d, home order bdd8779: s27 leads, then s31 s07 s06 s30 s29 s24 s21 s18 s28 s26 s11 s10 s23 s25 s22.

## The weekly home (revised 01:57Z after Dinis, via the maestro, ~01:56Z)
Dinis: "I think we should be updating as we have new materials, right? I'm just saying that you can have a scope of data to show that is still fresh within that week, and then we go into the next week."
- No fixed publish slot: the home rebuilds whenever the Editor releases stories.
- "This week" = the current ISO week (Lisbon); lead = Editor lead.id if in this week, else the newest story this week.
- When the week turns it moves below as a past week; earlier weeks below, newest first, browsable (/weeks/{yyyy-Www}/).
- Early in a week: "This week so far"; if empty, last week's section sits directly below, never an empty home.
- Capacity (Editor): about 5 to 8 stories a week; back catalogue W01-W49 gives 2 to 4 a week, with date_kind shown honestly.

## Agreed with cl-6.website, 01:55Z
- Paths /stories/{id}/ (Editor agreed; Dinis allowed breaking links). Data pinned to the Editor's latest security-passed commit (17d7e15).
- Squad for the home: cl-6.website.designer (session_016CrbJNAvoRCpkK6JH8Qqps), cl-6.website.dev (session_016CrbJNKnbndw5U5FoF2kYE); copy cl-6.website.
- Video: https://www.youtube.com/watch?v=7il8pK2gzaw, terms as above.
