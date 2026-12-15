# AI Agents: "So AI Will Save Us?" 


## 1. AI Whistlestop Tour
- AI has evolved rapidly over the last 10 years via a mix of techniques: Reinforcement Learning, Evolutionary Programming/Genetic Algorithms, Feedback Learning, Deep Learning, Human-in-the-Loop (HITL), and Retrieval-Augmented Generation (RAG).
- This has happened alongside a massive increase in available training data: computer logs, photographs/film, TV/film subtitles, and sensor data (temperature, climate, medical, etc.).
- Key point: "AI" is not one single technique but rather an umbrella term for many different, combined methods.

## 2. AI "Training"
- Human labor is still important in "AI training": companies pay human experts to generate/label/correct training data.
- Back-of-envelope economics discussed in the lecture: expert training rates range roughly $10–250/hour depending on domain; one example company (Micro1) advertises ~180 full-time staff, and is just one of 20+ companies doing this kind of work, implying a large, distributed, human-labor-intensive pipeline behind "AI" systems.
- What happens when the labeled answer is wrong or imprecise? How much of the existing web's content was itself human-created in the first place? How is all this training data kept up to date over time?
- AI can be thought of as "crystallised intelligence of a particular moment", a snapshot, not a continuously live understanding.

## 3. Training Data
- Real training datasets are hosted and versioned like software artifacts (e.g. on Hugging Face Datasets), agentic/finance dataset (NVIDIA's Nemotron-SFT-Agentic-Finance-v1) with roughly 788,000 rows, example of dataset scale.
- Training data built specifically for YARA rule generation (YARA = a tool for writing patterns/signatures to identify malware).
- Takeaway: training data is often domain-specific and purpose-built (e.g. "agentic finance" or "malware signature" datasets), not just generic scraped text.

## 4. Eternal November: Coding Agents — ARTEX Case Study
Real-world case study of an AI coding/pentest agent.

**What is ARTEX?** An open-source, self-hosted AI agent harness written in Go (with a Next.js console and PostgreSQL backend) that automates end-to-end penetration testing from natural-language objectives.

**Core architecture:**
- *Model-agnostic*: connects to external APIs (Claude, GPT, DeepSeek) or local models.
- *Planner Agent*: breaks a plain-language goal into actual attack steps.
- *Worker Agents*: use standard tools (e.g. nmap, scanners) and custom MCP plugins to execute those steps.
- *Shared state*: logs discoveries so agents can build on each other's findings.

**Capabilities & threat context:**
- Primary focus: web app & API flaws - SQLi, XXE, SSRF, IDOR, auth bypass, credential stuffing.
- Dual-use reality: released July 2026 for authorized security testing; the original repository was removed in October 2026 after widespread abuse.
- Impact: despite removal, active forks remain widespread, which keeps enabling misuse.

**Why it matters:** approximately 1,500 GitHub hits exist for ARTEX clones, many of which have probably been backdoored. *Do not run this on any computer you care about, or your home network*, if you want to experiment with it, talk to an instructor about safe facilities to do so.

A tool built for legitimate security testing (an AI pentest agent) is simultaneously a ready-made attack tool once released, and once "in the wild," withdrawal doesn't remove the risk, forks exist and may be compromised (a supply-chain risk layered on top of the tool's original dual-use risk).

## 5. AI or UI?
- Core argument: a lookup table isn't intelligent, and neither is a natural-language interface on its own, but a natural-language interface does make using computers easier.
- Example: the process flow for mortgage authorization at a small bank — framing the question of whether an "AI agent" automating such a workflow is genuinely reasoning about the decision, or just providing a more convenient interface over an otherwise fixed, rule-based process.

## Further Studies (Q&A)
- Could just downloading and running something like ARTEX "out of curiosity" get you in legal trouble, even if you never attack a real target?

- No, but scanning/attacking something you don't own without authorization is illegal, regardless of intent. Also: many clones are likely backdoored, so just running one could compromise your own machine.


- Is an AI pentest agent actually doing something new, or is it just Nmap/Metasploit with a chatbot on top?
- No, Worker Agents call the same tools(nmap, scanners). The Planner Agent just chains those calls from a plain-language goal instead of a human deciding each step. Lowers the barrier, doesn't add a new technique.
