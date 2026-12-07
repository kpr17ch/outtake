<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/logo-light.png">
    <img src="docs/logo-light.png" alt="outtake" width="380">
  </picture>
</p>

<h3 align="center">Describe the edit. An AI agent cuts it.</h3>

<p align="center">
  Agentic video editing: chat with a coding agent that cuts, captions, animates and sound-designs your footage<br>
  through an FFmpeg MCP server, Remotion, ElevenLabs and Replicate.
</p>

<p align="center">
  <a href="https://www.creators-ecosystem.de/de/blog/cursor-hackathon-heilbronn-2026-de"><img alt="2nd place, Cursor Hackathon Heilbronn 2026" src="https://img.shields.io/badge/Cursor_Hackathon_Heilbronn_2026-2nd_place-C0C0C0?style=flat-square"></a>
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-FastMCP-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Model Context Protocol" src="https://img.shields.io/badge/MCP-FFmpeg_tools-1f2328?style=flat-square&logo=modelcontextprotocol&logoColor=white">
  <img alt="Remotion 4" src="https://img.shields.io/badge/Remotion-4-0B84F3?style=flat-square">
  <img alt="Agent: Cursor CLI or Claude Code" src="https://img.shields.io/badge/agent-Cursor_CLI_%7C_Claude_Code-6e40c9?style=flat-square">
</p>

