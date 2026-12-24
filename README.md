[![Xiongwei Xiao · Agent systems engineer. In Strands SDK, a paused run can now resume after invalid input.](https://raw.githubusercontent.com/xxwtiancai/xxwtiancai/main/assets/resume-run.svg)](https://github.com/strands-agents/harness-sdk/pull/5474)

I build **AI agents that can recover from mistakes**. In [Strands](https://github.com/strands-agents/harness-sdk/pull/5474), a bad reply used to erase a paused run. I changed the SDK to validate the reply before clearing the saved state. Now you can fix the input and resume the same run.

[Email](mailto:xiongweixiao@foxmail.com) · [Google Scholar](https://scholar.google.com/citations?user=DkE_w7wAAAAJ) · [25 merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Axxwtiancai+-user%3Axxwtiancai&type=pullrequests)

## What I’m building

### [nanoRSI](https://github.com/xxwtiancai/nanoRSI) · Can an agent improve its own harness?

I keep the model fixed and let the agent revise its prompts, memory and tool instructions. Each change leaves a trace. The judge only sees the result once the harness is frozen.

In [one LAB experiment](https://github.com/xxwtiancai/nanoRSI/tree/main/examples/results/harness2-lab-nanorsi#result), the mean partial score rose from **0.852 to 0.908** across 29 graded tasks. Recovering two failed runs accounted for the entire gain. The other 27 averaged **0.913** both times.

> **Six months of ChatGPT Pro sponsored by OpenAI** through [Codex for Open Source](https://openai.com/form/codex-for-oss/). I’ll use Codex to develop and test nanoRSI.

### [ActionAnything](https://github.com/xxwtiancai/action-anything) · When should an agent ask before acting?

I built a runtime that checks browser actions against policy before they run. It can pause for human approval and record a redacted trace for replay. [Try a dry run →](https://github.com/xxwtiancai/action-anything#quick-start)

## Merged upstream

[**25 PRs · 6 projects**](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Axxwtiancai+-user%3Axxwtiancai&type=pullrequests) · December 2026

- **Qwen Code** · After a truncated write, [show the model its token budget](https://github.com/QwenLM/qwen-code/pull/16632). [Reuse the compression cache](https://github.com/QwenLM/qwen-code/pull/15318) when two selectors resolve to the same route.
- **OpenSandbox** · [Strip credentials on cross-origin redirects](https://github.com/opensandbox-group/OpenSandbox/pull/2183) and [respect tenant API keys in Python](https://github.com/opensandbox-group/OpenSandbox/pull/4108).
- **OpenHands** · [Retry empty HTTP 200 responses](https://github.com/OpenHands/software-agent-sdk/pull/6178) before they enter the conversation and trigger false stuck-loop detection.
- **StarDive** · Route ambiguous commands like [“open the folder”](https://github.com/starixs/StarDive/pull/274) to the planner instead of opening a folder literally named `folder`.
- **MOMO CODE** · [Schedule the next ready task](https://github.com/momozi1996/momo-code/pull/12) as soon as a slot opens, even while slower siblings are running.
- **Strands Agents** · [Preserve structured output](https://github.com/strands-agents/harness-sdk/pull/5429) before moving conversation history out of context.

<details>
<summary>All 25 pull requests by repository</summary>

- [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) · [#17253](https://github.com/QwenLM/qwen-code/pull/17253) · [#16632](https://github.com/QwenLM/qwen-code/pull/16632) · [#16573](https://github.com/QwenLM/qwen-code/pull/16573) · [#15318](https://github.com/QwenLM/qwen-code/pull/15318) · [#14561](https://github.com/QwenLM/qwen-code/pull/14561) · [#14482](https://github.com/QwenLM/qwen-code/pull/14482) · [#13885](https://github.com/QwenLM/qwen-code/pull/13885)
- [momozi1996/momo-code](https://github.com/momozi1996/momo-code) · [#13](https://github.com/momozi1996/momo-code/pull/13) · [#12](https://github.com/momozi1996/momo-code/pull/12) · [#11](https://github.com/momozi1996/momo-code/pull/11) · [#6](https://github.com/momozi1996/momo-code/pull/6) · [#5](https://github.com/momozi1996/momo-code/pull/5) · [#4](https://github.com/momozi1996/momo-code/pull/4)
- [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) · [#4108](https://github.com/opensandbox-group/OpenSandbox/pull/4108) · [#2764](https://github.com/opensandbox-group/OpenSandbox/pull/2764) · [#2375](https://github.com/opensandbox-group/OpenSandbox/pull/2375) · [#2372](https://github.com/opensandbox-group/OpenSandbox/pull/2372) · [#2183](https://github.com/opensandbox-group/OpenSandbox/pull/2183) · [#2179](https://github.com/opensandbox-group/OpenSandbox/pull/2179)
- [starixs/StarDive](https://github.com/starixs/StarDive) · [#282](https://github.com/starixs/StarDive/pull/282) · [#276](https://github.com/starixs/StarDive/pull/276) · [#274](https://github.com/starixs/StarDive/pull/274)
- [strands-agents/harness-sdk](https://github.com/strands-agents/harness-sdk) · [#5474](https://github.com/strands-agents/harness-sdk/pull/5474) · [#5429](https://github.com/strands-agents/harness-sdk/pull/5429)
- [OpenHands/software-agent-sdk](https://github.com/OpenHands/software-agent-sdk) · [#6178](https://github.com/OpenHands/software-agent-sdk/pull/6178)

</details>

---

Previously, I worked on [video coding and visual computing](https://scholar.google.com/citations?user=DkE_w7wAAAAJ). Reach me at [xiongweixiao@foxmail.com](mailto:xiongweixiao@foxmail.com) or [xiongweixiaoxxw@gmail.com](mailto:xiongweixiaoxxw@gmail.com).
