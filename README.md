# Hi, I’m Xiongwei Xiao 👋

I’m an **AI engineer at a major internet company**. I build **agent harnesses** for coding and computer use. I’m interested in how agents decide what to remember, which tools to use and when to ask for help.

I’m a **[StarDive](https://github.com/starixs/StarDive) collaborator** working on voice commands and on-screen controls. I also contribute to [Qwen Code](https://github.com/QwenLM/qwen-code) and [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox), and maintain [nanoRSI](https://github.com/xxwtiancai/nanoRSI), [DeepDive](https://github.com/xxwtiancai/DeepDive) and [AgentKernel](https://github.com/xxwtiancai/AgentKernel).

[🎓 Scholar](https://scholar.google.com/citations?user=DkE_w7wAAAAJ) · [✉️ Email](mailto:xiongweixiao@foxmail.com) · [🔀 60 merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Axxwtiancai+-user%3Axxwtiancai&type=pullrequests)

<picture>
  <source media="(max-width: 600px)" srcset="https://xxwtiancai.github.io/assets/harbour-960.webp?v=9185e05907">
  <img src="https://xxwtiancai.github.io/assets/profile/harbour-1440-14a20f656a.webp" width="100%" alt="An engineer and a small robot overlooking Victoria Harbour at dusk">
</picture>

## 🔭 What I work on

- 🧠 **Memory & context engineering** · Deciding what to retain across sessions and retrieve for each task.
- 🖥️ **Computer use** · Turning voice and screen input into actions people can review and approve.
- 🧩 **Multi-agent systems** · Scheduling work, loading Skills on demand and connecting tools through MCP.
- 🧬 **Recursive self-improvement** · Testing changes to an agent’s instructions with the model held fixed.

<picture>
  <source media="(max-width: 600px)" srcset="https://xxwtiancai.github.io/assets/profile/stack-mobile-3474006f57.svg">
  <img src="https://xxwtiancai.github.io/assets/profile/stack-f892b45d4b.svg" alt="Python, TypeScript, Go, Kotlin, JavaScript, Docker, Git, MCP">
</picture>

## 🚀 Featured projects

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/xxwtiancai/nanoRSI"><img width="100%" src="https://xxwtiancai.github.io/assets/nanorsi.webp?v=ff492e5cb1" alt="The nanoRSI robot studying a blueprint of itself"></a>
<p><strong><img src="https://xxwtiancai.github.io/assets/profile/nanorsi-c46398f6c7.webp" width="20" align="absmiddle" alt=""> <a href="https://github.com/xxwtiancai/nanoRSI">nanoRSI</a></strong></p>
<p>Test how agents improve their own harnesses.</p>
</td>
<td width="33%" valign="top">
<a href="https://xxwtiancai.github.io/DeepDive/"><img width="100%" src="https://xxwtiancai.github.io/assets/deepdive.webp?v=3cdc625c2e" alt="DeepDive moving a calculation from Calculator to TextEdit on macOS"></a>
<p><strong><img src="https://xxwtiancai.github.io/assets/logos/deepdive.webp?v=77b3570944" width="20" align="absmiddle" alt=""> <a href="https://github.com/xxwtiancai/DeepDive">DeepDive</a></strong></p>
<p>A macOS agent that verifies each action.</p>
</td>
<td width="33%" valign="top">
<a href="https://github.com/xxwtiancai/AgentKernel"><img width="100%" src="https://xxwtiancai.github.io/assets/agentkernel.webp?v=9978073099" alt="The AgentKernel fox scheduling jobs on a shared CPU"></a>
<p><strong><img src="https://xxwtiancai.github.io/assets/logos/agentkernel.svg?v=2ecb1a8ad8" width="20" align="absmiddle" alt=""> <a href="https://github.com/xxwtiancai/AgentKernel">AgentKernel</a></strong></p>
<p>A local build and test queue for coding agents.</p>
</td>
</tr>
<tr>
<td><a href="https://github.com/xxwtiancai/nanoRSI/tree/main/examples/results/harness2-lab-nanorsi">Results</a> · <a href="https://github.com/xxwtiancai/nanoRSI/tree/main/docs/research/notes">Notes</a></td>
<td><a href="https://xxwtiancai.github.io/DeepDive/">Demo</a> · <a href="https://github.com/xxwtiancai/DeepDive">Code</a></td>
<td><a href="https://github.com/xxwtiancai/AgentKernel/blob/main/docs/usage.md">Guide</a> · <a href="https://github.com/xxwtiancai/AgentKernel">Code</a></td>
</tr>
</table>

> **OpenAI** sponsored six months of ChatGPT Pro through [Codex for Open Source](https://openai.com/form/codex-for-oss/). I use Codex to develop and test **nanoRSI** and **DeepDive**.

## 🛠️ Open source contributions

### Computer Use

<img src="https://xxwtiancai.github.io/assets/logos/stardive.webp?v=e472399081" width="26" align="absmiddle" alt=""> **[StarDive](https://github.com/starixs/StarDive)** &nbsp; `22 merged` &nbsp; **Collaborator** · Voice control & click safety

- Extended [Chinese stop commands](https://github.com/starixs/StarDive/pull/615) and [standalone voice requests](https://github.com/starixs/StarDive/pull/606).
- Used [position cues](https://github.com/starixs/StarDive/pull/592) and [visible labels](https://github.com/starixs/StarDive/pull/601) to distinguish controls with the same name.
- Added confirmation for [destructive actions](https://github.com/starixs/StarDive/pull/562) and [terminal commands changed by Tab completion](https://github.com/starixs/StarDive/pull/527).
- Fixed [frame timing](https://github.com/starixs/StarDive/pull/282) and [decoded smaller JPEGs](https://github.com/starixs/StarDive/pull/280) for screen previews to avoid resizing full-resolution frames.

<img src="https://xxwtiancai.github.io/assets/profile/mini-346396d8f9.webp" width="24" align="absmiddle" alt=""> **[MiniSkydive](https://github.com/MiG-NJU/MiniSkydive)** &nbsp; `3 merged` &nbsp; Visual memory & reflection

- Bounded [screenshot retention](https://github.com/MiG-NJU/MiniSkydive/pull/94) in long sessions and fixed [history recall across midnight](https://github.com/MiG-NJU/MiniSkydive/pull/99).
- Preserved the [user and assistant turn order](https://github.com/MiG-NJU/MiniSkydive/pull/105) when retrying a reflection request.

`Open PRs` · [Action parsing](https://github.com/MiG-NJU/MiniSkydive/pull/103) · [Repeated scrolling](https://github.com/MiG-NJU/MiniSkydive/pull/101)

### Coding agents & infrastructure

<img src="https://xxwtiancai.github.io/assets/logos/qwen.svg?v=24156c849c" width="24" align="absmiddle" alt=""> **[Qwen Code](https://github.com/QwenLM/qwen-code)** &nbsp; `16 merged` &nbsp; Memory, context & MCP

- Gave the model a read-only [`get_context_remaining` tool](https://github.com/QwenLM/qwen-code/pull/17320) and estimated [image tokens from resolution](https://github.com/QwenLM/qwen-code/pull/17321).
- Added [warnings for missing MCP dependencies](https://github.com/QwenLM/qwen-code/pull/17323) when a skill loads. Added [opt-in MCP elicitation hooks](https://github.com/QwenLM/qwen-code/pull/17358), disabled by default in the CLI.
- Kept [background turns separate during ACP replay](https://github.com/QwenLM/qwen-code/pull/21848) and [counted token usage](https://github.com/QwenLM/qwen-code/pull/22337) for calls that finished after timeout.
- Decoupled CLI output from [memory updates](https://github.com/QwenLM/qwen-code/pull/13885). Reused the [compression cache](https://github.com/QwenLM/qwen-code/pull/15318) across equivalent settings.
- Translated the [daemon transcript](https://github.com/QwenLM/qwen-code/pull/18182) and [ACP process cleanup](https://github.com/QwenLM/qwen-code/pull/17254) design notes into Chinese.
- Exposed [token limits](https://github.com/QwenLM/qwen-code/pull/16632) on truncated writes and cached [gitignore rules](https://github.com/QwenLM/qwen-code/pull/21845) across directories.

<img src="https://xxwtiancai.github.io/assets/logos/sandbox.svg?v=f95a053545" width="24" align="absmiddle" alt=""> **[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)** &nbsp; `10 merged` &nbsp; SDKs & MCP

- Added [`sandbox_pause` and `sandbox_resume`](https://github.com/opensandbox-group/OpenSandbox/pull/4143) to the MCP server.
- Prevented [duplicate requests after redirects](https://github.com/opensandbox-group/OpenSandbox/pull/4147) in C# and rejected [negative readiness timeouts](https://github.com/opensandbox-group/OpenSandbox/pull/4148) before Go sends a request.
- Made the Go SDK [report 401 and 403 errors immediately](https://github.com/opensandbox-group/OpenSandbox/pull/4145) during default readiness checks.
- Fixed API key handling in [Python](https://github.com/opensandbox-group/OpenSandbox/pull/4108), [Go](https://github.com/opensandbox-group/OpenSandbox/pull/2764), [Kotlin](https://github.com/opensandbox-group/OpenSandbox/pull/2375) and [C#](https://github.com/opensandbox-group/OpenSandbox/pull/2372). Kept credentials off [cross-origin redirects](https://github.com/opensandbox-group/OpenSandbox/pull/2183) in C#.
- Released [JavaScript interpreter streams](https://github.com/opensandbox-group/OpenSandbox/pull/2179) when callers stop reading early.

<img src="https://xxwtiancai.github.io/assets/logos/momo.webp?v=097f35e466" width="26" align="absmiddle" alt=""> **[MOMO CODE](https://github.com/momozi1996/momo-code)** &nbsp; `6 merged` &nbsp; Scheduling & Skills

- [Scheduled ready tasks](https://github.com/momozi1996/momo-code/pull/12) as soon as a worker was free and added [repeat trials](https://github.com/momozi1996/momo-code/pull/13) to catch unreliable skills.

<img src="https://xxwtiancai.github.io/assets/logos/openhands.svg?v=c932042b36" width="24" align="absmiddle" alt=""> **[OpenHands SDK](https://github.com/OpenHands/software-agent-sdk)** &nbsp; `1 merged` &nbsp; Reliability

- Retried [empty model responses](https://github.com/OpenHands/software-agent-sdk/pull/6178) before they could make an agent appear stuck.

🔌 **MCP** &nbsp; `Open PR` &nbsp; [OpenHands resources](https://github.com/OpenHands/software-agent-sdk/pull/6196)

## 📊 GitHub activity

<a href="https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Axxwtiancai+-user%3Axxwtiancai&amp;type=pullrequests">
<picture>
  <source media="(max-width: 600px)" srcset="https://xxwtiancai.github.io/assets/profile/merges-mobile-2590adbdf7.svg">
  <img width="100%" src="https://xxwtiancai.github.io/assets/profile/merges-d3eda6b6c1.svg" alt="60 merged PRs across 7 public repositories through December 28, 2026 (UTC+8). Monthly totals of 10 in October, 8 in November and 42 in December.">
</picture>
</a>

<details>
<summary>All 60 merged PRs by repository</summary>

- <img src="https://xxwtiancai.github.io/assets/logos/stardive.webp?v=e472399081" width="18" align="absmiddle" alt=""> **[starixs/StarDive](https://github.com/starixs/StarDive)** · [#615](https://github.com/starixs/StarDive/pull/615) · [#606](https://github.com/starixs/StarDive/pull/606) · [#601](https://github.com/starixs/StarDive/pull/601) · [#592](https://github.com/starixs/StarDive/pull/592) · [#562](https://github.com/starixs/StarDive/pull/562) · [#527](https://github.com/starixs/StarDive/pull/527) · [#505](https://github.com/starixs/StarDive/pull/505) · [#494](https://github.com/starixs/StarDive/pull/494) · [#492](https://github.com/starixs/StarDive/pull/492) · [#489](https://github.com/starixs/StarDive/pull/489) · [#488](https://github.com/starixs/StarDive/pull/488) · [#477](https://github.com/starixs/StarDive/pull/477) · [#468](https://github.com/starixs/StarDive/pull/468) · [#440](https://github.com/starixs/StarDive/pull/440) · [#438](https://github.com/starixs/StarDive/pull/438) · [#436](https://github.com/starixs/StarDive/pull/436) · [#433](https://github.com/starixs/StarDive/pull/433) · [#432](https://github.com/starixs/StarDive/pull/432) · [#282](https://github.com/starixs/StarDive/pull/282) · [#280](https://github.com/starixs/StarDive/pull/280) · [#276](https://github.com/starixs/StarDive/pull/276) · [#274](https://github.com/starixs/StarDive/pull/274)
- <img src="https://xxwtiancai.github.io/assets/logos/qwen.svg?v=24156c849c" width="18" align="absmiddle" alt=""> **[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)** · [#22337](https://github.com/QwenLM/qwen-code/pull/22337) · [#21848](https://github.com/QwenLM/qwen-code/pull/21848) · [#21845](https://github.com/QwenLM/qwen-code/pull/21845) · [#18182](https://github.com/QwenLM/qwen-code/pull/18182) · [#17358](https://github.com/QwenLM/qwen-code/pull/17358) · [#17323](https://github.com/QwenLM/qwen-code/pull/17323) · [#17321](https://github.com/QwenLM/qwen-code/pull/17321) · [#17320](https://github.com/QwenLM/qwen-code/pull/17320) · [#17254](https://github.com/QwenLM/qwen-code/pull/17254) · [#17253](https://github.com/QwenLM/qwen-code/pull/17253) · [#16632](https://github.com/QwenLM/qwen-code/pull/16632) · [#16573](https://github.com/QwenLM/qwen-code/pull/16573) · [#15318](https://github.com/QwenLM/qwen-code/pull/15318) · [#14561](https://github.com/QwenLM/qwen-code/pull/14561) · [#14482](https://github.com/QwenLM/qwen-code/pull/14482) · [#13885](https://github.com/QwenLM/qwen-code/pull/13885)
- <img src="https://xxwtiancai.github.io/assets/logos/sandbox.svg?v=f95a053545" width="18" align="absmiddle" alt=""> **[opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)** · [#4148](https://github.com/opensandbox-group/OpenSandbox/pull/4148) · [#4147](https://github.com/opensandbox-group/OpenSandbox/pull/4147) · [#4145](https://github.com/opensandbox-group/OpenSandbox/pull/4145) · [#4143](https://github.com/opensandbox-group/OpenSandbox/pull/4143) · [#4108](https://github.com/opensandbox-group/OpenSandbox/pull/4108) · [#2764](https://github.com/opensandbox-group/OpenSandbox/pull/2764) · [#2375](https://github.com/opensandbox-group/OpenSandbox/pull/2375) · [#2372](https://github.com/opensandbox-group/OpenSandbox/pull/2372) · [#2183](https://github.com/opensandbox-group/OpenSandbox/pull/2183) · [#2179](https://github.com/opensandbox-group/OpenSandbox/pull/2179)
- <img src="https://xxwtiancai.github.io/assets/logos/momo.webp?v=097f35e466" width="18" align="absmiddle" alt=""> **[momozi1996/momo-code](https://github.com/momozi1996/momo-code)** · [#13](https://github.com/momozi1996/momo-code/pull/13) · [#12](https://github.com/momozi1996/momo-code/pull/12) · [#11](https://github.com/momozi1996/momo-code/pull/11) · [#6](https://github.com/momozi1996/momo-code/pull/6) · [#5](https://github.com/momozi1996/momo-code/pull/5) · [#4](https://github.com/momozi1996/momo-code/pull/4)
- <img src="https://xxwtiancai.github.io/assets/profile/mini-346396d8f9.webp" width="18" align="absmiddle" alt=""> **[MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive)** · [#105](https://github.com/MiG-NJU/MiniSkydive/pull/105) · [#99](https://github.com/MiG-NJU/MiniSkydive/pull/99) · [#94](https://github.com/MiG-NJU/MiniSkydive/pull/94)
- <img src="https://xxwtiancai.github.io/assets/logos/strands.svg?v=72122f2caf" width="12" align="absmiddle" alt=""> **[strands-agents/harness-sdk](https://github.com/strands-agents/harness-sdk)** · [#5474](https://github.com/strands-agents/harness-sdk/pull/5474) · [#5429](https://github.com/strands-agents/harness-sdk/pull/5429)
- <img src="https://xxwtiancai.github.io/assets/logos/openhands.svg?v=c932042b36" width="18" align="absmiddle" alt=""> **[OpenHands/software-agent-sdk](https://github.com/OpenHands/software-agent-sdk)** · [#6178](https://github.com/OpenHands/software-agent-sdk/pull/6178)

</details>
