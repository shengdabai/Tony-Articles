# AI Daily Briefing | Live Voice Conversations, Image Editing and a Training Data Dispute

> 发布日期:2026-12-31 · 类型:AI 热点日报

---

## 1. Qwen-Audio-4 launches with three speech models

Tongyi Lab released the Qwen-Audio-4 family, with separate models for real-time interaction, speech synthesis and speech recognition. Qwen-Audio-4-Live is designed for live conversations. Qwen-Audio-4-TTS turns written text into speech, while Qwen-Audio-4-ASR converts spoken words into text.

For developers, the task a product needs to perform offers a starting point for choosing among the three. A tool that produces a transcript from a recording calls for speech recognition. An app that reads an article aloud needs speech synthesis. A voice assistant that lets users talk through a question in real time is the intended use case for Live. [source](https://mp.weixin.qq.com/s/4ZkaFTSIvdC6BwATQPYWgA)

## 2. Qwen-Image-3.5 adds support for multi-turn editing and transparent backgrounds

Alibaba’s Qwen team released Qwen-Image-3.5 for text-to-image generation, image-to-image generation and editing across multiple turns. A single request can include up to 10 reference images. The model can generate RGBA images with a transparency channel and render text in dozens of languages. The team demonstrated a sequence of up to 500 outfit changes. That figure comes from a demonstration.

According to leaderboard results shared by Qwen, the model ranked fifth on the Artificial Analysis image editing leaderboard and first in the category for adding, removing or replacing objects. On Image Edit Arena, it tied for third place with a score of 1,481.

For design teams, transparent backgrounds make it easier to place an image in different layouts. Teams that primarily replace objects in existing images may find the ranking for that specific task more relevant to their work than the overall leaderboard. [source](https://qwen.ai/blog?id=qwen-image-3.5) [source](https://x.com/Alibaba_Qwen/status/2138230079004327947) [source](https://x.com/Alibaba_Qwen/status/2138191457811054765)

## 3. MiniCPM-o 5.5 is released as an open-source multimodal agent model

ModelBest released MiniCPM-o 5.5 as an open-source, full-duplex multimodal agent model. The team describes it as a mixture-of-experts model with a 35B-A3B architecture. It brings live audio and video streams, spoken responses, reasoning and tool calls together on a single timeline.

Full-duplex interaction allows the model to keep receiving input while it speaks. For developers building a live assistant, one scenario worth testing is a change of instructions midway through a task. Suppose the assistant is calling a tool and explaining its progress aloud. The user adds a new requirement. The test is whether the assistant adjusts its next action in time to account for the change. [source](https://mp.weixin.qq.com/s/x-itVUgK63lHckFGfgbkSw)

## 4. LLaDA3.0-Live gets quantized weights for local voice conversations

Ant Group’s inclusionAI released quantized GGUF weights for LLaDA3.0-Live on Hugging Face. Developers can use llama.cpp to run real-time voice conversations locally. According to the project description, the model can detect an interruption while its response is playing and adjust what it says next.

The release gives developers a way to test how the assistant handles interruptions on the device they plan to use. In a sample test, a user could correct a date while the assistant is reading it aloud. Two things to observe are how quickly the assistant stops speaking and whether it uses the corrected date when it resumes. [source](https://huggingface.co/inclusionAI/LLaDA3.0-Live-GUFF)

## 5. LLaDA3.0-Air-Preview uses self-speculative decoding

Ant Group’s inclusionAI released LLaDA3.0-Air-Preview, a vision-language model with more than 100 billion parameters, on Hugging Face. The preview uses a decoding method called Self-Spec. It drafts several tokens in parallel through block diffusion, then checks the draft in a single autoregressive pass.

The same model handles both drafting and verification, so developers can deploy it without a separate draft model. For teams evaluating inference speed, the relevant measure is how long generation takes on their target hardware with the kinds of inputs they expect to process. [source](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview)

## 6. Report alleges SpaceX used Claude responses to train Grok

The Decoder summarizes a New York Times investigation based on interviews with more than a dozen current and former SpaceX employees and a review of internal memos. According to the report, a SpaceX team spent more than a year comparing Grok’s answers with those of Anthropic models. The report alleges that the team sometimes used Claude responses directly as training data for Grok in violation of Anthropic’s terms of service.

The report also says SpaceX cut off the relevant access and shut down the training project after Anthropic executives complained. The allegations remain independently unverified.

The dispute raises a question about permitted uses of model outputs. Before moving responses collected for evaluation into a training dataset, teams need to check whether the service terms allow that use. [source](https://the-decoder.com/elon-musks-spacexsi-reportedly-trained-grok-on-claudes-answers/)

---

If your team plans to reuse model evaluation samples for training, which records can establish where each sample came from and what uses are permitted?
