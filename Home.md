## What is StlJam?

[English](https://github.com/satang/stljam/blob/main/docs/guide.md) · [Español](https://github.com/satang/stljam/blob/main/docs/guide.es.md) · [Português (Brasil)](https://github.com/satang/stljam/blob/main/docs/guide.pt-BR.md) · [Français](https://github.com/satang/stljam/blob/main/docs/guide.fr.md) · [Deutsch](https://github.com/satang/stljam/blob/main/docs/guide.de.md) · [简体中文](https://github.com/satang/stljam/blob/main/docs/guide.zh-Hans.md)

StlJam is a local browser workspace for reviewing 3D parts and assemblies with an AI coding agent. Open an STL, 3MF, or self-contained GLB to identify where a wall needs to be thicker, a cavity needs clearance, or two parts should fit together.

## How a review works

1. Export a preview from the editable design and open it at a local review link. Your agent can publish it, or you can load models directly in the browser.
2. Isolate a part, cut a section, mark a point or region, and measure distances on the mesh. Each comment stores the view and its visual context.
3. Use **Add comment** to build your list and **Submit review** to send it as one batch. The submitted version closes for feedback. You can reopen the review to correct the batch.
4. The agent edits the CAD source and publishes a revision at the same link. Use **Compare** to see what changed and open the original comment to recover its saved view.

## Get started

- [Download the latest StlJam release](https://github.com/satang/stljam/releases/latest)
- [Quick start and gearbox demo](https://github.com/satang/stljam#quick-start)
- [Step-by-step user guide](https://github.com/satang/stljam/blob/main/docs/guide.md)
- [Connect Codex or Claude Code](https://github.com/satang/stljam#connect-an-agent)
- [Architecture and review lifecycle](https://github.com/satang/stljam/blob/main/docs/architecture.md)

## Origins and credits

[FrameJam](https://github.com/moritzkremb/framejam), created by [Moritz Kremb](https://github.com/moritzkremb), was the original inspiration for StlJam. FrameJam brings people and AI agents together to review and revise video. StlJam adapts that cycle to 3D design with feedback tied to geometry and a specific model revision.
