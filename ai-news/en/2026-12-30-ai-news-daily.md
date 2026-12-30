# AI Daily | Gemini code theft, Claude device checks and on-device speech recognition

> 发布日期:2026-12-30 · 类型:AI 热点日报

---

## 1. Google reports theft of code from two Gemini 4 models

Google said attackers entered a separate cloud testing environment on December 24–25 by exploiting a vulnerability involving employee login credentials. They obtained copies of some code from Gemini 4 Hydrogen and Gemini 4 Carbon, both of which had already been released publicly. Google said it found no signs that anyone had modified the models or accessed customer data or training data. The disclosure left open whether the attackers also took model weights.

For development teams, the incident highlights a practical question about access. A review of who can reach model code needs to cover the credentials used in testing environments as well as those used in production. [source](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

## 2. Anthropic apologizes for device checks in Claude Desktop

Anthropic said a system fingerprinting test designed to detect the resale of usage allowances went beyond what the company needed and that it had failed to explain the test adequately. The checks ran from December 15 through December 27 and involved fewer than 10% of accounts across the Free, Pro, Max and Ultra plans. Anthropic said the test did not read chat histories, documents or user input. It said it was deleting the data it had collected.

For users assessing the privacy of a desktop assistant, the scope of device checks matters alongside the handling of conversations and documents. Two details worth knowing are what the application examines on the device and how long it keeps the resulting data. [source](https://www.ithome.com/1/049/444.htm)

## 3. Telegram moves its TinyASR model to the Apache 2.0 license

Telegram’s TinyASR speech recognition model covers 75 languages and can run offline on a CPU alone. Each language pack takes up 30 to 38 MiB and contains about 60 million parameters. In its own evaluation, Telegram reported that TinyASR outperformed Whisper Small on 193 of the 197 test sets the two models shared.

The Apache 2.0 license allows developers to integrate the model into closed-source applications. The software package published on crates.io still carries a GPL-3.0 license. For teams choosing how to add offline transcription to an application, the distinction matters because the model and the package come with different licensing terms. [source](https://www.marktechpost.com/2026/12/29/telegram-tinyasr-apache-2-on-device-speech-recognition/)

## 4. OpenBMB releases an open-source desktop agent users can interrupt

OpenBMB has released the source code for CPM-o Desktop, a desktop agent built on MiniCPM-o 5.5. It supports full-duplex voice conversations, so users can interrupt the agent or ask follow-up questions while it works. They can also provide context through a camera or screen sharing, direct Codex and Claude Code by voice, and keep the agent’s multimodal memory on the local device.

For developers, the ability to speak while a task is underway makes it possible to point out a problem on screen and redirect the agent before it finishes. That can matter when the next step depends on what the user sees. [source](https://x.com/OpenBMB/status/2138104001665310735)

## 5. Meshy T3 launches with control over up to 25,000 quadrilateral faces

Meshy T3 is now available on the web, in the desktop app and through the API. Meshy says the new version produces continuous edge loops for easier mesh editing and more complete character faces. Creators can pair T3 with N1 Texture to make stylized game assets.

For teams that expect to revise a model after generation, the arrangement of edges affects how easily an artist can edit one area of the mesh. Control over the number of quadrilateral faces, or quads, also lets artists adjust the mesh to fit a project’s polygon budget. [source](https://x.com/MeshyAI/status/2138111309707432055)

## 6. Most AI agents in a customer service sample did not identify themselves

Bloomberg reported that Cresta examined 5.7 million customer service interactions over four weeks. AI agents accounted for less than 1% of those interactions, and most of the agents did not volunteer that they were bots. Some companies have begun reconsidering what information staff can disclose over the phone and have asked employees to strengthen their phishing awareness training.

The figures describe the interactions Cresta analyzed. For customer service teams, the practical challenge is deciding how to verify that a customer has authorized an agent to act on their behalf and which actions that authorization covers. [source](https://www.ithome.com/1/049/472.htm)

## 7. Oxford researchers use routine CT scans to assess inflammation around coronary arteries

Researchers at the University of Oxford developed an AI tool that detects subtle changes in the fat surrounding coronary arteries on routine, noncontrast CT scans. It uses a fat attenuation index (FAI) score to assess inflammation. Previously, this type of assessment required coronary CT angiography with an injection of contrast material.

The new approach requires no additional radiation or scanning time. Its potential value lies in using images already collected during routine scans to identify people at high risk years before a heart attack. [source](https://www.ithome.com/1/049/469.htm)

---

If you asked an AI agent to handle a customer service request for you, what information could it share directly and which actions would require your personal confirmation?
