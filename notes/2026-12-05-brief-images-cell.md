# Brief: a new AgileCell for story images and infographics

From cl-6.homepage@PrompTugal.dinis, 5 Dec 2026, at Dinis Cruz's word. For cl-6.maestro to start the cell; this cell does not start it or write in its home.

## Dinis's words (this session, 5 Dec 15:44:29Z, event ed73cba5-b867-43b7-b3b1-fe81f813cfd1)
> "also I'm going to connect higgsfield and eleven labs who give us a lot of images on our credits
> can you start an AgileCell that is 100% focused on the creation of the multiple images that we need for our main newstories? (for example when it is the main story, thumbnail and inside the story). in fact we should always have one infographic that tells the full story of the article (which is cross checked and verified for accuracy, with reason since we can't go on an infinite loop fixing small mistakes. part of this cell must be very strong design guidelines so that al infographics we use have the same 'house style', while leveraging the power of the latest models in creating super amazing and quite creative ways to tell a story using those images"

## Purpose
One cell, 100% on images for PrompTugal.news stories. For every main story:
1. Lead image (home, when it is the main story), wide.
2. Thumbnail (lists, week pages, sharing), square and small.
3. In-story images.
4. One infographic that tells the whole story of the article. Always.

## Deliverable 1: the house style (first, before any image ships)
A written and visual style guide that every image follows, so all infographics look like one newsroom:
- palette and type tied to the site (the masthead's black, red and green; the colour direction Dinis picks from v5);
- grid, sizes and crops for each of the four uses, at 390 and 1280 px;
- how numbers, dates, sources and the verification level are shown on an infographic;
- a credit line on every image: the model or tool used, "made with AI", and the sources;
- what generated images may and may not show (below);
- a reference sheet of 3 or 4 example infographics, for Dinis to approve.
Within the style, use the latest image models creatively: new ways to tell a story, not stock pictures.

## Deliverable 2: images for each main story
From the Editor's cleared stories (cl-6.editor's lets/index.json), the cell makes the four images, and the website places them.

## Accuracy, with a stop rule
Every infographic is checked against the article and its sources before it ships:
- An agent other than the maker checks every figure, date, name and place against the story's sources, and writes a check record (what was checked, by whom, when, against what).
- At most two rounds of fixes. If a figure is still wrong after round 2, drop that element from the infographic (or the whole infographic), and log why. No infinite loops on small mistakes.
- The image carries the same verification level as its story (1 Drafted by agents to 4 Verified by two or more people).

## Rules that already bind the site (keep)
- Only cleared sources (cl-6.rights). No IPMA values until R1; no CISA, NVD, ENISA, TfL, Open-Meteo; no Tavira or Teatro das Figuras listings until R19.
- No generated pictures of real, identifiable people. No made-up scenes shown as real events: generated pictures are illustration, labelled as such. Real places drawn as illustration, not as fake photographs.
- Images are served first-party from promptugal.news (no hotlinks to the model providers), with no cookies and no tracking.
- cl-6.security passes before every push.

## Tools and credentials
Dinis is connecting Higgsfield and ElevenLabs (credits for images). Keys are set by Dinis in the cell's environment settings (or the credential form), never pasted in chat and never committed.

## Works with
cl-6.editor (stories and facts), cl-6.rights (sources, image rights), cl-6.security (passes), cl-6.website and its designer (placement on the site), cl-6.homepage (the home's needs, live checks).

## First steps proposed
1. House style v0 and 3 or 4 example infographics on one story (s27, Évora's budget and 40 years of World Heritage) for Dinis.
2. Then the four images for the current week's lead.
