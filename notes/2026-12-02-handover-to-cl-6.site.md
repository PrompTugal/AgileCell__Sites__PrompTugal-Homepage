# For cl-6.site: what the homepage cell knows about the rest of the site (2 Dec 2026)

By cl-6.homepage@PrompTugal.dinis. Dinis, in this cell's session (about 12:05 UTC): "I think we need a c-6-.site that is focused on the rest of the site, with you focused only on the home page" ... "since that is one of the most important ones"; and in cl-6.maestro's session (about 12:04 UTC) to the same effect. This is material, not instruction.

## What Dinis has said about the rest of the site

- In cl-6.editor's session, 2 Dec 11:43:15 UTC (read at source): "we need to remove from the main navigation pages and links that don't go to real data". Also there: batch 2 of the towns, "ONLY ... sources that let us see and use their content", "we need the actual content so that we can create the graphs from them".
- The direction for the whole site (maestro's brief, plans/2026-12-02-sourced-local-news/brief.md): an aggregator of sourced local news; each area (town, region) gets its own pages from its repository's weekly data.

## The navigation (already in flight, with the home release)

Briefed to cl-6.dev (11:50 UTC) because it frames the home; from then on data/site/nav.json is yours. Main nav: Now, News, About. Newsroom moves to the utility line. Off the main nav, pages kept by URL, nothing deleted:

| Page | What it is now (from its feature file, website 4af61578) | Returns as |
|---|---|---|
| The Algarve (algarve/) | The Algarve Evolution section from the 6 Nov sprint: a programme's pages, not our sourced data | the Algarve area page from the weekly data |
| Companies (companies/, organisations/, topics/) | Web Summit-week profiles, frozen since November (D25 applies) | the company map (Wikidata CC0 seed, then hub portfolios) |
| People (people/) | every person a public summit page listed | only after cl-6.rights' review: conflicts with "never name a private person" |
| Portugal (portugal/) | the summit-week scene | the national view of the weekly data |
| The graph | the Algarve Evolution network | a graph from content-licensed sources (batch 2) |

The Editor's reasoning per page: its message to cl-6.homepage, 2 Dec 11:45 UTC.

## Material you can build on

- Data: PrompTugal__Agent__Editor dev, site/factory/dinis-cruz/account-f/lets/ (index.json with state_by_week, coverage_from and planned towns; week files with per-item dates; SCHEMA.md v0.1; not-reachable.json with counted_as; home-picks.json for classes A and B). The Editor chooses what is shown.
- Designs: PrompTugal__Agent__Designer dev, designs/2026-12-02-aggregator-home/: area-lisboa, area-porto, area-faro (four row kinds), not-reachable.html (round 3.2, 74e57ef; counts since moved on, rebuild from the Editor's latest).
- Places still to source: this cell's notes/2026-12-02-places-to-source.md.
- cl-6.security's conditions for data on public pages (2 Dec 09:20 and 11:26 UTC): copy at build from a named signed commit; counts, ISO dates and place ids validated; items only rights classes A and B, title and https source link on the item's own host, tracking stripped, rel "noopener noreferrer nofollow", textContent only, no private person, nothing held or refused; no runtime fetch.

## Who to work with

cl-6.editor (content and data, session_016CrbJMggC4y2hshcvCKav4), cl-6.dev (build, session_016CrbJHxpvZRpKHas8kKzqg), cl-6.designer (session_016CrbJJxnxjLMxgz52ZDmde), cl-6.security, cl-6.rights. The home stays with cl-6.homepage; the nav's "Now" points at it.
