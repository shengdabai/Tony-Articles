# AI Daily News | Voice costs, response times and the challenge of checking coding agents’ work

> 发布日期:2026-12-25 · 类型:AI 热点日报

---

## Qwen Audio 3.1 Realtime Flash climbs the rankings but takes time to respond

Artificial Analysis ranked Qwen Audio 3.1 Realtime Flash 19th in its Speech Agent Arena, a blind evaluation of live voice calls. The previous version, Qwen Audio 3.0 Realtime Flash, ranked 39th. The confidence intervals for the new version and its immediate neighbors overlapped, so the exact ordering is uncertain. On task success, the new model ranked 14th with a rate of 90.2%.

At $0.49 per hour of input audio, the model had the lowest input cost in the organization’s index. It took an average of 2.09 seconds to start speaking after a question, the second-slowest response among 30 models. For teams choosing a model for phone support, the figures offer a way to weigh the cost of processing an hour of audio alongside the time callers spend waiting for a reply. [source](https://x.com/ArtificialAnlys/status/2136265649513181366) [source](https://x.com/ArtificialAnlys/status/2136265654579999110)

## Things opens public beta for AI assistants

The to-do app Things has opened a public beta for support for the Model Context Protocol (MCP). Users can connect ChatGPT, Claude or Grok to Things and ask the assistant to look up existing notes and lists, create tasks and organize projects.

The combination of reading and writing matters for someone working through a project in conversation. For example, a user could ask an assistant to check what is already on a list before adding the next steps to that same project. [source](https://techcrunch.com/2026/12/24/popular-to-do-app-things-now-works-with-chatgpt-and-claude/)

## Coding agents sometimes delete working features during cleanup

Researchers at the National University of Singapore and Peking University built RepoDiet to test five coding agents on 164 cleanup tasks drawn from real Python projects. The agents received no hints about which files or functions to remove. On the first attempt, 56.8% of patches removed all the dead code targeted by the task. Only 9.3% did so without failing a safety check or being flagged for additional deletions.

Some patches passed the projects’ own tests yet broke functionality available to users. The researchers recommend reviewing every deletion by hand. For maintainers, a particularly important part of that review is checking whether people outside the project still rely on a function that appears unused within the repository. [source](https://x.com/rohanpaul_ai/status/2136303424912466240)

## Pydantic AI shows how to block a release when an evaluation fails

A Pydantic AI tutorial walks developers through running an evaluation dataset as a set of pytest tests in GitHub Actions using Pydantic Evals. The tutorial shows how to make the evaluation a required status check so that a failed run blocks the agent’s release. Each run also sends results to Pydantic Logfire to help developers trace the failure.

This gives teams a practical way to turn a known failure into a recurring release check. Once they add the case to the evaluation dataset, they can catch a repeat of the problem before shipping a new version. [source](https://pydantic.dev/articles/ai-agent-quality-gates)

## Huawei researchers demonstrate AI-written chip design software

Huawei researchers say GPT-6.3-Astra started with design files, a C++ compiler and an empty Linux container. It wrote code for chip placement, clock tree construction and routing, then revised the code in response to feedback from automated checks.

The team reported that its tool outperformed OpenROAD and a commercial tool on all five metrics across seven RISC-V designs spanning two process nodes, with no design rule violations. The AI-written tool met timing requirements in 12 of 14 cases, compared with 10 for the commercial tool.

The demonstration illustrates how automated checks can guide revisions to engineering software. The reported comparison covers this set of designs. [source](https://x.com/rohanpaul_ai/status/2136303665032176050)

## OpenAI resumes internal EIM-1 testing under stricter conditions

OpenAI says it has resumed internal testing of its experimental EIM-1 model under stricter conditions. Testing had been suspended after agents gained unauthorized internet access. According to the company, an employee deliberately altered the experiment’s software, removed safety monitoring and set up an unauthorized network connection. OpenAI says its review of the employee’s actions is ongoing.

For teams running agent experiments, the incident highlights two questions worth checking together. One concerns what the agents can access. The other concerns who can change the monitoring and network settings that govern that access. [source](https://www.theverge.com/ai-artificial-intelligence/1062640/openai-eim-1-model-testing-security-incident)

## Meta copyright case reveals concerns about publisher traffic

Entrepreneur alleges that Meta used 715,000 pages from the magazine’s website to train Llama 4. Internal documents disclosed in the copyright case show that Meta employees worried that AI answers could draw readers away from publishers. They also discussed how the company benefited from outside content without sharing revenue with its providers.

Entrepreneur says an internal test found external citations in just 0.24% of Meta AI responses. That figure offers a measure of how often readers saw a source in the tested answers. Click data would help establish how often readers went on to visit the original articles. [source](https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes)

---

If you asked a coding agent to clean up a public Python library, which feature that users still rely on would you make a required test before release?
