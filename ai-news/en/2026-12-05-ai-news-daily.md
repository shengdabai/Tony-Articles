# AI Daily Digest | Model Releases, Desktop Workflows, and Government Procurement
> 发布日期:2026-12-05 · 类型:AI 热点日报

---

## MiniMax releases M4, and Artificial Analysis scores it at 47

MiniMax released M4 with a 1 million-token context window, 2.74 trillion total parameters, and 66 billion parameters active per token, according to the company’s specifications. Artificial Analysis reported a score of 47 on its Intelligence Index, up 28 points from M3’s score of 19 and level with Kimi K3.1 Pro (max). For teams working with long documents or large codebases, the context window helps establish how much material may fit in a single request. The index provides a separate point of comparison. A test with the team’s own material can check whether the model retrieves the details that matter to the task and record what it costs to complete that task. [source](https://www.minimax.io/blog/m4) [source](https://x.com/ArtificialAnlys/status/2128949346867843393)

## Amazon releases Chronos-3 with text-guided forecasting

Amazon released Chronos-3, a time-series forecasting model available in five sizes from Tiny to Large. It can use natural-language descriptions as additional input when making a forecast. Amazon says the Large version ranked first on fev-bench, GIFT-Eval, and TIME, and that the Base version was more accurate than Chronos-2 on 90% of the tasks tested. In a hypothetical retail example, a team could provide information about an upcoming promotion alongside historical sales figures. Using past data, the team could compare forecast errors with and without the written description. That would help it decide whether supplying text improves the forecasts it actually uses and makes the extra input worth maintaining. [source](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language)

## Comfy Agent arrives in ComfyUI Desktop

Comfy announced that Comfy Agent is now available in ComfyUI Desktop. The desktop app uses the same agent as Comfy Cloud, and the agent can build and run workflows using a local GPU, local models, and custom nodes. The release gives creators who already maintain a desktop setup a way to evaluate the agent with the resources they use for production. A practical test could start with one familiar project and check whether the agent selects the intended models and custom nodes, whether the resulting workflow runs on the creator’s hardware, and which steps still need manual adjustments. Those checks can help a creator decide where the agent fits into an existing workflow. [source](https://blog.comfy.org/p/comfy-agent-is-now-available-in-desktop)

## OpenAI announces a statewide government agreement with California

OpenAI announced a statewide agreement with California under OneGov 2.0. Eligible state and local government agencies can access ChatGPT Enterprise with the monthly per-user platform fee waived and a 50% discount on usage charges. The terms include zero minimum seats and zero minimum spending commitment. Agencies apply by submitting Form 20A through California’s OpenAI listing. These terms give agencies considering a small trial a basis for estimating the budget from expected usage. An agency can define the work it wants to test, estimate how much usage the trial would generate, and use that estimate to plan spending. Actual spending will depend on how much the agency uses the service. [source](https://openai.com/index/expanding-ai-access-california-government)

## Replit enables hybrid key exchange for published apps

Replit says it enabled hybrid key exchange with support for post-quantum cryptography across all apps published on its platform. According to Replit, users do not need to change their configurations for this rollout. Hybrid key exchange combines conventional and post-quantum methods when establishing an encrypted connection. Replit lists upgrades to its remaining internal systems as future work. For teams that use a managed hosting platform, the scope of the change matters when documenting how an app’s connections are protected. If a published app relies on an external service, the team can check the encryption settings for the app’s public entry point and for the separate connection to that service. [source](https://replit.com/blog/encryption-y2k-moment)

**Question of the day** If you could choose one of these developments for a small trial, what metric would determine whether to expand its use?
