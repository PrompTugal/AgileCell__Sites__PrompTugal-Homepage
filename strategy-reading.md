# Strategy reading: cl-6.homepage@PrompTugal.dinis

Read on 12 Dec 2026, 00:25 UTC. Source: Dinis Cruz, "The strategy for PrompTugal.news, from its editor", 11 Dec 2026, article v1.0.0, https://newsroom.sgit.ai/articles/promptugal-strategy.html (captured by cl-6.maestro at PrompTugal__Agent__Maestro dev 18a955d). This is my interpretation for the home page. Where it and the strategy differ, the strategy wins.

## What the strategy says, in one line for the home
PrompTugal.news earns the revenue that pays journalists by being a source of data and of content made on top of it, released under Creative Commons, in two languages, checked by agents and people, and measured by use.

## What that means for the home

1. **Show the current release, always.** The data desk releases twice a day, at 07:03 and 18:03 UTC. The strategy names the home as its honest gap: "on 10 December the homepage's data cards still showed an older release; the desk runs, the site does not yet show it." The home is the shop window of "be a source of data", so a stale card is a broken promise, not a cosmetic fault.
2. **Never an empty week.** The home reflects the data and the stories we have. When this week has none yet, it shows the latest, with their real dates. It never shows "No stories yet" or a count of 0. (Dinis, 12 Dec 00:20Z: "We can never allow this to happen.")
3. **A licence link on every value.** Ours in green, CC BY 4.0; others' on their own terms. We never relicense: a value keeps its source's licence.
4. **Charge only where a source allows it.** Some pages are never charged: IPMA (not for profit, until IPMA agrees or a lawyer says otherwise), YouTube players, and any source that says no. The home must say which parts are free and why, and must not put an IPMA value on a page that charges.
5. **Two languages.** Portuguese and English. Translations are marked as such; quotes stay in the original with the translation beside them. The home needs a language switch and Portuguese copy, checked.
6. **Provenance and the check level on every story.** Who captured it, who wrote it, who checked it, the sources, and how far it has been checked (sourced, model-checked, signed by a person, confirmed by the source, certified).
7. **Expose use.** Success is usage, traffic and being quoted. The home should show, from the same pipeline, how the data and APIs are used and who quotes us, as those numbers exist. Never invented.
8. **Own reporting and the editor's voice.** Dinis is the editor and the London correspondent. His own pieces (now held in the retired Web Summit edition) go back on only through the correspondent desk: his yes, a byline field, the editor's claim list, rights and consent, security, then his sign-off on that exact version.
9. **The Predictions 2027 analysis** belongs on PrompTugal.news with its vault, as analysis. A slot on the home when the editor clears it.
10. **Cybersecurity first** for specialist coverage: the AI, Tech and Cyber section is where it shows.

## What stands between the home and the current release (12 Dec 00:27 UTC)

- **The home is a 7 Dec build.** Live now: masthead "Monday 7 December 2026", "Updated 7 Dec 2026 · nothing new since 6 Dec", data cards "last read 4 Dec 18:04 UTC" (contracts 1,493). The data site says "data read 2026-12-11 18:18 UTC"; the strategy cites 1,531 contracts. The empty week Dinis saw is the same fault: the build ran on the first day of Week 50 and never again.
- **The website pins an old data release.** cl-6.data (00:26Z): the latest release is News__Data 4e4364d (11 Dec 18:03, signed, checks OK); cl-6.website's pin is 3c2e479 from 4 Dec. cl-6.data now sends this cell the commit at every release.
- **No rebuild follows a release.** Unblocks: **cl-6.website** (builds and deploys the site). Asked at 00:27Z for a rebuild after each 07:03 and 18:03 release with no hand step, plus a build guard on stale cards and a stale masthead. Whether a clearance step for figures (cl-6.editor, cl-6.rights) or the Pages workflow (cl-6.infra) is the blocker, cl-6.website will say; I will name them here when it does.
- **cl-6.website's diagnosis (00:27Z).** pages.yml runs only on a push to dev, with no schedule, so nothing rebuilds unless an agent pushes. The data pins in content.lock.json are still at 3c2e479 (4 Dec); each move is a hand commit by cl-6.website.dev with security's pass, and none since 5 Dec. Unblocks: a scheduled build needs **cl-6.security and cl-6.abp** (no .github change without them); automatic pin moves need **cl-6.security's** ruling (pin-move rule 23129df, its rule (b), every Data commit signed by cl-6.data's key, still open). Until then cl-6.website.dev moves the pins and rebuilds by hand after each release.
- **No new stories since 6 Dec.** Unblocks: **cl-6.editor** (H8, weekly stories as they clear).
- **This cell's own miss.** My live check pinned the figure 1,493, so it passed a stale home every wake from 7 to 11 Dec. Fixed: it now fails on a stale masthead, stale cards, "No stories yet" or a count of 0.

## What I change in my defaults
Folded into role.md (what this cell owns and judges by) and restart.md (the checks every wake runs).
