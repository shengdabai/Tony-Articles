# AI News Digest | Video Creation, Live Conversation, and Safety Verification

> 发布日期:2026-12-17 · 类型:AI 热点日报

---

## Meta introduces Muse Video 2 and Muse Image 2

Meta says Muse Video 2 can generate a single clip up to 30 seconds long with synchronized audio. It also supports stitching multiple scenes together, extending clips, and editing keyframes. Muse Image 2 provides image generation and editing in Muse and Meta AI. Artificial Analysis reports that Muse Video 2 placed first on five of its six video leaderboards and led the runner-up by more than 50 Elo rating points in text-to-video with audio. For creators, those rankings offer a starting point for choosing what to try. A test using their own storyboard can show whether repeated edits preserve the visuals and sound they want to keep. [source](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/) [source](https://x.com/ArtificialAnlys/status/2133359406905761985)

## Google announces two models for live audio and video conversations

Google announced Gemini Live 1 and Gemini Live Duplex 1, both designed for real-time conversation using audio and video. Gemini Live Duplex 1 supports full-duplex interaction, which allows input and output to overlap. For teams building voice assistants, a concrete test is to have someone add a detail or correct an instruction while the assistant is still speaking. The team can observe how promptly the assistant handles the interruption and check whether its next response reflects the updated intent. Those are two distinct aspects of the same exchange, and both matter when a user needs to change course mid-conversation. [source](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

## Amazon reports AI-assisted verification of compiled cryptographic code

Amazon Science reports that its team used GCC and Clang at multiple optimization levels to produce 11 binaries. It used Claude Opus 5.5 to help prove their functional correctness against a formal specification for ML-KEM. The reported time for each binary's proof was up to three days. The work matters because the verification reaches the compiled artifacts that actually run. When engineers assess whether the proofs cover their own deployment, they can check which binary they use and how it was compiled. Those details determine whether the artifact they intend to run falls within the reported verification scope. [source](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level)

## Four state attorneys general seek a halt to high-risk AI development and releases

TechCrunch reports that the attorneys general of Rhode Island, Kentucky, New Mexico, and New Hampshire sued several companies, including OpenAI, Anthropic, and Meta. They asked a federal judge to halt development and release of high-risk AI systems until their safety can be independently verified. In separate coverage, TechCrunch reported that newly disclosed sworn testimony from former researchers alleges that Anthropic relaxed safety requirements before releasing Claude Opus 4 and that OpenAI allowed release teams to approve their own safety cases. The allegations remain independently unconfirmed. The case is worth following for how the court handles the request for independent verification and what evidence it considers sufficient to support that request. [source](https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/) [source](https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/)

## Perplexity makes Hydra 1 Flash weights available

Perplexity says it has made the Hydra 1 Flash model weights and a standalone harness available and published a research paper. The weights are hosted on Hugging Face, and the harness code is hosted on GitHub. For teams that want to evaluate the model themselves, the weights and harness provide a way to run tests in their own environment. Keeping a record of the weight version and runtime settings gives another team member the details needed to repeat an evaluation and makes it easier to trace what changed when a later test uses a different configuration. [source](https://x.com/perplexity_ai/status/2133248617842622697)

## Gemini Titanium is available to approved partners

Google DeepMind announced Gemini Titanium, a model designed for cyber defense. Access is available to approved partners through the new Fairwind Beacon tier. For security teams, access determines whether they can schedule an internal evaluation. A team that receives access can pick an existing defensive task, identify who will review the model's output, and decide how to measure performance in the trial. Starting with a task the team already performs gives reviewers a familiar workflow against which to assess the output. [source](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)

If you could try one new AI capability this week, which task would you choose, and what evidence would convince you to make it part of your regular workflow?
