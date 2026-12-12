# AI Daily Briefing | GPT-6.3 Astra Begins Rolling Out and Meta Tests Long-Horizon Agents
> 发布日期:2026-12-12 · 类型:AI 热点日报

---

## OpenAI releases GPT-6.3 Astra and adds persistent mode to Codex and the API

OpenAI began rolling out GPT-6.3 Astra in ChatGPT Work and Codex to Plus, Pro, Business, Enterprise, and Edu users. The API model, `gpt-6.3-astra`, is priced the same as GPT-6.2 Astra. Persistent mode in Codex and the API lets users set a deadline or ask the model to keep working until it completes the task. OpenAI lists large codebase migrations as a use case.

For engineering teams, the mode makes it possible to put migration and verification in the same run. In that example, the team can define completion using the results of tests that cover the behavior the migration needs to preserve. [source](https://x.com/OpenAI/status/2131479599213351401) [source](https://x.com/OpenAIDevs/status/2131467829304320247)

## SenseTime announces the open-source release of SenseNova-Realita

SenseTime says its streaming audio and video model accepts text directions while a video is still being generated. Users can change a character’s actions, pose, or expression about every 0.7 seconds, according to the company. SenseTime also says generation can continue for more than 24 hours after a single initialization. It reports 25.34 frames per second at 768p using eight RTX 5090 GPUs.

For production teams considering live or interactive video, the ability to direct a character during generation could help the scene respond as it unfolds. The reported frame rate is tied to the stated resolution and GPU configuration, which matter when estimating deployment costs. [source](https://x.com/SenseTime_AI/status/2131413943986065633)

## Meta releases PSIVal to test whether agents meet long-term goals

Meta Superintelligence Labs released PSIVal, a benchmark that uses dynamic simulations to assess how well agents meet personal goals over scenarios spanning weeks to months. The first version contains 37 scenarios. In Meta’s reported results, its best-performing model, Muse Wonder Full, achieved a pass rate of 27.6% at a cost of US$23 per run.

Reporting the pass rate alongside the cost per run gives readers a way to assess the economics of delegating multistep work. Both figures describe the simulated scenarios in this evaluation. Estimating the economics of a particular workflow would require measuring the outcomes and costs of that workflow. [source](https://research.meta.ai/blog/psival)

## Thinking Machines Lab releases Inkling 2 Mini Base weights

Inkling 2 Mini Base is the pretrained checkpoint for Inkling 2 Mini from before post-training. Thinking Machines Lab made the weights available on Hugging Face under the Apache 2.0 license. Researchers can also sample from the model or fine-tune it with LoRA on Tinker.

The release gives researchers a documented starting point for adaptation experiments. For example, a team could start two experiments from the same checkpoint, apply two different post-training methods, and evaluate both resulting models on the same tasks. Keeping the starting weights fixed makes it easier to interpret any differences in the evaluation. [source](https://thinkingmachines.ai/news/inkling-2-mini-base/)

## Kimi Work connects to more than 30 workplace tools

Moonshot AI announced that Kimi Work now connects to more than 30 workplace tools, including Feishu, DingTalk, WeCom, WPS Cloud Docs, Notion, and email. With authorization, it can help check project progress, organize customer emails, and prepare meeting materials across applications.

Meeting preparation illustrates where those connections could help. Project updates and email discussions may sit in different applications, and a team could request a single briefing that draws on both. The materials needed for that briefing give the team a concrete basis for deciding which applications to authorize. [source](https://mp.weixin.qq.com/s/pgfP5gkIJ6WELo2gz0QeDQ)

## Anthropic raises its automated AI research risk rating

According to The Decoder, Anthropic said in an updated risk report that its internal Model 7 crossed the company’s warning threshold for automated AI research. Anthropic raised the corresponding catastrophic-risk rating from `low` to `uncertain`.

The update shows when an internal evaluation can trigger a change in the company’s risk assessment. For readers tracking model governance, the change provides a specific threshold to follow in subsequent disclosures. The rating reflects Anthropic’s assessment of the risk. Any public release plans would require separate confirmation. [source](https://the-decoder.com/anthropic-raises-automated-ai-research-risk-to-uncertain-after-internal-model-7-crosses-warning-threshold/)

**Question of the day** If you let an agent run a multistep task continuously, what verifiable evidence would you use to decide it had finished?
