# AI News Digest | Open Models and Agent Evaluation

> 发布日期:2026-12-04 · 类型:AI 热点日报

---

## Tencent Hunyuan opens the weights for its Hy4 math model

Tencent Hunyuan released the Hy4 model weights and introduced HYM140, an evaluation set of 140 open mathematical problems. It also published the original reasoning records for 52 problems that were solved and open-sourced HyProver, its multi-agent proof system. Tencent reported a 26.4% pass rate for Hy4 on HYM140.

The model weights, problem set, and records give researchers material for different kinds of checks. They can examine how a proof attempt proceeded, look at where attempts fail, and run other proof systems on the same set of problems. [source](https://mp.weixin.qq.com/s/mq5YPTNp-1oMskL-aufG8A)

## Qwen4-35B-A3B launches with day-one Hugging Face support

The Qwen team released Qwen4-35B-A3B with open weights under the Apache-2.0 license. The mixture-of-experts model accepts text, images, and video and has a context window of one million tokens. Hugging Face supported the model on its release day.

Teams working across input types can use the same model to try long-document and video tasks. The context window provides a starting point for designing those tests. A team can then evaluate each type of input separately and check whether the model handles the details that matter to its application. [source](https://huggingface.co/blog/qwen4)

## MiniMax M4 goes live on OpenRouter, with weights forthcoming

MiniMax announced that M4 is available on OpenRouter and accepts video input. It also supports text and images, with a context window of one million tokens. The model has 2.74 trillion total parameters and activates 66 billion per token. The project repository says the weights are forthcoming.

The hosted release gives teams a way to test video tasks now. Teams planning to run the model on their own infrastructure still need the weight release. Those are two separate milestones for anyone deciding when to start an evaluation or plan a deployment. [source](https://x.com/MiniMax_AI/status/2128587377556013236) [source](https://github.com/MiniMax-AI/MiniMax-M4)

## OpenRouter ranks command-line coding agents by token usage

OpenRouter analyzed usage on its platform from October 4 through November 2, 2026. Claude Code led the dedicated coding agents with 44.69 trillion tokens, or 22.3% of the usage counted in the analysis. Hermes Agent, a general-purpose agent, recorded 52.54 trillion tokens.

The figures show how much traffic each tool generated through OpenRouter during the reporting period. Choosing a tool for a particular codebase calls for a separate evaluation. Teams can measure whether each agent completes the same tasks successfully and compare the cost per successful task. [source](https://openrouter.ai/blog/insights/ai-coding-agents/)

## OpenRouter compares four ways to carry memory across sessions

OpenRouter compared full conversation history, summary notes, retrieval, and a combination of notes and retrieval. The evaluation used 12 synthetic conversations, eight questions requiring precise answers, and three models. OpenRouter reported that summary notes matched the question-answering performance of full history in this test while using less than 1% as many tokens.

The result gives teams a reason to test a smaller memory format on their own questions. A useful check is whether the summary preserves the exact terms of an earlier decision or an exception that still applies in a later session. [source](https://openrouter.ai/blog/tutorials/agent-memory/)

## Microsoft releases MAI Transcribe 2.5 for 65 languages

Microsoft released MAI Transcribe 2.5, a speech recognition model that supports 65 languages. Users can supply up to 10,000 keywords to guide recognition. The listed price is $0.10 per hour of audio, and Microsoft says the model can transcribe one hour of audio within six seconds.

The per-hour price gives teams a basis for estimating costs from the length of their recordings. They can use samples of their own audio to check turnaround time and see how accurately the model recognizes the terms their work depends on. [source](https://microsoft.ai/news/mai-transcribe-2-5/)

## Ai2 releases Molmo 3 with 3D localization

Ai2 released Molmo 3, a family of vision-language models with 4 billion and 8 billion parameter versions. Ai2 made the weights, data, and code available. The family retains image and video understanding and adds scene geometry understanding, 3D localization, and spatial reasoning.

The release gives researchers public materials for examining how the models handle object localization. An evaluation can check whether the model can tell where an object is in a scene, a capability that matters when a task requires spatial information alongside object identification. [source](https://allenai.org/blog/molmo3)

If you could test one new capability this week, what real task would you use and what metric would tell you it is ready for use?
