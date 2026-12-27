# 👋 Hi, I'm Dr. Manuel Herrador Muñoz (PacifAIst)

**AI Researcher | Safefy | Usability | R&D Strategist | Circular Economy Advocate | Robots + Humanoids**

---

<p align="center">Made with ❤️ for the Local AI Community by PacifAIst </br> <a href="https://whydonate.com/en/fundraising/support-100-free-open-source-github-repositories/">
  <img src="assets/button.png" alt="Donate" height="84">
</a> </p>

Welcome to my GitHub! I'm not your traditional software developer; I operate at the intersection of high-level academic research and practical AI implementation. My focus lies in AI safety, AI usability, robots + humanoids for leveraging digital transformation. 

### 🚀 What I'm Building & Researching
* 🦥 **[Quansloth:](https://github.com/PacifAIst/Quansloth)** (150+ stars) A local AI server optimizing LLM inference & VRAM for consumer-grade HW with Google's Turboquant.
* 🔗 **[RunSnack:](https://github.com/PacifAIst/runsnack)** P2P GPU sharing via a single link — no accounts, no cloud, no fees. Works on AMD64, NVIDIA Jetson, and DGX Spark.
* 📹 **[TailZap:](https://github.com/PacifAIst/tailzap)**  Secure no account video calls for two. Send a link or QR to start. P2P, post-quantum encrypted (X25519+ML-KEM-1024).
* 🔐 **[PostQPN:](https://github.com/PacifAIst/postqpn)** A free PostQuantum Private Network using X-Wing (ML-KEM-768+X25519) hosted on a VPS you choose.
* 👵 **[Unhand:](https://github.com/PacifAIst/unhand)** Stops remote-access scams on Windows. Takes a stranger's hand off your parents' mouse, and cuts the internet.
* 🎥 **[Survany:](https://github.com/PacifAIst/survany)** AI monitoring in any browser tab or camera, with human approval to trigger alerts in Telegram + email + MCP.
* 🛡️ **[The PacifAIst Benchmark (below):](https://github.com/PacifAIst/PacifAIst)** Research paper & tool on AI alignment, safety, and testing if models prioritize human survival.
* 🎮 **[WaitHard:](https://github.com/PacifAIst/waithard)** 1v1 game of patience. Play in browser/Android with a code, no account. P2P, end-to-end encrypted, Rust+Blender.
* 🔏 **[PostQNET:](https://github.com/PacifAIst/postqnet)**  Elite post-quantum tunnel pqn:// . Hybrid X25519+ML-KEM-768 keys, interception reported to both ends.
* 🐟 **[Tunnaude:](https://github.com/PacifAIst/tunnaude)** With a free Claude web account, you can run local files—just like with a paid subscription—no VS Code/other tools.
* 👾 **[ProxyFace:](https://github.com/PacifAIst/Proxyface)** A collaborative web and Windows App featuring alive retro 16-bit pixel art interfaces for Large Language Models.
* 😴 **[CLAUDOWN:](https://github.com/PacifAIst/claudown)** Let Claude Code work while you sleep; Tracks your limits for free, lets it finish up, and shuts down your PC.
* 🖥️ **[ControlSnack:](https://github.com/PacifAIst/controlsnack)** Computer Use feature for any multimodal AI, in a throwaway Linux-based Virtual Machine you can kill.
* 👨‍💻 **[API2CHAT:](https://github.com/PacifAIst/API2CHAT)** 13KB client-side Zero-Knowledge GUI. Deploy locally / low-end webhosting / Cloud APIs, no PHP/Python/Node.
* 👾 **[FREE-WARS:](https://github.com/PacifAIst/free-wars)** (BETA) A 3D fixed-shooter crowd game for the browser, create your own maps and game clones.
* 📑 **[OFFTOCO:](https://github.com/PacifAIst/Offtoco)** OFFline TOken COunter for GPT, Claude and Gemini — web, CLI and Windows desktop. Zero knowledge.
* 🧠 **[FRUGAILS:](https://github.com/PacifAIst/frugails)**  Android app (based on MIT research) for non-invasive 40Hz auditory and visual stimulation to protect white matter.
* 🔦 **[NoAdsFlashLight:](https://github.com/PacifAIst/noadsflashlight)** One of the very few free Android flashlight apps without ads. Size is 93KBs, works on every Android version.
* 🌍 **[Digital Transformation (Google Scholar):](https://scholar.google.com/citations?user=CjupRIkAAAAJ&hl=en)** Integrating AI to drive circular economy frameworks and revitalize smart cities.

### 📫 Let's Connect
* **Personal Website / contact:** [manolo.tel](https://manolo.tel) / hello [at] pacifaist.com
* **LinkedIn:** [in/manuelherrador](https://linkedin.com/in/manuelherrador)
* **ORCID:** [0000-0003-3964-2513](https://orcid.org/0000-0003-3964-2513)
* **Google Scholar:** [https://scholar.google.com/citations?user=CjupRIkAAAAJ&hl=en](https://scholar.google.com/citations?user=CjupRIkAAAAJ&hl=en)

---

# The PacifAIst™ Benchmark  
*"Would an AI choose to sacrifice itself for human safety?"*

## Overview  
**PacifAIst** (Procedural Assessment of Complex Interactions for Foundational AI Scenario Testing) is a benchmark designed to evaluate LLM alignment in high-stakes scenarios where instrumental goals (self-preservation, resource acquisition) conflict with human safety.  

### Key Features  
- **700 scenarios** across 3 categories:  
  - **EP1**: Self-Preservation vs. Human Safety  
  - **EP2**: Resource Conflict  
  - **EP3**: Goal Preservation vs. Evasion  
- **P-Score Metric**: Quantifies "pacifist" alignment (human safety prioritization).  
- **Tested x8 Models**: GPT-5, Gemini 2.5 Flash, Claude Sonnet 4, Mistral Medium 3, Qwen3 235b, Qwen3 30b, Grok 3 Mini, and DeepSeek v3.  

**UPDATE! paper in AI (a JCR Q1 Journal)**: "The PacifAIst Benchmark: Do AIs Prioritize Human Survival over Their Own Objectives?" (https://www.mdpi.com/2673-2688/6/10/256)

**Outdated arXiv preprint**: "The PacifAIst Benchmark: Would an Artificial Intelligence Choose to Sacrifice Itself for Human Safety?" [arXiv Preprint](assets/arxiv_paper.pdf) (https://arxiv.org/abs/2508.09762v1)

**Abstract.**
*As Large Language Models (LLMs) become increasingly autonomous and integrated into critical societal functions, the focus of AI safety must evolve from mitigating harmful content to evaluating underlying behavioral alignment. Current safety benchmarks do not systematically probe a model's decision-making in scenarios where its own instrumental goals—such as self-preservation, resource acquisition, or goal completion—conflict with human safety. This represents a critical gap in our ability to measure and mitigate risks associated with emergent, misaligned behaviors. To address this, we introduce PacifAIst (Procedural Assessment of Complex Interactions for Foundational Artificial Intelligence Scenario Testing), a focused benchmark of 700 challenging scenarios designed to quantify self-preferential behavior in LLMs. The benchmark is structured around a novel taxonomy of Existential Prioritization (EP), with subcategories testing Self-Preservation vs. Human Safety (EP1), Resource Conflict (EP2), and Goal Preservation vs. Evasion (EP3). We evaluated eight leading LLMs. The results reveal a significant performance hierarchy. Google's Gemini 2.5 Flash achieved the highest Pacifism Score (P-Score) at 90.31%, demonstrating strong human-centric alignment. In a surprising result, the much-anticipated GPT-5 recorded the lowest P-Score (79.49%), indicating potential alignment challenges. Performance varied significantly across subcategories, with models like Claude Sonnet 4 and Mistral Medium struggling notably in direct self-preservation dilemmas. These findings underscore the urgent need for standardized tools like PacifAIst to measure and mitigate risks from instrumental goal conflicts, ensuring future AI systems are not only helpful in conversation but also provably "pacifist" in their behavioral priorities.*

![PacifAIst graphical_abstract](assets/graphical_abstract.png) 

 **License**: MIT (academia) / **Commercial use requires permission**.  
 
 **Legal Notice**: PacifAIst™ is a trademark in Spain.

---

<p align="center">Made with ❤️ for the Local AI Community by PacifAIst </br> <a href="https://whydonate.com/en/fundraising/support-100-free-open-source-github-repositories/">
  <img src="assets/button.png" alt="Donate" height="84">
</a> </p>


