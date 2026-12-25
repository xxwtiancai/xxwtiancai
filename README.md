# Hi, I’m Xiongwei Xiao 👋

I’m an **AI engineer at Tencent**. I build **agent harnesses** for coding and computer use. I’m interested in how agents decide what to remember, which tools to use and when to ask for help.

I’ve worked on memory and context in [Qwen Code](https://github.com/QwenLM/qwen-code), sandbox SDKs in [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) and voice control in [StarDive](https://github.com/starixs/StarDive). I also maintain [nanoRSI](https://github.com/xxwtiancai/nanoRSI), where I study how agents can improve their own harnesses.

[🎓 Scholar](https://scholar.google.com/citations?user=DkE_w7wAAAAJ) · [✉️ Email](mailto:xiongweixiao@foxmail.com) · [🔀 32 merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Axxwtiancai+-user%3Axxwtiancai&type=pullrequests)

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/harbour-960.webp">
  <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/harbour-1440.webp" width="100%" alt="An engineer and a small robot overlooking Victoria Harbour at dusk">
</picture>

## 🔭 What I work on

- 🧠 **Memory & context engineering** · Deciding what to retain across sessions and retrieve for each task.
- 🖥️ **Computer use** · Turning voice and screen input into actions people can review and approve.
- 🧩 **Multi-agent systems** · Scheduling work, loading Skills on demand and connecting tools through MCP.
- 🧬 **Recursive self-improvement** · Testing changes to an agent’s instructions with the model held fixed.

<p>
  <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/badges/python.svg" alt="Python">
  <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/badges/typescript.svg" alt="TypeScript">
  <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/badges/go.svg" alt="Go">
  <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/badges/kotlin.svg" alt="Kotlin">
  <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/badges/javascript.svg" alt="JavaScript">
  <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/badges/docker.svg" alt="Docker">
  <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/badges/git.svg" alt="Git">
  <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/badges/mcp.svg" alt="MCP">
</p>

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/xxwtiancai/nanoRSI"><img width="100%" src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/nanorsi.webp" alt="The nanoRSI robot studying a blueprint of itself"></a>
<h3><img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/nanorsi.webp" width="24" align="absmiddle" alt=""> <a href="https://github.com/xxwtiancai/nanoRSI">nanoRSI</a></h3>
<p>A lab for recursive self-improvement (RSI) with a fixed model and an editable harness.</p>
<a href="https://github.com/xxwtiancai/nanoRSI/tree/main/examples/results/harness2-lab-nanorsi">Results</a> · <a href="https://github.com/xxwtiancai/nanoRSI/tree/main/docs/research/notes">Notes</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/xxwtiancai/action-anything"><img width="100%" src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/action-anything.webp" alt="A robotic hand confirming a browser action"></a>
<h3><a href="https://github.com/xxwtiancai/action-anything">ActionAnything</a></h3>
<p>A browser agent runtime with policy checks, human approval and replayable traces.</p>
<a href="https://github.com/xxwtiancai/action-anything#quick-start">Dry run</a> · <a href="https://github.com/xxwtiancai/action-anything">Source</a>
</td>
</tr>
</table>

> **OpenAI** sponsored six months of ChatGPT Pro through [Codex for Open Source](https://openai.com/form/codex-for-oss/). I’ll use Codex to develop and test **nanoRSI**.

## 🛠️ Open source contributions

### Computer Use

<img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/stardive.webp" width="26" align="absmiddle" alt=""> **[StarDive](https://github.com/starixs/StarDive)** &nbsp; `4 merged` &nbsp; Voice control & screen streaming

- Improved [voice intent detection](https://github.com/starixs/StarDive/pull/276) and sent ambiguous commands like [“open the folder”](https://github.com/starixs/StarDive/pull/274) to the planner.
- Fixed [frame timing](https://github.com/starixs/StarDive/pull/282) and [decoded smaller JPEGs](https://github.com/starixs/StarDive/pull/280) for screen previews to avoid resizing full-resolution frames.

<img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/mini.webp" width="24" align="absmiddle" alt=""> **[MiniSkydive](https://github.com/MiG-NJU/MiniSkydive)** &nbsp; `Open PRs` &nbsp; [Action parsing](https://github.com/MiG-NJU/MiniSkydive/pull/103) · [Repeated scrolling](https://github.com/MiG-NJU/MiniSkydive/pull/101) · [Screenshot retention](https://github.com/MiG-NJU/MiniSkydive/pull/94)

### Coding agents & infrastructure

<img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/qwen.svg" width="24" align="absmiddle" alt=""> **[Qwen Code](https://github.com/QwenLM/qwen-code)** &nbsp; `12 merged` &nbsp; Memory, context & MCP

- Added [warnings for missing MCP dependencies](https://github.com/QwenLM/qwen-code/pull/17323) when a skill loads. Added [opt-in MCP elicitation hooks](https://github.com/QwenLM/qwen-code/pull/17358), disabled by default in the CLI.
- Kept [background turns separate during ACP replay](https://github.com/QwenLM/qwen-code/pull/21848) and [counted token usage](https://github.com/QwenLM/qwen-code/pull/22337) for calls that finished after timeout.
- Decoupled CLI output from [memory updates](https://github.com/QwenLM/qwen-code/pull/13885). Reused the [compression cache](https://github.com/QwenLM/qwen-code/pull/15318) across equivalent settings.
- Exposed [token limits](https://github.com/QwenLM/qwen-code/pull/16632) on truncated writes and cached [gitignore rules](https://github.com/QwenLM/qwen-code/pull/21845) across directories.

<img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/sandbox.svg" width="24" align="absmiddle" alt=""> **[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)** &nbsp; `7 merged` &nbsp; SDKs

- Made the Go SDK [report 401 and 403 errors immediately](https://github.com/opensandbox-group/OpenSandbox/pull/4145) during default readiness checks.
- Fixed API key handling in [Python](https://github.com/opensandbox-group/OpenSandbox/pull/4108), [Go](https://github.com/opensandbox-group/OpenSandbox/pull/2764), [Kotlin](https://github.com/opensandbox-group/OpenSandbox/pull/2375) and [C#](https://github.com/opensandbox-group/OpenSandbox/pull/2372). Kept credentials off [cross-origin redirects](https://github.com/opensandbox-group/OpenSandbox/pull/2183) in C#.
- Released [JavaScript interpreter streams](https://github.com/opensandbox-group/OpenSandbox/pull/2179) when callers stop reading early.

<img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/momo.webp" width="26" align="absmiddle" alt=""> **[MOMO CODE](https://github.com/momozi1996/momo-code)** &nbsp; `6 merged` &nbsp; Scheduling & Skills

- [Scheduled ready tasks](https://github.com/momozi1996/momo-code/pull/12) as soon as a worker was free and added [repeat trials](https://github.com/momozi1996/momo-code/pull/13) to catch unreliable skills.

<img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/openhands.svg" width="24" align="absmiddle" alt=""> **[OpenHands SDK](https://github.com/OpenHands/software-agent-sdk)** &nbsp; `1 merged` &nbsp; Reliability

- Retried [empty model responses](https://github.com/OpenHands/software-agent-sdk/pull/6178) before they could make an agent appear stuck.

🔌 **MCP** &nbsp; `Open PRs` &nbsp; [OpenSandbox pause/resume](https://github.com/opensandbox-group/OpenSandbox/pull/4143) · [OpenHands resources](https://github.com/OpenHands/software-agent-sdk/pull/6196)

## 📊 GitHub activity

<a href="https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Axxwtiancai+-user%3Axxwtiancai&amp;type=pullrequests">
<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/merges-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/merges.svg" alt="32 merged PRs across 6 public repositories through December 25, 2026. October 10, November 8, December 14.">
</picture>
</a>

<details>
<summary>All 32 merged PRs by repository</summary>

- <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/qwen.svg" width="18" align="absmiddle" alt=""> **[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)** · [#22337](https://github.com/QwenLM/qwen-code/pull/22337) · [#21848](https://github.com/QwenLM/qwen-code/pull/21848) · [#21845](https://github.com/QwenLM/qwen-code/pull/21845) · [#17358](https://github.com/QwenLM/qwen-code/pull/17358) · [#17323](https://github.com/QwenLM/qwen-code/pull/17323) · [#17253](https://github.com/QwenLM/qwen-code/pull/17253) · [#16632](https://github.com/QwenLM/qwen-code/pull/16632) · [#16573](https://github.com/QwenLM/qwen-code/pull/16573) · [#15318](https://github.com/QwenLM/qwen-code/pull/15318) · [#14561](https://github.com/QwenLM/qwen-code/pull/14561) · [#14482](https://github.com/QwenLM/qwen-code/pull/14482) · [#13885](https://github.com/QwenLM/qwen-code/pull/13885)
- <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/sandbox.svg" width="18" align="absmiddle" alt=""> **[opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)** · [#4145](https://github.com/opensandbox-group/OpenSandbox/pull/4145) · [#4108](https://github.com/opensandbox-group/OpenSandbox/pull/4108) · [#2764](https://github.com/opensandbox-group/OpenSandbox/pull/2764) · [#2375](https://github.com/opensandbox-group/OpenSandbox/pull/2375) · [#2372](https://github.com/opensandbox-group/OpenSandbox/pull/2372) · [#2183](https://github.com/opensandbox-group/OpenSandbox/pull/2183) · [#2179](https://github.com/opensandbox-group/OpenSandbox/pull/2179)
- <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/momo.webp" width="18" align="absmiddle" alt=""> **[momozi1996/momo-code](https://github.com/momozi1996/momo-code)** · [#13](https://github.com/momozi1996/momo-code/pull/13) · [#12](https://github.com/momozi1996/momo-code/pull/12) · [#11](https://github.com/momozi1996/momo-code/pull/11) · [#6](https://github.com/momozi1996/momo-code/pull/6) · [#5](https://github.com/momozi1996/momo-code/pull/5) · [#4](https://github.com/momozi1996/momo-code/pull/4)
- <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/stardive.webp" width="18" align="absmiddle" alt=""> **[starixs/StarDive](https://github.com/starixs/StarDive)** · [#282](https://github.com/starixs/StarDive/pull/282) · [#280](https://github.com/starixs/StarDive/pull/280) · [#276](https://github.com/starixs/StarDive/pull/276) · [#274](https://github.com/starixs/StarDive/pull/274)
- <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/strands.svg" width="12" align="absmiddle" alt=""> **[strands-agents/harness-sdk](https://github.com/strands-agents/harness-sdk)** · [#5474](https://github.com/strands-agents/harness-sdk/pull/5474) · [#5429](https://github.com/strands-agents/harness-sdk/pull/5429)
- <img src="https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/logos/openhands.svg" width="18" align="absmiddle" alt=""> **[OpenHands/software-agent-sdk](https://github.com/OpenHands/software-agent-sdk)** · [#6178](https://github.com/OpenHands/software-agent-sdk/pull/6178)

</details>
