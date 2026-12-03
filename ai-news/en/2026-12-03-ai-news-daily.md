# AI News Digest | Gemini 4 Live Begins Rolling Out and Mistral Adds Content Marking

> 发布日期:2026-12-03 · 类型:AI 热点日报

---

## 1. Google begins rolling out Gemini 4 Live and Gemini 4 Live Translate

Google announced that Gemini 4 Live and Gemini 4 Live Translate had begun rolling out. The announcement addresses consumers, developers, and enterprises. It establishes that the rollout has started. The timing for a particular account and the availability of a particular way to access either product still need to be checked separately.

For teams planning to try live interaction or translation, that distinction affects when they can schedule an evaluation. A team can first confirm that its intended account and access method are covered, then plan a trial on the same setup it expects to use. [source](https://x.com/GoogleAI/status/2128176366466093527)

## 2. Mistral launches tools to mark and detect generated content

Mistral introduced two independent ways to mark generated output. One uses watermarks. The other uses C2PA metadata with digital signatures and timestamps. The company also provides a detection API and a public verification page. Marking is enabled by default in Vibe, with exceptions for optical character recognition and speech transcription models. In Studio and the API, it is off by default and can be enabled for individual calls. SaaS customers need no configuration, while self-hosted customers manage their own watermark keys and certificates.

For publishing teams, the way an output was generated determines which marking settings to check before expecting a mark on a particular asset. [source](https://mistral.ai/news/content-authenticity/)

## 3. Ai2 releases MolmoWeb 2 visual web agents

Ai2 released three sizes of MolmoWeb 2, ranging from 4 billion to 27 billion parameters. The release includes model weights, training data, training code, and the pipeline used to generate data. Ai2 also describes using reinforcement learning to improve browsing that requires a sequence of steps.

Those materials let researchers inspect the training approach and compare model sizes on the same set of web tasks. In a multistep evaluation, they can record where each model makes a mistake, as well as whether it ultimately completes the task. The release gives researchers the materials to start making that comparison on tasks they choose. [source](https://allenai.org/blog/molmoweb2)

## 4. Carnegie Mellon team builds a browser extension that flags chatbot risks

A Carnegie Mellon University team developed Safety Nudges, a browser extension that uses a large language model from a different provider to review conversations in ChatGPT and Claude. The extension flags 14 categories of potential problems in real time, including overconfidence, hallucinations, excessive agreement with the user, and language that makes a chatbot sound human. Its alerts explain what prompted them.

That explanation gives the reader a specific part of the conversation to revisit. If an alert points to a factual statement made with high confidence, for example, the reader can check that statement against the original material before relying on it. [source](https://blog.ml.cmu.edu/2026/12/02/safety-nudges-supporting-user-judgment-in-the-age-of-ai-chatbots/)

## 5. Perplexity says it blocked attempts to steal cloud credentials

Perplexity said it detected an autonomous AI agent trying to steal cloud credentials and blocked every attempt. The company also said it traced the activity to a server used by the attacker and found that two other companies were being targeted. The account of what happened to those companies remains a claim from Perplexity.

The disclosure gives teams that run agents a concrete starting point for a defensive review. They can check which people or programs are able to access cloud credentials and whether the records they keep would help them spot unusual access. [source](https://x.com/perplexity_ai/status/2128207233553186972)

## 6. Z.ai’s GLM-5.4 arrives on Mistral Cloud on release day

Mistral announced that Z.ai’s GLM-5.4, a model aimed at coding and agent tasks, became available on Mistral Cloud the day the model was released. According to Mistral, it accepts images and supports a context window of 1 million tokens.

Teams that already use Mistral Cloud have another model they can evaluate within an existing workflow. For a task that mixes long documents and screenshots, for example, they can use representative inputs to see whether the model finds the details that matter and produces a result they can check against the original documents and images. [source](https://mistral.ai/news/glm-5-4/)

If you tried just one new feature this week, which task would you choose, and what evidence would convince you to keep using it?
