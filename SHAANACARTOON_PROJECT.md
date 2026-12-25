# ShaanaCartoon Video Workflow

This branch prepares OpenCut as the editing component for the **shaanacartoon** YouTube Shorts project.

## Channel output
- Format: vertical 9:16
- Resolution: 1080 x 1920
- Duration: 30–60 seconds
- Content: original 2D cartoon comedy
- Main characters: Chintu, Munni, Dadi, and Bholu
- Series hook: **Chintu Ka Plan**
- Recurring tagline: **Dadi Always Wins**
- Audience direction: keep dialogue and on-screen captions easy to follow for viewers in Indonesia and the Philippines.

## Intended production flow
1. Create an original short script with a clear gag and payoff.
2. Generate or assemble consistent character artwork and scene assets.
3. Record or synthesize narration and character dialogue.
4. Edit scenes to a 9:16 timeline; add captions, sound effects, and music with usage rights.
5. Export an MP4 at 1080 x 1920 and check audio, duration, captions, and playback.
6. Upload to YouTube only after the export passes the checks.

## OpenCut integration status
This repository is the upstream OpenCut codebase, forked into this account. The upstream README describes the project as an active rewrite. Its planned Editor API, plugin system, MCP server, headless rendering, and scripting tab should **not** be treated as available until implemented and verified.

This branch therefore records the channel workflow only. It does not claim that automatic cartoon generation, rendering, or YouTube publishing has been implemented.

## Next engineering milestones
- [ ] Verify the current web editor can run from a supported desktop development environment.
- [ ] Confirm timeline support for 9:16 projects and 1080 x 1920 export.
- [ ] Add reusable project presets for the channel.
- [ ] Add a repeatable caption, audio, and export quality-check workflow.
- [ ] Integrate a script/asset generator only through supported interfaces.
- [ ] Add YouTube publishing only through an authorized YouTube API workflow; never store account passwords or API secrets in source control.

## Important device limitation
The OpenCut source repository is a development project, not an iPhone-installable app package. Building or self-hosting it requires a supported development environment. Do not assume that forking the repository alone installs or runs the editor on an iPhone.

## Safety and maintenance
- Keep API keys, tokens, passwords, and private account data out of this repository.
- Keep this setup on the `shaanacartoon-setup` branch so the upstream-based `main` branch remains unchanged.
- Re-check upstream documentation before relying on features marked as planned.
