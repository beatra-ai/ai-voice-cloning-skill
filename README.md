# AI Voice Cloning Skill

English | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

> 👉 See also [AI Voiceover Generator Skill](https://github.com/beatra-ai/ai-voiceover-generator-skill)

Create a reusable personal or brand voice from a clean audio sample, give it a memorable name, and hear it in a short test reading, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Create a reusable personal or brand voice from a clean audio sample, give it a memorable name, and hear it in a short test reading. |
| **Models** | MiniMax Voice Clone, ElevenLabs Voice Clone, MiniMax Speech 2.8 HD, MiniMax Speech 2.8 Turbo, Doubao Seed TTS 3.0, Doubao Seed TTS 2.0, ElevenLabs v4 Turbo, ElevenLabs v4 |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. New Beatra accounts include 600 starter credits (no card required, non-expiring). One-time purchases with no auto-renewal: Starter $9.90 (17,000 credits, 30 days) or non-expiring top-up packs from $5 (7,500 credits). Paid steps run only when you ask for that render or approve its price card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

<p align="center"><img src="assets/cover.webp" width="800" alt="Abstract cover showing a single voice waveform passing through a ring and returning as a reusable layered voice. AI-generated with Beatra."></p>

*Abstract cover showing a single voice waveform passing through a ring and returning as a reusable layered voice. AI-generated with Beatra.*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`voice-cloning-studio`](skills/voice-cloning-studio) | [SKILL.md](skills/voice-cloning-studio/SKILL.md) | 0.3.6 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/voice-cloning-studio). Report issues there.

Also known as `ai-voice-cloning` (installed under the Beatra slug `voice-cloning-studio`).

## Install

Connect Beatra's remote MCP server directly (browser sign-in with standard MCP OAuth, or [device authorization](https://docs.beatra.ai/en/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill) on SSH/containers):

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp/voice
```

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/ai-voice-cloning-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/ai-voice-cloning-skill
claude plugin install voice-cloning-studio@ai-voice-cloning-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/ai-voice-cloning-skill
codex plugin add voice-cloning-studio@ai-voice-cloning-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/ai-voice-cloning-skill
copilot plugin install voice-cloning-studio@ai-voice-cloning-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/ai-voice-cloning-skill
```

As an Antigravity CLI plugin:

```bash
agy plugin install https://github.com/beatra-ai/ai-voice-cloning-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/ai-voice-cloning-skill voice-cloning-studio
```

Or clone this repository and copy `skills/voice-cloning-studio` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the voice-cloning-studio skill from https://github.com/beatra-ai/ai-voice-cloning-skill (folder skills/voice-cloning-studio), then follow its SKILL.md to connect my Beatra account.
```

Tested in clean-room CI: Antigravity CLI (2026-11-09).

## Examples

<p align="center"><img src="assets/cover.webp" width="800" alt="Abstract cover showing a single voice waveform passing through a ring and returning as a reusable layered voice. AI-generated with Beatra."></p>

[▶ Listen (MP3)](assets/sample.mp3)

*A 23-second synthetic preset-voice reading (first 8 seconds shown) was cloned into a reusable custom voice named Harbor Narrator, followed by an 11-second test reading in that new voice. AI-generated with Beatra.*

Ask your agent:

```text
Clone my own voice from ./sample.wav as 'My Studio Voice'. Let me hear it before I pay anything: use preview_first, then show me the activation price.
```

Prompt:

```text
Source script: Every harbor town keeps its own kind of morning. The fishing boats slip out before sunrise, the gulls argue over the pier, and the café on the corner props its door open to let the bread smell drift toward the water. By eight o'clock, the tide has turned, the ferry horn sounds twice, and the whole waterfront settles into an easy, unhurried rhythm.