> 🥈 **2nd place at the [Cursor Hackathon Heilbronn](https://www.creators-ecosystem.de/de/blog/cursor-hackathon-heilbronn-2026-de) (March 2026).**
> Built over one hackathon weekend by a team of three. The idea back then: *Cursor, but for video editing*. Today a lot of people edit video like this with coding agents; Outtake was an early, working take on it.

<!-- Demo: add docs/demo.gif here once a screen recording exists. -->

## Why

Video editors are built around timelines and menus. Outtake turns editing into a conversation: you drop footage into a session, mark a range on the timeline if you want, and tell the agent what you need. The agent probes the material, looks at frames, proposes a cut plan, and then does the work with real tools: frame-accurate FFmpeg cuts over MCP, word-level transcription, animated captions and motion graphics rendered with Remotion, AI sound effects and generated B-roll. Results land in the session's media bin and load straight into the preview, so you can watch, refine and ask for the next change.

## How it works

```mermaid
flowchart TB
    user(["You"]) -->|"prompt · @files · In/Out selection"| chat["Chat panel<br/>(Next.js app)"]
    chat -->|"POST /api/chat"| route["Chat route<br/>adds system prompt,<br/>workspace + editor context"]
    route -->|"spawns CLI in session workspace"| agent{{"Agent<br/>Cursor Agent CLI (default) or Claude Code"}}
    agent -.->|"stream-json → SSE<br/>replies + tool calls"| chat

    subgraph tools[" "]
        ffmpeg["FFmpeg MCP server<br/>probe · scan_scenes · check_frame<br/>cut · concat · transcode · mix_sfx"]
        scribe["ElevenLabs Scribe v2<br/>word-level transcription"]
        remotion["Remotion<br/>animated subtitles<br/>motion graphics"]
        sfx["ElevenLabs<br/>text-to-SFX"]
        gen["Replicate<br/>Wan 2.6 text/image-to-video"]
    end

    agent -->|"MCP over HTTP :8100"| ffmpeg
    agent -->|"Bash"| scribe
    agent -->|"Bash"| remotion
    agent -->|"Python"| sfx
    agent -->|"Python"| gen
    scribe -->|"word timings"| remotion

    ffmpeg & remotion & sfx & gen --> out[("Session workspace<br/>output/")]
    out -->|"polled, new videos auto-load"| preview["Media bin · preview · timeline<br/>(Next.js app)"]
```

1. **Chat with context.** Every message carries the active video, its FPS and duration, an optional In/Out selection (`I` / `O` keys, frame-accurate) and any files referenced with `@`. The route turns this into an explicit workspace block in the prompt, so "cut this part" means exactly the marked frames.
2. **The agent is a real CLI.** `/api/chat` spawns the Cursor Agent CLI (or Claude Code with `OUTTAKE_AGENT_BACKEND=claude`) in the session's isolated workspace and streams its `stream-json` output to the browser over SSE. A small adapter maps Cursor's tool-call events to the same format the UI uses for Claude Code, and the agent session ID is stored so follow-up messages resume the same conversation.
3. **Tools, not text.** `SYSTEM_PROMPT.md` gives the agent an editing workflow (analyze first, show a cut plan, execute, verify) and routes each job to the right tool: the FFmpeg MCP server for cuts and analysis, Remotion for captions and motion graphics, ElevenLabs for transcription and sound effects, Replicate for generated clips. Raw `ffmpeg` via Bash is the fallback for filters the MCP tools do not cover, such as loudness normalization.
4. **Back to the editor.** All results are written to `sessions/<id>/workspace/output/`. The media bin polls the workspace and switches the preview to new agent output; sources the browser cannot play (10-bit, 4:2:2/4:4:4, wider or taller than 1920 px) get a cached H.264 proxy for playback.

## Features

| Area | What it does | Built with |
|------|--------------|------------|
| Conversational editing | Chat panel with streamed agent replies and compact tool-call view, `@`-mentions for workspace files | Next.js 16, React 19, SSE |
| Pluggable agent backend | Cursor Agent CLI by default, Claude Code via one env var; sessions resume across messages | `agent` / `claude` CLI, `stream-json` |
| Editor context | Media bin with drag & drop upload, preview with frame stepping, V1/A1 timeline, In/Out markers sent to the agent as exact frames and timecodes | React, `ffprobe` |
| Footage analysis | Metadata probe, scene-change detection with scores, single-frame visual checks the agent can look at | FFmpeg MCP (`probe_media`, `scan_scenes`, `check_frame`) |
| Cutting and export | Cut, concatenate, transcode with `preview` / `social` / `high_quality` presets, extract audio, thumbnails, burn-in SRT; all outputs browser-ready H.264/AAC | FFmpeg MCP (Python, FastMCP) |
| Animated subtitles | Word-level transcription, timing patches, word-by-word caption overlay | ElevenLabs Scribe v2 + Remotion `SubtitleJobPreview` |
| Motion graphics | Liquid wave transition, kinetic typography, keyword emphasis, animated clapperboard | Remotion `OuttakeMotion` |
| Sound effects | Generate SFX from a text description and mix it in at chosen timestamps | ElevenLabs text-to-SFX + `mix_sfx` MCP tool |
| AI video generation | Text-to-video and image-to-video clips (5/10/15 s, 720p/1080p) | Replicate Wan 2.6 |
| Sessions | Isolated `input/` + `output/` workspace per session, persisted on disk | Next.js API routes |

## Example prompts

```text
What's in @interview.mp4? Find the scene changes and suggest a 60-second cut.
Remove the dead air and the "uhm"s, keep a small buffer at every cut.
Add animated word-by-word subtitles to this video.
Turn the selected part into a motion-graphics moment with kinetic typography.
Generate a soft whoosh and put it on every scene change.
Generate a 5-second 16:9 B-roll shot: slow dolly-in on a rainy neon street.
Normalize the audio to -14 LUFS and export it with the social preset.
```

The agent answers in the language you write in, and it shows a cut plan for approval before it executes larger edits.

## Quick start

**Requirements:** Node.js 20+, Python 3.10+, FFmpeg (`ffmpeg` and `ffprobe` on your `PATH`), the [Cursor Agent CLI](https://cursor.com/cli) or [Claude Code](https://code.claude.com/docs), and API keys for the services you want to use.

```bash
git clone https://github.com/kpr17ch/outtake.git
cd outtake

# 1. Agent CLI (default backend)
curl https://cursor.com/install -fsSL | bash

# 2. Dependencies
npm install                        # Remotion + ElevenLabs SDK (project root)
(cd app && npm install)            # Next.js web app
pip install elevenlabs replicate   # Python deps for the SFX and video-generation skills

# 3. Keys
cp .env.example .env               # ELEVENLABS_API_KEY (used when you run the pipeline from the root)
printf 'CURSOR_API_KEY=...\nELEVENLABS_API_KEY=...\n' > app/.env   # passed on to the agent and its tools
cp skills/video-gen/.env.example skills/video-gen/.env   # REPLICATE_API_TOKEN (optional)

# 4. Run: FFmpeg MCP server on :8100 + web app on http://localhost:3000
./scripts/start.sh
```

`scripts/start.sh` creates a virtualenv for the MCP server on first run, starts it with `WORKSPACE_ROOT` set to the project root, then starts the Next.js dev server. To run the pieces separately, start the MCP server with `WORKSPACE_ROOT=$(pwd) python services/ffmpeg_mcp/server.py` from the project root (it only accepts paths inside `WORKSPACE_ROOT`) and `npm run dev` in `app/`.

> [!WARNING]
> Outtake is a local prototype. The agent runs with tool approval disabled (`--force` for Cursor, `--dangerously-skip-permissions` for Claude Code), so it can execute shell commands in your project without asking. Run it on your own machine and footage only.

### Environment variables

| Variable | Where | Purpose |
|----------|-------|---------|
| `CURSOR_API_KEY` | `app/.env` | Authenticates the Cursor Agent CLI |
| `OUTTAKE_AGENT_BACKEND` | `app/.env` | `cursor` (default) or `claude` |
| `CURSOR_AGENT_MODEL` | `app/.env` | Optional model override for the Cursor backend |
| `CURSOR_AGENT_BIN` / `CLAUDE_BIN` | `app/.env` | CLI binary names (default `agent` / `claude`) |
| `CLAUDE_MODEL` | `app/.env` | Model for the Claude Code backend (default `claude-opus-4-6`) |
| `ELEVENLABS_API_KEY` | `app/.env` and `.env` | Transcription (Scribe v2) and sound effects |
| `REPLICATE_API_TOKEN` | `skills/video-gen/.env` or environment | AI video generation (Wan 2.6) |
| `WORKSPACE_ROOT` | MCP server environment | Root directory the FFmpeg MCP server may read and write (set by `start.sh`) |

Everything in `app/.env` is inherited by the agent process, so keys placed there are also visible to the tools the agent runs. With the Claude backend, `ANTHROPIC_API_KEY` is removed from that environment so Claude Code uses its own login.

## Project structure

```text
outtake/
├── app/                      Next.js editor: chat, media bin, preview, timeline
│   └── src/app/api/          chat (spawns the agent, SSE), sessions, upload, workspace + proxy transcoding
├── services/
│   ├── ffmpeg_mcp/           FFmpeg MCP server (FastMCP over HTTP, port 8100)
│   ├── engine-proxy/         MCP proxy that records tool calls as undoable operations (not wired into the app yet)
│   └── core-runtime/         Edit core: typed operations, snapshot undo/redo, SQLite + content-addressed storage, pytest suite
├── src/                      Remotion compositions: SubtitleJobPreview, OuttakeMotion
├── skills/
│   ├── sound-effects/        ElevenLabs SFX reference and prompt templates
│   └── video-gen/            Replicate Wan 2.6 CLI helper
├── transcribe-pipeline.mjs   ElevenLabs Scribe v2 → aligned word timings → caption render
├── SYSTEM_PROMPT.md          Agent instructions injected at runtime
├── CLAUDE.md                 Agent instructions variant for Claude Code
├── scripts/start.sh          Starts MCP server + web app
└── archive/                  Legacy shell scripts from before the MCP switch
```

## Team

Built at the Cursor Hackathon Heilbronn 2026 by

- **Kai Perich** ([@kpr17ch](https://github.com/kpr17ch))
- **Daniel Trebis**
- **David Perich** ([@freedave111](https://github.com/freedave111))

Write-up of the event: https://www.creators-ecosystem.de/de/blog/cursor-hackathon-heilbronn-2026-de

## Roadmap and ideas

This is a hackathon prototype, not a finished product. Things we would do next:

- Connect `engine-proxy` and `core-runtime` to the app, so every agent edit becomes a versioned, undoable operation
- Real multi-clip timeline editing in the UI (today the timeline shows the active clip with In/Out markers)
- Live Remotion preview of captions and motion graphics before rendering
- One-command setup (Docker Compose for the MCP server and app) and a recorded demo

## License

MIT
