# Graphify Tech Showcase — Decision Record (Team04)

Ratified 2026-11-30. Scope: poster. Video and slides are decided after the print order is submitted. They must stay consistent with the printed poster.

## Assignment facts
- Team04, technology: Graphify (https://github.com/Graphify-Labs/graphify). Presentation: Thu Dec 10.
- Deliverables: MediaSpace video (unlisted), slides as PDF, poster as PDF (36″ wide × 48″ tall, portrait, team number shown). Optional: GitHub repo, extra files.
- Print: CSE IT, free. A request before 5pm is ready at 10:00am on the second business day after it. A revision needs a new request. Latest request for Thu Dec 3 pickup: Tue Dec 1, 4:59pm.

## Thesis
Graphify gives one map of a codebase to two readers: the developer and the coding agent. Each journey stage shows both, with equal weight:
- What Graphify explains to the user.
- What the agent gets: better context, fewer tokens, direct navigation.

## Demo journey
A YouTube URL (https://www.youtube.com/watch?v=EcGFp3mgRHY) becomes a posted clip through RiceSuite (https://github.com/gidde032/ricesuite).

| # | What you see (RiceSuite) | What Graphify shows you | What the agent gets |
|---|---|---|---|
| 1 | Search tab: paste URL, download progress | `explain "YtDlpAcquirer"` | "Where does RiceSuite download YouTube media?" → `query` |
| 2 | Scored moment cards | God node `BeatProfile`, scoring community | "How are clips scored?" → `query` |
| 3 | Review: Select, Send selected → RiceClipper | `query "handoff batch"` finds writer and pickup | "What happens when I click Send?"; limitation: `path` cannot link them |
| 4 | Clipper editor: captions, 9:16 crop, render | God nodes `RenderRequest`, `render()` | "Where is the 9:16 crop computed?" → `explain` |
| 5 | Send to RicePoster, Pull from Clipper | `path` goes through shared settings only; INFERRED false positives | "Can Clipper post directly?" → rationale nodes (no-posting rule) |
| 6 | Post tab: captions, queue, post (mock) | `LocalGuard`, top cross-pillar bridge (betweenness 0.088) | "What keeps RiceSuite local and stops auto-posting?" |

## Graph
- Use the docs-pass graph from Finn's machine: 7,405 nodes, 17,230 edges, 261 communities. Docs scope: root SPEC/ADR plus each pillar's SPEC, ADR and README.
- The docs pass did not link the file handoffs. Use the code-plus-docs graph with a limitations beat.
- Limitations to show:
  1. File handoffs between pillars are invisible.
  2. Some INFERRED edges are false links caused by shared names (Clipper tests "call" Poster `.run()`).
  3. 1,285 dangling edges.
  4. graph.html collapses graphs over 5,000 nodes into community nodes (261).

## Poster
- Built on a Design canvas at 3456×4608 px (36×48 in), exported as PDF.
- Layout: the journey runs down the page. Each stage is a row with three panels: What you see / What Graphify shows you / What the agent gets.
- Fixed sections: a header (placeholder title and names, Team04, QR codes), a "How Graphify builds the graph" strip, and a footer with results and limitations.
- Graph images: a graph.html screenshot as the hero, plus a vector SVG for each stage, rendered from graph.json in one style with that stage's nodes highlighted.
- Token numbers: a theoretical number per stage (graph answer size compared with the size of the files a grep search opens), labeled theoretical. Footer: public benchmarks and `graphify benchmark` (425× compared with reading the whole repo). No measured agent test.
- Style: light background in RiceSuite's slate palette (rice grey #AEB3B6, charcoal #3B4044, ink #04060A). Graph community colors are the only accents.
- QR codes: showcase repo (https://github.com/gidde032/graphify-showcase), Graphify, RiceSuite.
- Title and names: placeholders until Finn decides. Working title: "Graphify: One Map for You and Your Agent."

## Capture
- A Claude Code agent on Finn's Mac drives RiceSuite's web UI with Playwright. It takes 2× screenshots, records video, and saves the output of each graphify command.
- The run uses separate temporary data folders and POST_MODE=mock. The real post to a test account happens in the final video take.

## Open (after print)
- Video structure, length, narration; slide outline; final title and names; real-post take.