Test reading script: Hello, and welcome back to the Lantern Lane course. In today's lesson, we'll plan a simple weekly routine, one small step at a time. Let's begin.
```

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Audio — A clean single-speaker sample of your own voice or your brand's voice | MP3, WAV | 10–300 s; up to 20 MB each |
| **Input** | Text — A display name for the voice and an optional test line | — | — |
| **Output** | Audio — A short test reading in the new named voice, kept for later narration | MP3 | — |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Uploads** — up to 100 MB per file; the per-model input limits below also apply
- **Voice cloning** — 2 models (MiniMax Voice Clone, ElevenLabs Voice Clone); sample 10–300 s, up to 20 MB; consent attestation required
- **Text to speech** — 6 models (MiniMax Speech 2.8 HD, MiniMax Speech 2.8 Turbo, Doubao Seed TTS 3.0, Doubao Seed TTS 2.0, ElevenLabs v4 Turbo, ElevenLabs v4); FLAC, MP3, OPUS, PCM, WAV; 101 languages; sample rates 8, 16, 22.05, 24, 32, 44.1 kHz; up to 10000 characters per request
  - Languages (ISO 639 codes): zh, yue, en, es, fr, ru, de, pt, ar, it, ja, ko, id, vi, tr, nl, uk, th, pl, ro, el, cs, fi, hi, bg, da, he, ms, fa, sk, sv, hr, fil, hu, no, sl, ca, nn, ta, af, am, as, ast, az, be, bn, bs, ceb, ckb, cy, et, fuv, gl, gu, ha, hy, ig, is, jv, ka, kam, kea, kk, km, kn, ky, lb, lg, ln, lo, lt, luo, lv, mi, mk, ml, mn, mr, mt, my, ne, nso, ny, oc, ory, pa, ps, sd, sn, sq, sr, sw, te, tg, umb, ur, uz, wo, xh, yo, zu

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Voice cloning 2; Text to speech 6 (MiniMax Voice Clone, ElevenLabs Voice Clone, MiniMax Speech 2.8 HD, MiniMax Speech 2.8 Turbo, Doubao Seed TTS 3.0, Doubao Seed TTS 2.0, ElevenLabs v4 Turbo, ElevenLabs v4) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## Preview retention, activation cost, and /v1 API reuse

- **Zero-credit preview (`preview_first`)**: A preview clone (`pending_activation`) costs **0 credits** to create and is kept for **3 days** (deleted automatically if not activated).
- **Activation & retention**: Activating a previewed voice costs **`7,270` credits** once; an activated voice stays on your account **until you delete it**.
- **Lowest-cost ways to activate**: A **`$5` non-expiring top-up pack (`7,500` credits)** already covers 1 full voice activation, or **`$9.90 Starter` (`17,000` credits, 30 days)** activates your voice and leaves **`9,730` credits** for dozens of narrated clips.
- **Automate via `/v1` REST API**: Reuse the same `voice_id` and credit balance in your own scripts and pipelines through the [Beatra `/v1` REST API](https://docs.beatra.ai/en/docs/api-reference?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill).

## What you get

- **A clean sample gives the voice a strong start** — Use one natural speaker with clear sound, little background noise, and a representative tone for a more useful reusable voice.
- **A voice with a name** — Give a successful voice a human name you will recognize when choosing narration for future episodes, lessons, and updates.
- **Listen before you expand** — When you are ready, create a short proof to review clarity, pacing, and tone before using the voice in a larger spoken project.

## Use cases

- **A creator's recognizable narrator** — Use one personal voice for channel introductions, explainers, episode updates, and recurring series.
- **A founder or brand voice** — Create a named voice from a clean sample for product stories, customer updates, and internal announcements.
- **A course or community host** — Keep lessons, welcome messages, and program updates connected by one familiar speaking voice.

## FAQ

### What makes a voice sample ready for cloning?

One person speaking naturally for 10 to 300 seconds, with clear sound, low background noise, little echo, and the tone you want in later narration.

### What should I avoid in the sample?

Music, other speakers, strong echo, and heavy background noise.

### Can I use the voice again later?

Yes. The named voice is saved for future narration, and any new script or delivery is read in it.

### How do I hear the new voice?

In a short MP3 test reading of a line you supply, so you can hear clarity, pace, pronunciation, and tone.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update voice-cloning-studio` or `gh skill update voice-cloning-studio`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill).

## Links

- Skill page — https://beatra.ai/skills/voice-cloning-studio?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)
