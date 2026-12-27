# AI Voice Cloning Skill

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

> 👉 也看看 [AI Voiceover Generator Skill](https://github.com/beatra-ai/ai-voiceover-generator-skill)

用干净的语音样本创建可复用的个人或品牌声音，为音色命名，并通过短句试听清晰度、节奏与语气，在 Claude Code、Cursor、Codex、Windsurf、Cline 或 OpenClaw 里直接完成。

> [!IMPORTANT]
> 生成需要 [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill) 账号并消耗积分，安装本身不收费。

| 问题 | 回答 |
| --- | --- |
| **能做什么** | 用干净语音样本创建可复用的个人或品牌声音，为音色命名，并通过短句试听清晰度、节奏与语气。 |
| **底层模型** | MiniMax Voice Clone、ElevenLabs Voice Clone、MiniMax Speech 2.8 HD、MiniMax Speech 2.8 Turbo、Doubao Seed TTS 3.0、Doubao Seed TTS 2.0、ElevenLabs v4 Turbo、ElevenLabs v4 |
| **运行要求** | Python 3.10+，以及能加载 `SKILL.md` 的 Agent |
| **费用** | 安装免费。Beatra 新账号赠送 600 初始积分（不过期）。支持单次购买、不自动续费（国际站 Starter $9.90 含 17,000 积分/30 天，加量包 $5 起永不过期；中国站 ¥29 起）。仅在你明确要求该次生成或批准确认卡后才扣费。 |
| **支持的 Agent** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/cover.webp" width="800" alt="抽象封面：一条人声波形穿过光环，化作可重复使用的多层声线。由 Beatra AI 生成。"></p>

*抽象封面：一条人声波形穿过光环，化作可重复使用的多层声线。由 Beatra AI 生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`voice-cloning-studio`](skills/voice-cloning-studio) | [SKILL.md](skills/voice-cloning-studio/SKILL.md) | 0.3.6 |

本仓库由 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/voice-cloning-studio) 自动发布，问题请到那里反馈。

该 Skill 也常被称为 `ai-voice-cloning`（安装名为 `voice-cloning-studio`）。

## 安装

