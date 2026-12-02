# AI News Digest | Open Weights, Inference Costs, and What Happens to User Data

> 发布日期:2026-12-02 · 类型:AI 热点日报

---

## Amazon Ergo scores 38 in a third-party evaluation

Artificial Analysis gave Amazon Ergo a score of 38 on its Intelligence Index v5.0.2. Ergo ranked first among the U.S. open-weight models in that evaluation and tied GPT-6.1 Terra at its medium reasoning setting. The score gives teams a basis for shortlisting a model. The ranking applies to the models covered by the evaluation, and the tie applies to the index and setting reported. Teams choosing a model still need to check its performance on their own tasks and estimate deployment costs separately. [source](https://x.com/ArtificialAnlys/status/2127880592868229498)

## Gemini 4 Hydrogen reaches paid Antigravity users

Google Antigravity made Gemini 4 Hydrogen available to paid users, including Pro, Ultra, and enterprise customers, for everyday coding and agent workflows. Google also demonstrated a repository maintenance task. The demo illustrates one way to use the model. Teams with eligible accounts can try a maintenance task from their own backlog and inspect the resulting changes and test results. That gives them a direct way to judge how the model handles the conventions and requirements of their codebase. [source](https://x.com/antigravity/status/2127893300874977416)

## Character.AI reportedly seeks to sell account data

TechCrunch reports that bankrupt Character.AI is seeking to sell data associated with about 21 million U.S. accounts. The report alleges that the data includes conversations, IP addresses, location metadata, and internal risk scores, and describes a $10 million bid. Completion of the transaction has yet to be independently confirmed. For users and organizations buying access to similar services, the report points to a specific question to raise when reviewing terms of service. Those terms may explain how stored conversations would be handled if the provider entered bankruptcy. [source](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/)

## OpenRouter compares two approaches to document Q&A

OpenRouter used 40 questions to compare accuracy and cost across document collections of 9,000, 66,000, and 330,000 tokens. Retrieval-augmented generation, or RAG, retrieves relevant passages for the model. Cache-augmented generation, or CAG, provides documents in context and uses caching. The provider's test offers a design that teams can reuse. Running both approaches on documents of the sizes they actually handle, with questions that reflect what users ask, can help teams judge how much accuracy they get for what they spend. [source](https://openrouter.ai/blog/insights/rag-vs-cag/)

## OpenRouter publishes a snapshot of text model prices

As of November 16, 2026, OpenRouter's sample of 354 paid text models had median prices of $0.41 per million input tokens and $1.93 per million output tokens. When OpenRouter weighted prices by actual traffic on its platform, the figures were $0.09 and $0.50, respectively. One calculation describes the middle of the catalog, while the other reflects the platform's usage mix. For a project budget, the relevant inputs are the models the project expects to use and its estimated volume of input and output tokens. [source](https://openrouter.ai/blog/insights/how-much-does-an-ai-token-cost/)

## DeepSeek opens its Ascend inference code

DeepSeek open-sourced the production inference code for DeepInfer on Huawei's Ascend platform. The release covers optimizations for core operators, communication, memory management, and task scheduling. DeepSeek says the code has served large-scale user traffic for DeepSeek V4.1 Flash. Teams planning a deployment on Ascend can inspect how DeepSeek implemented those parts of its serving system. They can then test the code with their own hardware and workloads to see how it performs under the conditions they expect to encounter. [source](https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg)

## Ai2 releases a research agent and a training framework

Ai2 released DR Tulu 2, an open-source deep research agent, alongside DR-Anything, a training framework that automatically builds simulated search environments. The framework gives researchers a way to create controlled search scenarios and observe how an agent looks for information within them. The distinction matters when evaluating a research tool. Behavior in a simulated environment can be studied under controlled conditions, while the agent's ability to find and verify information on live websites calls for a separate evaluation. [source](https://allenai.org/blog/dr-tulu2)

If you could run one small evaluation this week, which task would you choose and what metric would tell you the tool is worth keeping?
