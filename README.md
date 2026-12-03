# Graphify – Shared codebase context for agents and humans

CSCI 4821 · Tech Showcase · Team04 · Finn Gidden, Sakif Khan, Abdullahi Abdoullah

[Graphify](https://github.com/Graphify-Labs/graphify) builds a knowledge graph of a codebase that both the developer and the coding agent read. We ran Graphify while using a video-clipping app ([RiceSuite](https://github.com/gidde032/ricesuite)) and paired each Graphify step with one step of the app.

## Deliverables

- [Demo video on MediaSpace](https://mediaspace.umn.edu/media/t/1_7wd6y7rt) (4:26, captions, no audio)
- [Slides (PDF)](Team04_Graphify_Slides.pdf)
- [Poster (PDF)](Team04_Graphify_Poster_36x48.pdf)

## The six Graphify steps

| # | Graphify step | Command | Step of the app |
|---|---|---|---|
| 1 | Locate the code | `graphify explain "YtDlpAcquirer"` | Download the YouTube video |
| 2 | Find the hubs | `graphify explain "BeatProfile"` | Transcribe and score moments |
| 3 | Trace a path | `graphify path "write_batch()" "pull_next_batch()"` | Pick a moment, send it to editing |
| 4 | Check the blast radius | `graphify affected "RenderRequest"` | Caption, crop to 9:16, render |
| 5 | Weigh inferred links | `graphify path "_write_handoff()" "pull_from_clipper()"` | Send the clip to posting |
| 6 | Find bridges and rules | `graphify explain "LocalGuard"` | Write captions and post |

## Notes

- All Graphify output comes from our own graph of the demo app (7,405 nodes, 17,230 edges, 261 communities). We ran the commands with graphify 0.9.110.
- The token savings are theoretical. Each step compares one `graphify query` (`--budget 1500`) with grepping a keyword and reading every matching non-test file.