直接连接 Beatra 远程 MCP 服务（支持标准 MCP OAuth 浏览器登录授权，SSH/容器环境可用[设备码连接](https://docs.beatra.cn/zh/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp/voice
```

使用 [`skills`](https://skills.sh) CLI：

```bash
npx skills add beatra-ai/ai-voice-cloning-skill
```

作为 Claude Code 插件：

```bash
claude plugin marketplace add beatra-ai/ai-voice-cloning-skill
claude plugin install voice-cloning-studio@ai-voice-cloning-skill
```

作为 Codex 插件：

```bash
codex plugin marketplace add beatra-ai/ai-voice-cloning-skill
codex plugin add voice-cloning-studio@ai-voice-cloning-skill
```

作为 GitHub Copilot CLI 插件：

```bash
copilot plugin marketplace add beatra-ai/ai-voice-cloning-skill
copilot plugin install voice-cloning-studio@ai-voice-cloning-skill
```

作为 Gemini CLI 扩展：

```bash
gemini extensions install https://github.com/beatra-ai/ai-voice-cloning-skill
```

作为 Antigravity CLI 插件：

```bash
agy plugin install https://github.com/beatra-ai/ai-voice-cloning-skill
```

使用 GitHub CLI：

```bash
gh skill install beatra-ai/ai-voice-cloning-skill voice-cloning-studio
```

也可以克隆本仓库，把 `skills/voice-cloning-studio` 复制到 `~/.claude/skills/`（Claude Code）、`~/.cursor/skills/`（Cursor）、`~/.agents/skills/`（Codex）、`~/.codeium/windsurf/skills/`（Windsurf）、`~/.cline/skills/`（Cline）或 `~/.openclaw/skills/`（OpenClaw）。

或者把下面这段话发给你的 Agent：

```text
从 https://github.com/beatra-ai/ai-voice-cloning-skill 安装 voice-cloning-studio skill（目录 skills/voice-cloning-studio），然后按它的 SKILL.md 连接我的 Beatra 账号。
```

干净环境实测通过：Antigravity CLI (2026-11-09)。

## 效果示例

<p align="center"><img src="assets/cover.webp" width="800" alt="抽象封面：一条人声波形穿过光环，化作可重复使用的多层声线。由 Beatra AI 生成。"></p>

[▶ 试听（MP3）](assets/sample.mp3)

*用一段 23 秒的合成预设音色朗读（此处截取前 8 秒）克隆出名为 Harbor Narrator 的可复用自定义音色，随后是用新音色做的 11 秒试读。由 Beatra AI 生成。*

在你的 Agent 里这样说：

```text
把 ./harbor-sample.mp3 里的声音克隆成一个可以反复使用的音色，命名为 Harbor Narrator，然后用它读这句测试词：“The lighthouse keeps its own hours, and so does the tide.”
```

提示词：

```text
Source script: Every harbor town keeps its own kind of morning. The fishing boats slip out before sunrise, the gulls argue over the pier, and the café on the corner props its door open to let the bread smell drift toward the water. By eight o'clock, the tide has turned, the ferry horn sounds twice, and the whole waterfront settles into an easy, unhurried rhythm.

Test reading script: Hello, and welcome back to the Lantern Lane course. In today's lesson, we'll plan a simple weekly routine, one small step at a time. Let's begin.
```

## 输入与输出

| | 类型 | 格式 | 规格 |
| --- | --- | --- | --- |
| **输入** | 音频：一段单人清晰录音，是你自己或品牌的声音 | MP3、WAV | 10–300 秒；单个文件最大 20 MB |
| **输入** | 文本：音色名称，以及可选的一句试听文案 | — | — |
| **输出** | 音频：用新音色读的一段短试听，音色保留用于之后的旁白 | MP3 | — |

## 技术规格与输出限制

截至 2026-12-09。实时列表：https://docs.beatra.ai/zh/docs/models

- **上传** — 单个文件最大 100 MB；同时适用下方各模型的输入限制
- **声音克隆** — 2 个模型（MiniMax Voice Clone、ElevenLabs Voice Clone）；样本 10–300 秒，最大 20 MB；需提交授权声明
- **语音合成** — 6 个模型（MiniMax Speech 2.8 HD、MiniMax Speech 2.8 Turbo、Doubao Seed TTS 3.0、Doubao Seed TTS 2.0、ElevenLabs v4 Turbo、ElevenLabs v4）；FLAC、MP3、OPUS、PCM、WAV；101 种语言；采样率 8、16、22.05、24、32、44.1 kHz；单次最多 10000 字符
  - 语言（ISO 639 代码）：zh, yue, en, es, fr, ru, de, pt, ar, it, ja, ko, id, vi, tr, nl, uk, th, pl, ro, el, cs, fi, hi, bg, da, he, ms, fa, sk, sv, hr, fil, hu, no, sl, ca, nn, ta, af, am, as, ast, az, be, bn, bs, ceb, ckb, cy, et, fuv, gl, gu, ha, hy, ig, is, jv, ka, kam, kea, kk, km, kn, ky, lb, lg, ln, lo, lt, luo, lv, mi, mk, ml, mn, mr, mt, my, ne, nso, ny, oc, ory, pa, ps, sd, sn, sq, sr, sw, te, tg, umb, ur, uz, wo, xh, yo, zu

## 为什么用 Beatra，而不是直接调用模型 API

- **一个账号用到本 skill 的全部模型** — 声音克隆 2；语音合成 6（MiniMax Voice Clone、ElevenLabs Voice Clone、MiniMax Speech 2.8 HD、MiniMax Speech 2.8 Turbo、Doubao Seed TTS 3.0、Doubao Seed TTS 2.0、ElevenLabs v4 Turbo、ElevenLabs v4）（截至 2026-12-09），一次 Beatra 登录即可使用，不必分别管理各家模型的 key。
- **花不花钱由你决定** — 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费。
- **先策划，再生成** — skill 先帮你规划、指导和检查，再在 Beatra 上生成。
- **文件可以核验** — `skills/` 下的每个文件都与 cdn.beatra.ai 上的发布归档逐字节一致，每次推送前用 SHA-256 校验；另外只多一个 `install-source.json`，标明这份来自 GitHub。
- **更新由你掌控** — 不含自更新程序；用安装时的工具更新。
- **在你的 Agent 里运行** — Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw。

## 试听保留期、激活费用与 /v1 API 复用

- **先听再付（`preview_first`）**：零积分生成的试听克隆音色（`pending_activation`）在账号内保留 **3 天**，未激活到期自动清理。
- **激活与保留**：确认试听满意后，单次激活消耗 **`7,270` 积分**；激活成功后该音色**一直保留在你的账号中，直到你主动删除为止**。
- **低门槛充值方案**：国际站 **`$5` 加量包（`7,500` 积分，永不过期）已足够激活 1 个专属音色**；或选择 **`$9.90 Starter`（`17,000` 积分，30 天有效），激活后仍剩 `9,730` 积分**可继续合成数十段配音（中国站支持 ¥29 起单次购买）。
- **自动化流水线复用**：激活后的 `voice_id` 可直接在 [Beatra `/v1` REST API](https://docs.beatra.cn/zh/docs/api-reference?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill) 中调用，与 Agent 共享同一积分余额。

## 你能得到什么

- **干净样本带来更好的声音起点** — 选择单人自然说话、背景安静、回声较少且语气有代表性的录音，方便创建更实用的可复用音色。
- **给声音取一个认得出的名字** — 为成功创建的音色命名，之后为节目、课程和更新选择旁白时更容易找到它。
- **先听短句，再决定下一步** — 准备好时，用一段简短口播检查清晰度、节奏和语气，再用到更大的内容项目里。

## 适用场景

- **创作者的固定旁白** — 为频道开场、讲解视频、节目更新和系列内容保留一个熟悉的个人声音。
- **创始人或品牌声音** — 用干净样本创建有名字的音色，用于产品故事、客户更新和内部通知。
- **课程与社群主持人** — 让课程讲解、欢迎词和活动更新都由同一个熟悉的声音表达。

## 常见问题

### 什么样的录音适合声音克隆？

一个人自然说话、10 到 300 秒、声音清楚、背景噪音低、回声少，语气接近以后旁白想要的感觉。

### 录音里要避开什么？

音乐、其他人声、明显回声和很重的背景噪音。

### 以后还可以继续使用这个音色吗？

可以。这个有名字的音色会保存下来，之后的新文案和不同的读法都能用它来读。

### 怎样试听刚做好的音色？

用你给的一句短文案读一段 MP3 试听，听清晰度、读音、节奏和语气。

## 更新与安全

自 2026 年 10 月的版本起，本 skill 不再包含自更新程序：它只运行你安装的文件，从不自行替换。
请用安装时的工具更新——`npx skills update voice-cloning-studio` 或 `gh skill update voice-cloning-studio`。
详见 skill 内的 `references/updates-and-security.md`。

## 许可证

本仓库的 Skill 文件（`SKILL.md`、参考文档和脚本）与本 README 采用 [MIT-0](LICENSE) 许可：可自由使用、修改和再分发，包括商用，无需署名。

内容生成在 Beatra 云端完成，适用 [Beatra 服务条款](https://www.beatra.cn/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill)。

## 相关链接

- Skill 详情页 — https://www.beatra.cn/skills/voice-cloning-studio?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill
- 官网 — https://www.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill
- 文档 — https://docs.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-voice-cloning-skill
- 控制台 — https://console.beatra.cn
- 给 AI Agent 读的说明 — https://www.beatra.cn/llms.txt （索引）· https://www.beatra.cn/llms-full.txt （全部 skill 合成一个文件）

- 微信小程序 — 国内用户微信扫码使用

<img src="assets/beatra-mini-program-qr.jpg" alt="Beatra 微信小程序码" width="160">
