# AI Daily Digest | Autonomous Driving, Video Generation and Document Recognition

> 发布日期:2026-12-29 · 类型:AI 热点日报

---

## Waymo gets approval for fully autonomous driving in Pennsylvania

Waymo announced that Pennsylvania has approved its fully autonomous driving operations. The company expects vehicles to begin driving in Philadelphia without a safety operator on board in the coming weeks. It plans to follow with Pittsburgh in 2027 and expects to offer rides to the public in the new year.

For prospective passengers, there are two dates to watch. One is when vehicles begin operating on Philadelphia streets without a safety operator. The other is when members of the public can book a ride. Waymo gave a window of several weeks for the first milestone and a broader expectation for public service in 2027. It gave no specific date for the start of public rides. [source](https://x.com/Waymo/status/2137665269296406834)

## Sand.ai open-sources the MAGI-2 video generation base model

Sand.ai announced that it has released the weights and inference code for MAGI-2 on GitHub and Hugging Face. According to the company, the base model has 482 billion parameters in total and activates about 27 billion for each token. It supports video generation from text or reference material, as well as image-to-video generation with control over the opening frame.

Sand.ai says the model can use images, video and audio as references to generate synchronized picture and sound. The company lists output resolutions of 540p and 720p and frame rates of 25 or 12.5 frames per second. It says the model uses 16 sampling steps and requires no classifier-free guidance, a technique often abbreviated as CFG.

For a production team, the ability to specify the first frame offers a way to control how a clip opens. Using the same set of references for picture and sound also gives editors a way to check how closely the two fit together. Developers assessing local deployment requirements should distinguish the model’s total parameter count from the number activated for each token. [source](https://x.com/SandAI_HQ/status/2137579376325886436)

## Tencent Hunyuan releases Hypa for agents that interact with the physical world

Tencent Hunyuan released Hypa, short for Hunyuan Physical Agent, and used the framework to train Hy4-Hypa. Hypa reuses the underlying software that supports coding agents such as Claude Code and Codex. It introduces five interfaces through which an agent can interact with a physical environment.

The agent uses `/spec` to read the task requirements, `/status` to check its current state and `/observe` to inspect its surroundings. It can then use `/act` to perform an action and `/finish` to end the task. The team also open-sourced RUA, a runtime framework that operates without privileged information.

For developers familiar with coding agents, the interfaces provide a way to carry an existing workflow over to physical tasks. They also give developers a concrete sequence to examine when reviewing an agent’s decisions. They can check what information the agent had before it acted and how its observations informed its choice of the next action. [source](https://mp.weixin.qq.com/s/f3ig9pPR6kwfLw0kiBjuwg)

## Ant Digital Technologies releases DT-OCR-1.0 for document recognition

Ant Digital Technologies released DT-OCR-1.0, a lightweight optical character recognition model with 800 million parameters. The company fine-tuned Qwen3.5 to build the model. It supports printed text recognition, conversion of mathematical formulas into LaTeX and reconstruction of complex table structures.

For teams working with research papers or technical reports, recognizing the characters is only the first step. The position of a superscript or subscript can change the meaning of a formula. In a table, the row and column associated with each value determine how someone can use that value in a later analysis.

A practical evaluation would check the text, formulas and tables separately against the original document. That would help editors identify which parts of the output need manual correction before they reuse the material or extract data from it. [source](https://huggingface.co/inclusionAI/DT-OCR-1.0)

## OpenAI investors focus on revenue growth and costs

According to the Financial Times, OpenAI investors believe the company would need to increase revenue substantially, cut costs and demonstrate that it can earn a profit from its large user base to go public at a valuation above $1 trillion in the first half of 2027.

The report said OpenAI’s annualized revenue reached $50 billion in the summer of 2026. Revenue growth subsequently slowed, and fourth-quarter revenue fell short of internal expectations. The company reportedly used $13.5 billion in cash in the preceding quarter.

The figures cover different measures and time periods. Annualized revenue expresses the scale of income at an annual rate. Quarterly cash burn measures how much cash the company used over a single quarter. For readers following a potential public listing, the conditions investors described put the focus on whether OpenAI can turn the size of its user base into profits. [source](https://www.ithome.com/1/048/825.htm)

---

If you tested DT-OCR-1.0 on a real document containing prose, formulas and complex tables, which type of error would you check for first, and why?
