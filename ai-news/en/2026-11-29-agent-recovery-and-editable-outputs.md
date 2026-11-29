# Daily AI Brief | Can Agents Pick Up Where They Left Off? Can We Edit What They Make?

> Date: 2026-11-29 · AI News

This edition covers noon November 28 through noon November 29 in Beijing. Two failures can look identical on screen: a task never finished, or it finished and the interface lost the result. Qwen Code and OpenClaw addressed one each.

## Qwen Code resumes hosted turns after a failover

Qwen Code 0.29.0 can recover an interrupted hosted turn after its broker fails over. It checks the saved result and checkpoint before resuming the original turn. The release notes cover hosted execution, not arbitrary local terminal processes. If an agent writes files or submits forms, test that recovery advances to the next step instead of repeating the action it already took. [source](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0)

## OpenClaw restores missing tool results in long chats

OpenClaw v2026.11.11 fixes a Web UI issue in which completed tool results could vanish when you reopened a long conversation and loaded older messages. On first open after an upgrade, the interface refreshes older cached snapshots from the Gateway. That recovers the record without rerunning the tool. If the screen is blank, look for the original result before trying the action again. [source](https://github.com/openclaw/openclaw/releases/tag/v2026.11.11)

## llama.cpp changes addition fusion on Apple GPUs

The llama.cpp b12840 pre-release updates its Metal backend so batch size no longer determines whether a class of consecutive additions can be fused. That is not evidence of a universal speedup. To evaluate it, keep the model and prompts fixed on the same Mac and compare speed, memory use, and output consistency at several batch sizes. [source](https://github.com/ggml-org/llama.cpp/releases/tag/b12840)

## Gemini 4 Neon draws a poster that remains editable

Simon Willison asked Gemini 4 Neon to make an SVG poster for a kakapo conservation project. He used screenshots to point out problems such as text that did not fit, then had the model revise it. This demonstration does not establish that SVG beats dedicated image models on visual quality. It shows a different benefit: you can change copy, position, or type size without replacing the parts that already work. [source](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

## Sakana AI explains the industrial ambitions behind Sawara

Sakana AI CEO David Ha said in an interview that the company aims to release a smaller Sawara model in early 2027, with a larger one to follow. He pointed to industrial and manufacturing applications and said the smaller model could suit on-premises deployment. This is a research and release plan, not a product launch. Watch for the actual release and whether it handles real work under customers' hardware and data constraints. [source](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/)

If you can add only one test to an agent workflow today, rehearse recovery. Let the agent finish one verifiable step, disconnect before the next one, and check whether the original result is still there and the run resumes in the right place.
