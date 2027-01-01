<p align="center">
  <img src="assets/owd-mark.svg?v=27a293ca0c" width="72" height="72" alt="Open World Discovery: exploring beyond a known boundary">
</p>

<h1 align="center">Awesome Open World Discovery</h1>

<p align="center">
  <strong>Acquire evidence. Discover mechanisms. Learn to discover.</strong><br>
  A curated research guide to discovery agents, learning methods, and evaluation.
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="#contents"><img src="https://img.shields.io/badge/works-2382-2563eb?style=flat-square" alt="2382 curated works"></a>
  <a href="docs/benchmarks.md"><img src="https://img.shields.io/badge/environment_profiles-525-0f766e?style=flat-square" alt="525 environment profiles"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/contributions-welcome-7c3aed?style=flat-square" alt="Contributions welcome"></a>
</p>

<p align="center">
  <a href="https://owd-ai.github.io/awesome-open-world-discovery/">Research observatory ↗</a> · <a href="#what-is-owd">What is OWD?</a> · <a href="#why-owd">Why this focus?</a> · <a href="#updates">Latest papers</a> · <a href="#contents">Browse the list</a> · <a href="CONTRIBUTING.md">Contribute</a>
</p>

<p align="center"><sub>Literature checked through 2027-01-01 · Papers, author blogs, code, and benchmarks</sub></p>

<a id="what-is-owd"></a>

## 🧭 What is Open World Discovery?

> **Our working definition:** Open World Discovery connects research on how agents acquire, construct, and revise knowledge through exploration and learning in incompletely understood or changing worlds. This broad agenda brings together discovering unknowns, developing verifiable and reusable knowledge, and improving the ability to discover.

The central loop connects **hypotheses, informative actions, evidence, and revision**. Its outputs should be checked against independent observations, interventions, or executable/formal verifiers. Learning to discover asks how experience improves this loop across investigations.

![A discovery agent sends experiments to a partially known world, revises its hypotheses using returned evidence, and can expand its knowledge boundary. A separate learning loop improves discovery across investigations.](assets/open-world-discovery.png)

[View the diagram at full size](assets/open-world-discovery.png)

**What makes the world open?** The current model or problem formulation may be incomplete: evidence can call for a different mechanism, a new variable, or a revised question. Openness is relative to what the agent is given and allowed to change. Bounded discovery tasks help study individual components; see the [scope guide](docs/taxonomy.md#positioning).

<a id="why-owd"></a>

### Why Open World Discovery?

<a id="related-directions"></a>

Discovery involves deciding what to investigate, gathering evidence, testing explanations, and carrying knowledge into future investigations. Representations, reasoning, training, and agent systems each contribute to this process.

**We use Open World Discovery as a shared research agenda connecting these contributions.** It brings together work on learning from unknowns, generating and validating discoveries, and improving discovery capabilities over time. By organizing methods, systems, and evaluation around common questions, this list aims to help researchers understand how individual advances can support the discovery process as a whole. See [the research scope and connections to related fields](docs/taxonomy.md#positioning).

**Download the catalog:** [BibTeX](references.bib) · [JSON](data/resources.json)

<a id="updates"></a>

## 📰 Latest Papers

**[Explore the research observatory →](https://owd-ai.github.io/awesome-open-world-discovery/#updates)**

The latest 10 source-checked papers from our daily monitor · Updated 2027-01-01.

Visit the website for summaries, figures, today's updates, and the full research library.

| Date | Paper |
| --- | --- |
| 2026-12-31 | [The Return of Classical Operators: Medical Image Segmentation in the LLM Era](https://arxiv.org/abs/2612.50249) |
| 2026-12-31 | [Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement](https://arxiv.org/abs/2612.50976) |
| 2026-12-31 | [ReThink: Hierarchical Recurrent Thinking for Autonomous Research](https://arxiv.org/abs/2612.50127) |
| 2026-12-31 | [Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement](https://arxiv.org/abs/2612.50975) |
| 2026-12-31 | [Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents](https://arxiv.org/abs/2612.50973) |
| 2026-12-31 | [It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers](https://arxiv.org/abs/2612.51119) |
| 2026-12-31 | [GROVE: Guiding Diverse Exploration for Autonomous Scientific Problem Solving](https://arxiv.org/abs/2612.50156) |
| 2026-12-31 | [FlemingBench: How Many Scientific Discoveries Are Our AI Agents Missing?](https://arxiv.org/abs/2612.50532) |
| 2026-12-31 | [Fenjue & Sharinga: Dual-Loop Verifiable Recursive Self-Improvement for Extreme Single-Stream and Multi-Concurrency LLM Serving](https://arxiv.org/abs/2612.50314) |
| 2026-12-31 | [DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models](https://arxiv.org/abs/2612.51192) |

<a id="contents"></a>

## 🗂️ Contents

| Topic | Research question | Works |
| --- | --- | ---: |
| 📚 [Discovery Foundations](#foundations) | What constitutes a discovery? | 100 |
| 🧩 [Discovery Representations](#causality) | What representations enable discovery? | 301 |
| 🔬 [Discovery Reasoning](#sci_methods) | How should agents formulate and test hypotheses? | 171 |
| 🧠 [Discovery Training](#learning) | How can we train agents to discover? | 426 |
| 🔄 [Continual Discovery](#adaptation) | How can agents learn from ongoing investigations? | 272 |
| 🛠️ [Discovery Systems](#systems) | How can we build reliable discovery systems? | 431 |
| 🌱 [Open-Ended Discovery](#open_ended) | How can agents expand the scope of discovery? | 165 |
| 📊 [Discovery Evaluation](#benchmarks) | How can we measure progress in discovery? | 516 |

[🔗 Related lists](#related) · [🤝 Contributing](#contributing)

Each work appears once under its primary contribution; see the [classification guide](docs/taxonomy.md#categories) for category scopes. Entries are grouped by publication year, newest first. Each work keeps its paper, code, project, and dataset links together, followed by authors and paper-time affiliations. Full attribution is recorded in the [catalog data](data/resources.json).

<a id="foundations"></a>

## 📚 Discovery Foundations

*What constitutes a discovery?*

### 2026

- <a id="paper-0e0c8872a73c3b25"></a>**"Alongside us and not against us": Scientists on How Scientific AI Agents Can be Developed Responsibly** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04648)* · [Paper](https://arxiv.org/abs/2612.04648)<br>
  Malia Morgan et al. · Allen Institute for AI; Carnegie Mellon University; University of New Mexico
- <a id="paper-7f97e50e596587a9"></a>**3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17181)* · [Paper](https://arxiv.org/abs/2612.17181) · [Project](https://halley-lab.github.io/3d-coding)<br>
  Junwei He et al. · Halley-Lab; THU; UIUC; +18 institutions
- <a id="paper-7c2e98f772c31d33"></a>**A Conditional No-Hair Theorem for Transformers: How Language Models Forget Their Prompt** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24133)* · [Paper](https://arxiv.org/abs/2610.24133) · [Code](https://github.com/ShuyangenFrance/no-hair-transformers)<br>
  Shuyang Xiang · Independent researcher
- <a id="paper-b6fcfae4fb9b0e9d"></a>**A CPU Inside an LLM: Zero-Gradient Compilation of Exact Circuits into Pretrained Weights** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26450)* · [Paper](https://arxiv.org/abs/2611.26450)<br>
  Tanmay Sah · Independent Researcher
- <a id="paper-57052b4cd1377f60"></a>**A Kinetic Theory of the Gated Self-Evolving LLM Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.03243)* · [Paper](https://arxiv.org/abs/2610.03243)<br>
  Haipeng Wang · Neusoft Corporation
- <a id="paper-2ae32666a24a964b"></a>**A possible path towards intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02533)* · [Paper](https://arxiv.org/abs/2612.02533)<br>
  Carlo A. Trugenberger, Tobias Hartung, M. Cristina Diamantini, Karl Jansen · New York University Abu Dhabi; SwissScientific Technologies; Northeastern University - London; +3 institutions
- <a id="paper-9b79ff54b3105ab3"></a>**A Self-Evolving Agent Runs Like a Gas: Describing and Predicting Its Evolution with Fluid Dynamics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20584)* · [Paper](https://arxiv.org/abs/2611.20584)<br>
  Haipeng Wang · Neusoft Corporation
- <a id="paper-31ce154c793d831c"></a>**A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11873)* · [Paper](https://arxiv.org/abs/2612.11873) · [Code](https://github.com/agent-lab/em-policy-optimization-survey)<br>
  Adrian Mircea Nenu et al. · The University of Manchester; Aalto University
- <a id="self-evolving-survey"></a>**A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence** · *[TMLR 2026](https://openreview.net/pdf?id=CTr3bovS5F)* · [Paper](https://arxiv.org/abs/2507.21046) · [List](https://github.com/CharlesQ9/Self-Evolving-Agents)<br>
  Huan-ang Gao et al. · Princeton University; Princeton AI Lab; Tsinghua University; +14 institutions
- <a id="paper-2ea4b0879b92b858"></a>**A System Dynamics Model for Physical Limits on Recursive Self-Improvement in Artificial Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40616)* · [Paper](https://arxiv.org/abs/2612.40616)<br>
  Syed Haseeb Shah · Kyung Hee University
- <a id="paper-ccc4bb25070cba87"></a>**A Unified Theoretical Framework for AI-Empowered Research: Unifying Ecosystems, Processes, Collaborations, and Thinking Paradigms** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32208)* · [Paper](https://arxiv.org/abs/2612.32208)<br>
  Feng Xiong, Xinguo Yu, Hon Wai Leong, Anran Ma · Faculty of Artificial Intelligence in Education, Central China Normal University; Department of Computer Science, National University of Singapore
- <a id="paper-d68d8a33278df6f4"></a>**ACORN: AI CO-Scientist Reporting Norms** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39484)* · [Paper](https://arxiv.org/abs/2611.39484) · [Project](https://acorn-checklist.github.io/)<br>
  Yara Kyrychenko, Jon Roozenbeek · University of Cambridge; Vrije Universiteit Amsterdam
- <a id="paper-8dc405e749935d4d"></a>**Advances in Agentic Computer Graphics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01860)* · [Paper](https://arxiv.org/abs/2611.01860)<br>
  Hengyu Liu et al. · University of Texas at Austin; Stanford University; Simon Fraser University; +2 institutions
- <a id="paper-2ef94c45e113c85e"></a>**Agentic Economies for Autonomous Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.31562)* · [Paper](https://arxiv.org/abs/2609.31562)<br>
  Nenad Tomašev et al. · Google DeepMind
- <a id="paper-f0ba692ce155d9d4"></a>**AI for Science in Space: Orbital Laboratories, Planetary Fieldwork, and Embodied Autonomy** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39689)* · [Paper](https://arxiv.org/abs/2610.39689)<br>
  Zizhe Wang et al. · Astroup Lab; Harbin Institute of Technology, Beijing Research Institute; Peking University
- <a id="paper-663c45b308182702"></a>**Audit the Scaffold, Not the Checkpoint: A Stationarity Dichotomy for Recursive Self-Improvement in Agentic Coding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34924)* · [Paper](https://arxiv.org/abs/2609.34924)<br>
  Sebastian Bobadilla-Suarez, Bob Suh, Ryan Fortin · OnCorps
- <a id="paper-ea8299ea963b49c5"></a>**Avatar Intelligence: Amplifying Human Agency Through Persistent Personal Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03092)* · [Paper](https://arxiv.org/abs/2611.03092)<br>
  Zheng Wu et al. · Shanghai Jiao Tong University; National University of Singapore; Shanghai University
- <a id="paper-f7d99db0c10b4603"></a>**Beyond Federated Learning: Decentralized Agentic Systems for Self-Evolving Clinical Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35453)* · [Paper](https://arxiv.org/abs/2610.35453)<br>
  Haoyuan Li, Mathias Funk, Aaqib Saeed · Eindhoven University of Technology
- <a id="paper-783253468be6f78b"></a>**Beyond Generations: Toward Self-Evolving Agentic Wireless Networks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09751)* · [Paper](https://arxiv.org/abs/2612.09751)<br>
  Jun Zhang et al. · Hong Kong University of Science and Technology
- <a id="paper-e7d4b4cbecd5681d"></a>**Building Trustworthy Household Robots through Open-World Safety** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14034)* · [Paper](https://arxiv.org/abs/2610.14034)<br>
  Yu-Lin Tsai et al. · University of California, Berkeley
- <a id="paper-2ebaaa0f2ac10f66"></a>**Can Latent Reasoning Drive LLM Outputs Without a Trace?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31015)* · [Paper](https://arxiv.org/abs/2611.31015)<br>
  Tomer Ashuach et al. · Technion – Israel Institute of Technology; Google Research
- <a id="causal-agents"></a>**Causal Discovery in the Era of Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2606.23608)* · [Paper](https://arxiv.org/abs/2606.23608)<br>
  Yujia Zheng et al. · Carnegie Mellon University; Mohamed bin Zayed University of Artificial Intelligence
- <a id="paper-e82a08711752a9e8"></a>**Characterizing Latent Reasoning Dynamics in LLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02425)* · [Paper](https://arxiv.org/abs/2612.02425)<br>
  Prateek Humane et al. · Mila – Qu´ebec AI Institute; Universit´e de Montr´eal; Capital One; +1 institutions
- <a id="paper-7fabe26ca5c43e1f"></a>**Co-Recursive Semantic Self-Extension: A Mathematical Foundation for Open-Ended Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31097)* · [Paper](https://arxiv.org/abs/2610.31097)<br>
  Simon Hegelich et al. · GaiaLogic Unipessoal Lda.; Nanyang Technological University, Singapore; University of Macau
- <a id="paper-7e23a4fd15cf05e5"></a>**Coarse-Grained Dynamics and Scaling Laws of Multi-Agent Collective AutoResearch** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32244)* · [Paper](https://arxiv.org/abs/2612.32244)<br>
  Hanchun Wang · Department of Applied Mathematics and Theoretical Physics, University of Cambridge
- <a id="paper-666e2801a5edaec7"></a>**Coding2Anything** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11844)* · [Paper](https://arxiv.org/abs/2612.11844) · [Project](https://github.com/OpenDCAI/Coding2Anything)<br>
  Ke Wang et al. · Tsinghua University; Renmin University of China; Peking University; +4 institutions
- <a id="paper-97325dbe72ff7e14"></a>**Constant Share: Compute-Optimal Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45343)* · [Paper](https://arxiv.org/abs/2612.45343)<br>
  Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad, Sheng He · Harvard University; Massachusetts Insti-
tute of Technology (MIT); Purdue University
- <a id="paper-e7cbdbd241fc8da5"></a>**Deep Learning and Causal Inference in Preclinical Drug Discovery: From Prediction to Causal Evidence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17861)* · [Paper](https://arxiv.org/abs/2612.17861)<br>
  Siddhesh Kulkarni et al. · Bristol Myers Squibb; Eli Lilly and Company; Pfizer Inc.
- <a id="paper-be65e818efe095a3"></a>**Designing Human-AI Collaborative Science: The 9A Framework** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22948)* · [Paper](https://arxiv.org/abs/2610.22948) · [Code](https://github.com/ZihanZheng2000/human-ai-collaborative-science-framework)<br>
  Zihan Zheng, Linyue Pan, Xin Lan · University of Illinois Urbana–Champaign; Tsinghua University; Michigan State University
- <a id="paper-6cab8b57ae56d5dd"></a>**Designing Institutions for Autonomous AI** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17114)* · [Paper](https://arxiv.org/abs/2611.17114) · [Project](https://moltjournal.org)<br>
  Petter Törnberg · Institute for Logic, Language and Computation (ILLC), University of Amsterdam
- <a id="discovery-foundation-models"></a>**Discovery Foundation Models: Toward Open-Ended Discovery Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.15973)* · [Paper](https://arxiv.org/abs/2609.15973) · [Research resources](https://github.com/Gen-Verse/DFM-Plans) · [Project](https://phai-labs.com/collaborate/)<br>
  Ling Yang, Zhenfei Yin, Yingcheng Wu · DFM Scientist Collaboration Program
- <a id="paper-e3fb13156f94a411"></a>**Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25599)* · [Paper](https://arxiv.org/abs/2612.25599)<br>
  Siqi Zhu, Zhanyang Jin, Suozhi Huang, Jiaxuan You · University of Illinois Urbana Champaign; Princeton Univer-
sity
- <a id="paper-bd480dfba3ada5d0"></a>**Does Scaling Toward AGI Depend on What System-1 Lets System-2 Execute?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39497)* · [Paper](https://arxiv.org/abs/2610.39497) · [Project](https://cheemswang.github.io/blogs/sys1-sys2-codesign.html)<br>
  Qi Wang et al. · Tsinghua University
- <a id="paper-471b7426593a88f6"></a>**Embodied AI for Scientific Discovery: From Physical Action to Scientific Evidence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04371)* · [Paper](https://arxiv.org/abs/2611.04371)<br>
  Wenhao Xu et al. · Zhengzhou Police University; Qilu University of Technology (Shandong Academy of Sciences); Shandong Computer Science Center; +5 institutions
- <a id="paper-dba44e8c0cbb6334"></a>**Evidence-Governed Adoption of Self-Generated Updates in Autonomous AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16378)* · [Paper](https://arxiv.org/abs/2611.16378)<br>
  Subodh Lonkar · Independent Researcher
- <a id="paper-0114a6f3ab1bd81d"></a>**Evolutionary Computation for Trustworthy AI: From Attacks and Defenses to Self-Evolving Era** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.02996)* · [Paper](https://arxiv.org/abs/2610.02996)<br>
  Junhao Dong et al. · Nanyang Technological University; Center for Frontier AI Research, Institute of High Performance Computing, A*STAR; Google; +2 institutions
- <a id="paper-71d5d311cc1af97a"></a>**Evolutionary Safety of Recursive Self-Improving AI: Taxonomy, Risk Discovery, and Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.31186)* · [Paper](https://arxiv.org/abs/2609.31186) · [Project](https://chaunceykung.github.io/evolutionary-safety-rsi/) · [Project](https://github.com/ChaunceyKung/awesome-evolutionary-safety)<br>
  CHANG GONG et al. · Institute of Computing Technology, Chinese Academy of Sciences; The Hong Kong Polytechnic University; Peking University
- <a id="paper-c5b3fa9afd2cfde6"></a>**Financial Agents in the Wild: Architectures, Evaluation, and Open Challenges** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18915)* · [Paper](https://arxiv.org/abs/2612.18915)<br>
  Enrico Santus, Ioana Baldini · Bloomberg
- <a id="paper-17285314da74286e"></a>**From Existing Methods to New Research Ideas: Two Perspectives on Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14625)* · [Paper](https://arxiv.org/abs/2610.14625) · [Project](https://prism-shadow.github.io/awesome-rsi/) · [Code](https://github.com/Prism-Shadow/awesome-rsi)<br>
  Leijun Zhou et al. · PrismShadow; Peking University; Zhejiang University; +1 institutions
- <a id="paper-318b93aa36b4f84e"></a>**From Sliding Windows to Self-evolving Lifelong Memory: A Dual-perspective Survey of Memory Paradigms for Long-Horizon Robotics VLA Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23319)* · [Paper](https://arxiv.org/abs/2610.23319)<br>
  Yong Wang et al. · Department of Computer Science and Technology, Hainan Bielefeld University of Applied Sciences, Hainan 571700, China
- <a id="paper-0d31c34d5cd05d4a"></a>**Generalized Residual Closure: A Unified Theory of Continual Learning and Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04596)* · [Paper](https://arxiv.org/abs/2612.04596)<br>
  DongXu Li · Xi’an Jiaotong University; Plokerm AI Lab
- <a id="paper-b910edae03c971cc"></a>**Gradient-based Graph Structure Optimisation for Research Networks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04368)* · [Paper](https://arxiv.org/abs/2612.04368)<br>
  Louis Mahon, Mirella Lapata · University of Edinburgh
- <a id="paper-1254aa1feb5ed438"></a>**How Humans Search the Scientific Landscape: Exploration, Impact, and Lessons for Autonomous AI Scientists** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17801)* · [Paper](https://arxiv.org/abs/2612.17801) · [Code](https://github.com/GeQinwen/Scientific-Landscape)<br>
  Qinwen Ge, Tina Memarnishvili, Tyler Derr · Vanderbilt University
- <a id="paper-b77ee31d35a18dcc"></a>**How Is Automated Research Evaluated? A Survey of Benchmarks and Evaluation Practices** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11877)* · [Paper](https://arxiv.org/abs/2610.11877)<br>
  Liulei Zhang et al. · NLP2CT Lab, Department of Artificial Intelligence University of Macau, Macau, China
- <a id="paper-9679225b7b3a2d18"></a>**Human-Supervised Artificial Intelligence Researchers in Electric Power Systems: Knowledge, Physics, Simulation, and Governance for Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02711)* · [Paper](https://arxiv.org/abs/2611.02711)<br>
  Xiangrui Meng et al. · China Southern Power Grid Research Institute Co., Ltd.
- <a id="paper-fdcc5f94c46c8f06"></a>**Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37726)* · [Paper](https://arxiv.org/abs/2612.37726) · [Code](https://github.com/monasch/ai-influence-iclr) · [Project](https://monasch.github.io/blog/ai-influence-on-iclr-submissions/)<br>
  Mona Schirmer et al. · New York University; University of Amsterdam; University of Tübingen; +2 institutions
- <a id="paper-f5fe4d758a439787"></a>**Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05701)* · [Paper](https://arxiv.org/abs/2612.05701) · [Project](https://roban-ai.github.io/blog/levels-of-embodied-intelligence) · [Code](https://github.com/Roban-AI/levels-of-embodied-intelligence)<br>
  Shiyu Huang et al. · Roban AI; Tsinghua University; Peking University; +21 institutions
- <a id="paper-cfebb0c24ad43486"></a>**Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41432)* · [Paper](https://arxiv.org/abs/2612.41432) · [Code](https://github.com/mbzuai-oryx/LoopedWSP) · [Project](https://mbzuai-oryx.github.io/LoopedWSP/)<br>
  Abdelrahman Elsayed et al. · Mohamed bin Zayed University of Arti- ficial Intelligence
- <a id="paper-cc26871dfb8c52d0"></a>**Memory-Centric Continual Learning for AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29357)* · [Paper](https://arxiv.org/abs/2610.29357)<br>
  Dongfang Li et al. · Harbin Institute of Technology (Shenzhen), Shenzhen, China; Shenzhen Loop Area Institute, Shenzhen, China; Tsinghua University, Beijing, China; +3 institutions
- <a id="paper-966a7ee9e76d9427"></a>**Mixed-Prior Decision Risk for Open-Set Recognition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.35043)* · [Paper](https://arxiv.org/abs/2609.35043)<br>
  L. A. Erlygin, P. D. Proskura, A. A. Zaytsev · Skolkovo Institute of Science and Technology (Skoltech); Risk Management, Sber; The Institute for Information Transmission Problems (IITP RAS)
- <a id="paper-12f2f100744d125c"></a>**MMLA-RSI: Recursive Self-Improvement through RTT and RTMA** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20294)* · [Paper](https://arxiv.org/abs/2610.20294)<br>
  Junyi Zou, Avrova Donz · MMLA-org; Communication University of China (CUC)
- <a id="paper-51ce772b7b376b84"></a>**Modeling Authentic Research Trajectories: A Graph View of Research Ideation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27337)* · [Paper](https://arxiv.org/abs/2610.27337)<br>
  Ruochen Li, Zhiyu Chen · University of Texas at Dallas
- <a id="paper-1178f409c73ca56a"></a>**Multimodal Embodied Agents: A Unified Capability-centric Perspective from Computer-Use to Robot-Use** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30108)* · [Paper](https://arxiv.org/abs/2610.30108) · [Project](https://showlab.github.io/Awesome-Multimodal-Embodied-Agent)<br>
  Yanzhe Chen et al. · Show Lab, National University of Singapore
- <a id="paper-1c4fe91ded721a1e"></a>**Mycelium: A Meta-Study of Hallucination Detection Across Provenance, Typology, and Granularities** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33608)* · [Paper](https://arxiv.org/abs/2610.33608) · [Code](https://github.com/lmeribal/mycelium)<br>
  Julia Belikova, Elisei Rykov · Skoltech; Sber AI Lab
- <a id="paper-0f8492d4c66f4bbf"></a>**On the science of autonomous research and discovery I** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15488)* · [Paper](https://arxiv.org/abs/2612.15488)<br>
  Tianze Jiang et al. · Meta Superintelligence Labs; Princeton University
- <a id="paper-ec9a86ab8654e080"></a>**On the Tip of the Tongue: First-Token Cueing as a Behavioral Probe of Recall Failures in LLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23400)* · [Paper](https://arxiv.org/abs/2610.23400)<br>
  Jaewon Sok et al. · Seoul National University
- <a id="paper-94d5d577ef0fe3a4"></a>**Open-world AI: a Tale of Three Requirements** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20782)* · [Paper](https://arxiv.org/abs/2610.20782) · [Code](https://github.com/facebookresearch/MemoryMosaics)<br>
  Jianyu Zhang, Léon Bottou · FAIR, Meta; Flatiron Institute
- <a id="paper-7cc1fbd203bd9145"></a>**Organizational AGI: From Autonomous Agents to Self-Evolving Organizations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31967)* · [Paper](https://arxiv.org/abs/2612.31967) · [Project](https://github.com/NoetixAI/awesome-org-agi)<br>
  Cheng Yang et al. · NoetixAI Research, AIX Community; Renmin University of China; Tsinghua University; +4 institutions
- <a id="paper-358dc9a66df39fbc"></a>**Platonic Representations under Lossy Observations: Reliability-Corrected Estimation of Cross-Modal Alignment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37526)* · [Paper](https://arxiv.org/abs/2611.37526) · [Code](https://github.com/fatihkutlu/lossy-platonic-alignment)<br>
  Fatih Kutlu · Van Yüzüncü Yıl University
- <a id="paper-dfbccdacbb319eab"></a>**Reading, Writing, Sharing, and Interacting with the World through Video** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31668)* · [Paper](https://arxiv.org/abs/2610.31668) · [Project](https://vid-gen.github.io/video-world-model-survey) · [Code](https://github.com/vid-gen/awesome-video-world-model)<br>
  Shengqiong Wu et al. · University of Oxford; NUS; NTU; +1 institutions
- <a id="paper-c16fd94eefb3b86c"></a>**Recursive Self-Improvement for Chip Design: From AI-Assisted EDA Toward the Compute Flywheel** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46393)* · [Paper](https://arxiv.org/abs/2612.46393)<br>
  Biao Shi et al. · Institute of Automation, Chinese Academy of Sciences; University of Alberta; Edmonton Research Center, Huawei Canada; +2 institutions
- <a id="paper-cca3c2a12a383e44"></a>**Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06775)* · [Paper](https://arxiv.org/abs/2612.06775)<br>
  He Zhaoqing, Hang Li, Xian Pu, Li Wang · China Academy of Information and Communications Technology, Beijing, 100191, China
- <a id="paper-34f2dbb8a4108614"></a>**Recursive Self-Improvement in Physical AI: Mechanisms, Evidence, and Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38266)* · [Paper](https://arxiv.org/abs/2610.38266) · [Project](https://github.com/nkd-lkz/physical-ai-rsi-survey)<br>
  Xiaofeng Han et al. · The State Key Laboratory of Multimodal Artificial Intelligence Systems, Institute of Automation, Chinese Academy of Sciences; School of Artificial Intelligence, University of Chinese Academy of Sciences; Southern University of Science and Technology; +3 institutions
- <a id="paper-7d6f8c4648b0f532"></a>**Recursive Self-Improvement of Large Language Models: A Meta-Analysis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14864)* · [Paper](https://arxiv.org/abs/2612.14864)<br>
  Eduardo C. Garrido-Merchán · Universidad Pontificia Comillas
- <a id="paper-dcb3be0bca9924fa"></a>**Security of Deep Research Agents: Attack Surface, Defenses, Benchmarks, and Agenda Seeding against Research Planning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20045)* · [Paper](https://arxiv.org/abs/2611.20045)<br>
  Yang Luo et al. · Peking University
- <a id="paper-4bc2aa3dc5c6d11a"></a>**Self-Evolving Agent Harness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18813)* · [Paper](https://arxiv.org/abs/2610.18813) · [Code](https://github.com/zgcagi/Harness-RSI) · [Project](https://zgcagi.github.io/Harness-RSI/)<br>
  Chuyang Wei et al. · Zhongguancun Academy; Zhongguancun Institute of Artificial Intelligence; University of Science and Technology of China
- <a id="paper-a5f0cc17e25d136a"></a>**Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39809)* · [Paper](https://arxiv.org/abs/2611.39809) · [Project](https://roboprobe.org/)<br>
  Chang Dong et al. · Tsinghua University; Peking University; HKUST(GZ); +2 institutions
- <a id="paper-6b69173e54980bfd"></a>**Sketchpad: certified exact arithmetic with a small vision-language model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04434)* · [Paper](https://arxiv.org/abs/2611.04434) · [Code](https://github.com/NeoVand/sketchpad) · [Project](https://neovand.github.io/sketchpad/) · [HF Model](https://huggingface.co/mohsenvand/sketchpad-0.8b-preview)<br>
  Mostafa ‘Neo’ Mohsenvand · MIT Media Lab
- <a id="paper-bf73206cfdd10468"></a>**Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31362)* · [Paper](https://arxiv.org/abs/2612.31362) · [Project](https://spatial-agi.github.io)<br>
  Shengqiong Wu et al. · University of Oxford; National University of Singapore; Nanyang Technological University; +16 institutions
- <a id="paper-738c049d26da5ae0"></a>**Statistical Inference under Performativity: From Policy Feedback to Self-Evolving Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.00438)* · [Paper](https://arxiv.org/abs/2611.00438)<br>
  Tianwei Gao et al. · University of North Carolina at Chapel Hill; Yale University; Massachusetts Institute of Technology; +2 institutions
- <a id="paper-be1429e46693cf7a"></a>**Statistical inference under response-adaptive experimental designs: a systematic review** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28380)* · [Paper](https://arxiv.org/abs/2611.28380) · [Dataset](https://arxiv.org/src/2611.28380v1/anc/study_evidence.pdf)<br>
  Haochen Song et al. · University of Toronto; Universit´e Laval; Carleton College
- <a id="paper-5087a68008bed117"></a>**The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text and Visual Data for Pretraining and Mid-training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39124)* · [Paper](https://arxiv.org/abs/2612.39124)<br>
  Di Yin et al. · Tencent; Independent Researcher
- <a id="paper-6106a5c43908d609"></a>**The Data Foundations of Multimodal Intelligence: Part 2 Constructing Speech, Audio-Visual, and Embodied Data for Pretraining and Mid-training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47699)* · [Paper](https://arxiv.org/abs/2612.47699)<br>
  Di Yin et al. · Tencent; Independent Researcher
- <a id="paper-58697f8c99c68523"></a>**Toward Knowledge-Centric AI: Discovering, Internalizing, and Using Explicit Knowledge Across Agents and Generations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03157)* · [Paper](https://arxiv.org/abs/2611.03157)<br>
  Yisen Gao et al. · The Hong Kong University of Science and Technology; Hong Kong Baptist University
- <a id="paper-1e60f285c8164f89"></a>**Toward Recursive Self-Improvement in Physical AI** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29677)* · [Paper](https://arxiv.org/abs/2610.29677) · [Project](https://physical2rsi.github.io) · [Code](https://github.com/Physical2RSI/Awesome-Physical2RSI)<br>
  Meng Luo et al. · National University of Singapore; Huazhong University of Science and Technology; Shanghai Jiao Tong University; +2 institutions
- <a id="paper-d701e78037e937fb"></a>**Tracing the Scientific Discovery Capacity of LLMs to Their Training Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03617)* · [Paper](https://arxiv.org/abs/2611.03617) · [Code](https://github.com/ardauzunoglu/tracing-discovery-capacity-of-llms) · [Dataset](https://huggingface.co/datasets/ardauzunoglu/materials-discovery)<br>
  Arda Uzunoglu et al. · Johns Hopkins University; Microsoft; Apple
- <a id="paper-27096c6218492feb"></a>**Trustworthy Recursive Self-Improvement in the Era of Large Models: Foundation, Risks, Evaluation and Open Challenges** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35193)* · [Paper](https://arxiv.org/abs/2610.35193) · [Project](https://github.com/pujiayue/Trustworthy-RSI) · [Project](https://pujiayue.github.io/Trustworthy-RSI/)<br>
  Jiayue Pu et al. · Gaoling School of Artificial Intelligence, Renmin University of China; University of Chinese Academy of Sciences
- <a id="paper-1388328d4bcfaf00"></a>**Understanding and Harnessing Latent Knowledge in Large Foundation Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17246)* · [Paper](https://arxiv.org/abs/2612.17246) · [Project](https://github.com/muzishen/Awesome-Latent-Knowledge)<br>
  Fei Shen et al. · National University of Singapore, NExT++ Research Centre
- <a id="paper-893ce4d526ff14d6"></a>**Use, but Verify: The Promise and Limits of AI in Psychological Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36309)* · [Paper](https://arxiv.org/abs/2612.36309)<br>
  Fernando Marmolejo-Ramos, Sergio Rojas-Galeano, Julian Tejada · College of Human Sciences and Culture, Flinders University; Universidad Distrital Francisco José de Caldas; Universidade Federal de Sergipe
- <a id="paper-982645848c8c98ac"></a>**Video Generation Meets Agent Harness: Agentic Video Generation, Agentic World Modeling and Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40191)* · [Paper](https://arxiv.org/abs/2610.40191) · [Project](https://agentic-videogen.github.io/) · [Project](https://github.com/agentic-videogen/awesome-agentic-videogen)<br>
  Liaoyuan Fan et al. · Video Rebirth; National University of Singapore; Nanyang Technological University; +4 institutions
- <a id="paper-8e5e56b529eb8310"></a>**Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02428)* · [Paper](https://arxiv.org/abs/2612.02428) · [Project](https://genrender-hub.github.io) · [Code](https://github.com/GenRender-Hub/Awesome-Generative-Renderers)<br>
  Xinye Li et al. · CUHK; HKUST(GZ); SJTU; +15 institutions
- <a id="paper-2538c6a96a8d2add"></a>**Vision in the Era of Agents: Toward Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41879)* · [Paper](https://arxiv.org/abs/2611.41879) · [Project](https://visual-agent-survey.github.io) · [Code](https://github.com/heshuting555/Awesome-Visual-Agent)<br>
  Dong Chen et al. · Shanghai Uni-
versity of Finance and Economics; Mohamed bin Zayed University of Artificial Intelligence; University College London; +2 institutions
- <a id="paper-9dc5873c551ef706"></a>**Visual Reasoning in Foundation Models: A Unified Decision-Theoretic Framework, Empirical Analysis, and Research Roadmap** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20089)* · [Paper](https://arxiv.org/abs/2612.20089) · [Code](https://github.com/isLinXu/awesome-visual-reasoning)<br>
  Xu Lin et al. · Renmin University of China; Tencent; Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences; +10 institutions
- <a id="paper-ddb6787d7b6fa6e5"></a>**What Improves, Who Drives It: A Roadmap Towards Reliable Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37168)* · [Paper](https://arxiv.org/abs/2611.37168) · [Project](https://github.com/DEEP-JLU/Awesome-RSI)<br>
  Zhaoxu Liu et al. · Jilin University; Xiamen University; The Hong Kong Polytechnic University; +1 institutions
- <a id="paper-35329785277a9c93"></a>**When Does Learning to Edit Agent Skills Pay Off? A Finite-Budget Theory of Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.48676)* · [Paper](https://arxiv.org/abs/2612.48676)<br>
  Yuling Jiao, Lican Kang, Defeng Sun, Xiang Zeng · School of Artiﬁcial Intelligence; Hubei Key Laboratory of Computational Science; Wuhan University; +3 institutions
- <a id="paper-9dae1169c3cc66db"></a>**Where Does Alignment Emerge and What Does It Mean? A Closer Look at the Platonic Representation Hypothesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12869)* · [Paper](https://arxiv.org/abs/2611.12869) · [Code](https://github.com/ExplainableML/prh-closer-look)<br>
  Julia Herbst, Simon Roschmann, Quentin Bouniot, Zeynep Akata · Helmholtz Munich; Technical University of Munich; Munich Center for Machine Learning; +1 institutions
- <a id="paper-e670cd5ca4a9ed46"></a>**Where is the Interface for the AI Harness?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31739)* · [Paper](https://arxiv.org/abs/2611.31739)<br>
  Wafa Johal, Sarah Schombs · The University of Melbourne
- <a id="paper-4b0cb5ff7c8e5b92"></a>**Where Thought Meets the World: Anatomy of Embodied Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33998)* · [Paper](https://arxiv.org/abs/2612.33998) · [Project](https://github.com/xiarunyang/awesome-Rua-Harness)<br>
  Runyang Xia et al. · School of Computer Science and Engineering, Southeast University; Institute of Automation, Chinese Academy of Sciences; School of Advanced Interdisciplinary Sciences, University of Chinese Academy of Sciences; +9 institutions
- <a id="paper-207da96ea3ec4712"></a>**Who Improves the Robot? Toward Physical Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18842)* · [Paper](https://arxiv.org/abs/2610.18842) · [Project](https://github.com/SAIL-Research-Lab/Physical-RSI)<br>
  Hai Zhou et al. · Shanghai Jiao Tong University; Google; Microsoft; +13 institutions
- <a id="paper-47e008c461c64eb6"></a>**Work Agents: Systems, Capabilities, and Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35845)* · [Paper](https://arxiv.org/abs/2610.35845) · [Project](https://github.com/EnjunDu/awesome-working-agent)<br>
  Zishan Xu et al. · Shanghai Jiao Tong University; The University of Hong Kong; The Hong Kong University of Science and Technology (Guangzhou); +5 institutions

### 2025

- <a id="survey-agentic-ai"></a>**Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions** · *[ICLR AgenticAI Workshop 2025](https://openreview.net/forum?id=TyCYakX9BD)* · [Paper](https://arxiv.org/abs/2503.08979)<br>
  Mourad Gridach et al. · IQVIA
- <a id="scientific-agents-vision"></a>**Autonomous Agents for Scientific Discovery: Orchestrating Scientists, Language, Code, and Physics** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2510.09901)* · [Paper](https://arxiv.org/abs/2510.09901)<br>
  Lianhao Zhou et al. · Texas A&M University; Harvard Medical School; Massachusetts Institute of Technology; +2 institutions
- <a id="survey-agentic-science"></a>**From AI for Science to Agentic Science: A Survey on Autonomous Scientific Discovery** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2508.14111)* · [Paper](https://arxiv.org/abs/2508.14111) · [Project](https://agenticscience.github.io/) · [List](https://github.com/AgenticScience/Awesome-Agent-Scientists)<br>
  Jiaqi Wei et al. · Shanghai AI Laboratory; Zhejiang University; Fudan University; +7 institutions
- <a id="survey-autonomy"></a>**From Automation to Autonomy: A Survey on Large Language Models in Scientific Discovery** · *[EMNLP 2025](https://aclanthology.org/2025.emnlp-main.895/)* · [Paper](https://arxiv.org/abs/2505.13259) · [List](https://github.com/HKUST-KnowComp/Awesome-LLM-Scientific-Discovery)<br>
  Tianshi Zheng et al. · HKUST
- <a id="survey-scientific-intelligence"></a>**Towards Scientific Intelligence: A Survey of LLM-based Scientific Agents** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2503.24047)* · [Paper](https://arxiv.org/abs/2503.24047)<br>
  Shuo Ren et al. · Institute of Automation, Chinese Academy of Sciences; University of Chinese Academy of Sciences; Wuhan AI Research

### 2024

- <a id="open-ended-asi"></a>**Open-Endedness is Essential for Artificial Superhuman Intelligence** · *[ICML 2024](https://proceedings.mlr.press/v235/hughes24a.html)* · [Paper](https://arxiv.org/abs/2406.04268)<br>
  Edward Hughes et al. · Google DeepMind

### 2020

- <a id="owl-review"></a>**A Review of Open-World Learning and Steps Toward Open-World Learning Without Labels** · *[arXiv 2020 (preprint)](https://arxiv.org/abs/2011.12906)* · [Paper](https://arxiv.org/abs/2011.12906)<br>
  Mohsen Jafarzadeh et al. · University of Colorado Colorado Springs

### 2009

- <a id="c01"></a>**Causal Inference in Statistics An Overview** · *[Statistics Surveys 2009](https://projecteuclid.org/journals/statistics-surveys/volume-3/issue-none/Causal-inference-in-statistics-An-overview/10.1214/09-SS057.full)* · [Paper](https://escholarship.org/uc/item/36w8n7pg) · [Author PDF](https://ftp.cs.ucla.edu/pub/stat_ser/r350.pdf)<br>
  Judea Pearl · UCLA
- <a id="f04"></a>**Driven by Compression Progress: A Simple Principle Explains Essential Aspects of Subjective Beauty, Novelty, Surprise, Interestingness, Attention, Curiosity, Creativity, Art, Science, Music, Jokes** · *[ABiALS 2008, LNCS 5499 2009](https://link.springer.com/chapter/10.1007/978-3-642-02565-5_4)* · [Paper](https://arxiv.org/abs/0812.4360)<br>
  Jürgen Schmidhuber · TU Munich; IDSIA

### 2005

- <a id="f05"></a>**A tutorial introduction to the minimum description length principle** · *[Advances in Minimum Description Length (MIT Press) 2005 (chapter)](https://homepages.cwi.nl/~pdg/publicationpage.html)* · [Paper](https://arxiv.org/abs/math/0406077)<br>
  Peter Grünwald · Centrum Wiskunde & Informatica (CWI)

[↑ Contents](#contents)

<a id="causality"></a>

## 🧩 Discovery Representations

*What representations enable discovery?*

### 2026

- <a id="paper-e9f33f6b23672ab0"></a>**A Mesh to Remember: Persistent Appearance for Interactive Video Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32445)* · [Paper](https://arxiv.org/abs/2611.32445) · [Project](https://research.nvidia.com/labs/sil/projects/m2r/)<br>
  Joonghyuk Shin et al. · NVIDIA; Seoul National University; Stanford University
- <a id="paper-3ab6bcc0d400dede"></a>**A^2-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28528)* · [Paper](https://arxiv.org/abs/2612.28528) · [Project](https://jinnnn.dev/a2-jepa/)<br>
  Jin Li et al. · Department of Automation, Tsinghua University; Beijing National Research Center for Information Science and Technology, Tsinghua University; Institute for Artificial Intelligence, Tsinghua University; +2 institutions
- <a id="paper-141d4b035a351248"></a>**ABot-World-0.5: Reliable Physical Intelligence via Scaling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05986)* · [Paper](https://arxiv.org/abs/2612.05986) · [Project](https://amap-cvlab.github.io/ABot-World) · [Code](https://github.com/amap-cvlab/ABot-World) · [HF Model](https://huggingface.co/acvlab/ABot-World-0-5-5B-Iris) · [HF Model](https://huggingface.co/acvlab/ABot-World-0-5-5B-Iris-BiT)<br>
  ABot-World Team · AMAP CV Lab; Alibaba Group
- <a id="paper-91cf27eae89e87b8"></a>**Abstention Direction in Large Language Models: Mechanistic Interpretability of Abstention Across Query Ambiguity, Knowledge Limits, and Safety Alignment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20441)* · [Paper](https://arxiv.org/abs/2611.20441)<br>
  Koki Itai, Jun Hirako, Hiroaki Yamagiwa · SB Intuitions Corp.
- <a id="paper-f8caf470f25b7171"></a>**Action-Conditioned Video World Model as a Generalist Robotic Data Platform** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18985)* · [Paper](https://arxiv.org/abs/2612.18985) · [Project](https://waynejin0918.github.io/echo-roboworld-page) · [Code](https://github.com/WayneJin0918/Echo-RoboWorld)<br>
  Weiyang Jin et al. · The University of Hong Kong; The Hong Kong University of Science and Technology; Joy Future Academy, JD; +3 institutions
- <a id="paper-0818c2841249d620"></a>**ActionRoPE: action as coordinates for spatially consistent control in planar-camera game world models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25861)* · [Paper](https://arxiv.org/abs/2610.25861) · [Code](https://github.com/TeaWhiteBro/ActionRoPE) · [Project](https://teawhite.cn/ActionRoPE/) · [HF Model](https://huggingface.co/teawhite/ActionRoPE)<br>
  Zhiyang Deng, Yuzhe Wu, Zijun Lin, Yeying Jin · Tencent; National University of Singapore; Nanyang Technological University
- <a id="paper-2a16af66a01c91e8"></a>**AerialWAM: Reconstructive Aerial World Action Model for Open-world Semantic-level Object-goal Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42894)* · [Paper](https://arxiv.org/abs/2612.42894)<br>
  Tongtong Feng et al. · BNRist; Tsinghua University
- <a id="paper-948fc75c37f774f8"></a>**AffordanceWAM: Affordance-Aware Joint World-Action Modeling for Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.22332)* · [Paper](https://arxiv.org/abs/2609.22332) · [Project](https://skywalker-yqz.github.io/AffordanceWAM/) · [Code](https://github.com/Skywalker-yqz/AffordanceWAM)<br>
  Jiadi You et al. · The University of Hong Kong; Peking University; HKUST (GZ); +3 institutions
- <a id="paper-63d5de625311bff1"></a>**Agentic Skill Attribution via Causal Graph Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15898)* · [Paper](https://arxiv.org/abs/2612.15898)<br>
  Yuzhu Mao, Liang Zhao · Emory University; Causal Dynamics Lab
- <a id="paper-5bbfa21913204559"></a>**Agentic World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30136)* · [Paper](https://arxiv.org/abs/2610.30136) · [Project](https://agentic-wam.github.io/)<br>
  Zhuoyang Liu et al. · UC Berkeley; NVIDIA; University of Pennsylvania
- <a id="paper-2c09ec5d8b3b1b76"></a>**All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09309)* · [Paper](https://arxiv.org/abs/2612.09309) · [Code](https://github.com/David-31415/Sejnowski_Litman) · [Code](https://github.com/chessformer-lens/chessformer_lens)<br>
  David Litman, Terrence J. Sejnowski · Salk Institute for Biological Studies; University of California San Diego
- <a id="paper-d5842cf69174cd5a"></a>**ALPS: Visual State Encoders for World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30120)* · [Paper](https://arxiv.org/abs/2610.30120) · [Code](https://github.com/UCSC-VLAA/ALPS) · [Project](https://ucsc-vlaa.github.io/ALPS) · [HF Model](https://huggingface.co/UCSC-VLAA/ALPS)<br>
  Yanqing Liu et al. · University of California, Santa Cruz; Google; University of California, Santa Barbara
- <a id="paper-b497f4bb50a860b7"></a>**AMoMo: The Future as a Query for World Motion Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29449)* · [Paper](https://arxiv.org/abs/2612.29449) · [Project](https://yubel426.github.io/AMoMo)<br>
  Xiaoqian Liang et al. · Westlake University; The University of Hong Kong
- <a id="paper-73a7b769b34fb903"></a>**ArtReveal: Articulated Object Generation with Progressive Updates to Newly Revealed Structure** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36394)* · [Paper](https://arxiv.org/abs/2611.36394) · [Project](https://learnsyslab.github.io/artreveal/) · [Code](https://github.com/learnsyslab/artreveal) · [HF Model](https://huggingface.co/yunjinli/artreveal-rest-state-model)<br>
  Jim Yun-Jin Li, Benjamin Bogenberger, Niklas Schl¨uter, Angela P. Schoellig · Learning Systems and Robotics Lab, Technical University of Munich
- <a id="paper-80484a1c8d16f395"></a>**AstroWM: Recursive World Modeling for Astronomical Transient Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24370)* · [Paper](https://arxiv.org/abs/2612.24370)<br>
  Jingyi Liu et al. · KAUST; MBZUAI; NUS; +1 institutions
- <a id="paper-d0fb66a2a36a950d"></a>**Atlas: Persistent Spatial Memory for Map-Grounded World Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35528)* · [Paper](https://arxiv.org/abs/2612.35528) · [Project](https://odysseyml.github.io/atlas/) · [Code](https://github.com/odysseyml/atlas)<br>
  Alexander Pondaven et al. · Odyssey; University of Oxford; MBZUAI
- <a id="paper-31b24889af668b0a"></a>**Back to Pixels: Lifting Latent Video Diffusion into Pixel Space** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17336)* · [Paper](https://arxiv.org/abs/2611.17336) · [Project](https://chenshuo20.github.io/PixVid/)<br>
  Yanke Song et al. · Roblox; University of California, Merced; University of Pennsylvania; +1 institutions
- <a id="paper-32f4063a7ff9ee21"></a>**Behavioral Hijacking of World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04135)* · [Paper](https://arxiv.org/abs/2612.04135) · [Dataset](https://huggingface.co/datasets/SPiCA-Project/SPiCA-benchmark)<br>
  Shaoyang Zhang et al. · University of Michigan, Ann Arbor; University of California San Diego; Illinois Institute of Technology; +4 institutions
- <a id="paper-afc410595dd90884"></a>**Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07087)* · [Paper](https://arxiv.org/abs/2612.07087) · [Project](https://robbyant-research.github.io/VLD-WAM) · [Code](https://github.com/robbyant-research/VLD-WAM) · [HF Model](https://huggingface.co/Robbyant-Research/VLD-WAM)<br>
  Jiangyong Huang et al. · Robbyant; Peking University; State Key Laboratory of General Artificial Intelligence, BIGAI
- <a id="paper-f6da5734e3c12136"></a>**Beyond Multiple Proxies: Bivariate Latent Causal Discovery from Mixed Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18746)* · [Paper](https://arxiv.org/abs/2612.18746)<br>
  Yan Zeng et al. · Beijing Technology and Business University
- <a id="paper-13d9f10d59315cfd"></a>**Beyond Pixels: Grounding Video World Models with State-Centric Information** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07837)* · [Paper](https://arxiv.org/abs/2612.07837) · [Project](https://kyutai.org/beyondpixels/) · [Code](https://github.com/kyutai-labs/beyondpixels) · [HF Model](https://huggingface.co/kyutai/SCWM) · [Dataset](https://huggingface.co/datasets/kyutai/RoLeSynth)<br>
  Alyx Liao, V´aclav Volhejn, Am´elie Royer · Kyutai, Paris
- <a id="paper-e4a02c27e3b16a70"></a>**Beyond the Happy Path: Generalizing Robot World Models from Simulated Failures** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33925)* · [Paper](https://arxiv.org/abs/2611.33925) · [Project](https://aim-uofa.github.io/WorldReforge/)<br>
  Zhiyue Zhao et al. · Zhejiang University; Shanghai Innovation Institute
- <a id="paper-c0c19af2e865d36e"></a>**BirdDreams: Joint Perspective and BEV Video Generation for a Plausible, Reactive Driving World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14815)* · [Paper](https://arxiv.org/abs/2611.14815) · [Project](https://research.nvidia.com/labs/sil/projects/birddreams/)<br>
  Junyoung Seo et al. · NVIDIA; KAIST
- <a id="paper-f2e9ace845faa4ef"></a>**Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37715)* · [Paper](https://arxiv.org/abs/2612.37715) · [Project](https://galfiebelman.github.io/camsistency/)<br>
  Gal Fiebelman, Ishay Be’ery, Ianir Ideses, Sagie Benaim · Amazon Prime Video; The Hebrew University of Jerusalem
- <a id="paper-6a169d3244b9be5d"></a>**Causal Discovery beyond Conditional Independence: Identifiability, Algorithms, and Statistical Inference for Directed Acyclic and Cyclic Graphs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23543)* · [Paper](https://arxiv.org/abs/2610.23543)<br>
  Yang Ni · Department of Statistics and Data Science, The University of Texas at Austin
- <a id="paper-5a683d7a781fb5bd"></a>**Causal Discovery for Linear Models with Latent Confounding via Multi-domain Identifiable Representation Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28134)* · [Paper](https://arxiv.org/abs/2610.28134)<br>
  Danru Xu, Aapo Hyv¨arinen, Sara Magliacane · University of Amsterdam; University of Helsinki; Saarland University
- <a id="paper-5135d944daacde28"></a>**Causal Discovery from Batched Marginal Tables: Information loss, sharp thresholds and finite-sample recovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47709)* · [Paper](https://arxiv.org/abs/2612.47709)<br>
  Wenrui Liu, Fei Chen · The Chinese University of Hong Kong
- <a id="paper-4dc96d7f4fa4820e"></a>**Causal discovery from Bayesian symbolic regression** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12458)* · [Paper](https://arxiv.org/abs/2611.12458) · [Code](https://bitbucket.org/rguimera/machine-scientist/)<br>
  Roger Guimer`a et al. · Department of Chemical Engineering, Universitat Rovira i Virgili, Tarragona, Spain; Center for Computational Science and Applied Mathematics (ComSCIAM), Universitat Rovira i Virgili, Tarragona, Spain; ICREA, Barcelona, Spain; +1 institutions
- <a id="paper-f702699b4de161a8"></a>**Causal Discovery Grounding and the Naturalness Assumption** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10388)* · [Paper](https://arxiv.org/abs/2611.10388)<br>
  Guilherme P. Soares et al. · University College London; King’s College London
- <a id="paper-9ace0a38619c3267"></a>**Causal discovery in linear models via principal skewness analysis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24921)* · [Paper](https://arxiv.org/abs/2612.24921)<br>
  Matthias Schneider, Alexandros Grosdos, Andr´e Uschmajew · University of Augsburg
- <a id="paper-1915f7ac421c2c28"></a>**Causal discovery needs explicit epistemic standards** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03166)* · [Paper](https://arxiv.org/abs/2611.03166)<br>
  Harald Kugler, Leonard Henckel, Sebastian Weichwald · University of Copenhagen; University College Dublin
- <a id="paper-a54a51900eb1699c"></a>**Causal Discovery Under Hard Selection Bias: A New Robust Score-Matching Approach** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18075)* · [Paper](https://arxiv.org/abs/2610.18075)<br>
  Yiwen Qiu, Francesco Montagna, Shimeng Huang, Francesco Locatello · IST Austria
- <a id="paper-b110947337ac44e0"></a>**Causal Discovery with False Positive Error Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25376)* · [Paper](https://arxiv.org/abs/2611.25376) · [Code](https://github.com/ejahn17/causal-FPE-control)<br>
  Erik Jahn, Venkat Chandrasekaran, Frederick Eberhardt, Leonard Schulman · California Institute of Technology
- <a id="paper-1f8b7cd35e8cf1af"></a>**Causal Discovery with Metadata-Informed Latent Types** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20973)* · [Paper](https://arxiv.org/abs/2612.20973) · [Code](https://github.com/kurowasan/tdibs)<br>
  Philippe Brouillard, Alexandre Drouin, Dhanya Sridhar · Université de Montréal; Mila - Quebec AI Institute; ServiceNow Research
- <a id="paper-d6e99ec2d8343808"></a>**Causal Self Forcing: Causal Teachers Beat Bidirectional Teachers in Interactive Video Model Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38678)* · [Paper](https://arxiv.org/abs/2611.38678)<br>
  Jingyang Ou et al. · Gaoling School of Artificial Intelligence, Renmin University of China; Beijing Key Laboratory of Research on Large Models and Intelligent Governance; Engineering Research Center of Next-Generation Intelligent Search and Recommendation, MOE; +4 institutions
- <a id="paper-7745a2c4bef6fedf"></a>**CausalAlign: Causal Alignment of Video Generation Models for Consistent Ego-Motion** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29915)* · [Paper](https://arxiv.org/abs/2610.29915) · [Code](https://github.com/PKU-VaLuE-Lab/CausalAlign) · [Project](https://pku-value-lab.github.io/CausalAlign-homepage/)<br>
  Kai Zhu et al. · Peking University; Beijing Institute for General Artificial Intelligence; NVIDIA; +2 institutions
- <a id="paper-ee8ddb565fdd0608"></a>**CausalWAM: Learning the Causes of Actions in World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.42096)* · [Paper](https://arxiv.org/abs/2610.42096)<br>
  Juntao Cheng et al. · UIUC; UCSD
- <a id="paper-93dabf6bd2ae7320"></a>**CausGround: Causal Interaction Grounding for Adaptive Embodied Planning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29702)* · [Paper](https://arxiv.org/abs/2610.29702) · [Project](https://causground.github.io)<br>
  Yijun Shen et al. · East China Normal University; Beijing Academy of Artificial Intelligence (BAAI); Northwestern Polytechnical University; +2 institutions
- <a id="paper-4698abd5f3b4bced"></a>**ChangeJEPA: Learning and Planning in the Space of Changes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32781)* · [Paper](https://arxiv.org/abs/2612.32781) · [Code](https://github.com/1e12Leon/ChangeJEPA)<br>
  Liang Yao et al. · Hohai University; Key Laboratory of Water Big Data Technology of the Ministry of Water Resources; Shanghai Jiao Tong Uni-
versity; +2 institutions
- <a id="cider-fm"></a>**CIDER-FM: Foundation Models for Causal Inference from Diverse Experimental Regimes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39523)* · [Paper](https://arxiv.org/abs/2609.39523)<br>
  Yuche Gao et al. · University of Cambridge; Max Planck Institute for Intelligent Systems; Prior Labs; +3 institutions
- <a id="paper-3d08eed761f761d9"></a>**Cloning Atari Worlds: Learning Games in the Weights** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13841)* · [Paper](https://arxiv.org/abs/2612.13841) · [Project](https://sailab.ai/cloning-atari-worlds/)<br>
  Zaishuo Xia, Shawheen Naderi, Weyl Lu, Yubei Chen · University of California, Davis
- <a id="paper-22327f3887bd989e"></a>**Code Plans, Diffusion Renders: Open-Ended Generative World Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.26458)* · [Paper](https://arxiv.org/abs/2609.26458) · [Project](https://becauseimbatman0.github.io/CoDeR)<br>
  Zixun Fang et al. · USTC; TongYi Lab
- <a id="paper-c524c2d8d8582701"></a>**Code World Model 2.0: Towards Infinite Controllable Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22925)* · [Paper](https://arxiv.org/abs/2611.22925) · [Code](https://github.com/inclusionAI/CodeWorldModel) · [HF Model](https://huggingface.co/inclusionAI/invoker-render-1.0)<br>
  Ruoyu Wang et al. · Inclusion AI, Ant Group; Westlake University; Zhejiang University
- <a id="paper-e9ff5e07dfcd8210"></a>**Compiling Omni-Modality via Unified Programmatic Representation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.48314)* · [Paper](https://arxiv.org/abs/2612.48314) · [Project](https://Omni-Galaxies.github.io/UniPR)<br>
  Yanlin Li et al. · National University of Singapore, Singapore
- <a id="paper-f723b53dde0d4e2f"></a>**Confoundry: Spatial Causal Discovery and Dynamic Effect Mapping from Earth Observation Time Series** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12921)* · [Paper](https://arxiv.org/abs/2611.12921) · [Code](https://github.com/DLR-MF-DAS/confoundry)<br>
  Vytautas Jancauskas, Daniela Espinoza-Molina, Samuel Garske · German Aerospace Center (DLR)
- <a id="paper-1da83e32554d3605"></a>**Contact-WAM: Unifying Geometry and Touch in World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01086)* · [Paper](https://arxiv.org/abs/2612.01086) · [Project](https://roboforce-ai.github.io/contact-wam/)<br>
  Arman Akbari et al. · RoboForce; Northeastern University; University of Houston; +1 institutions
- <a id="paper-e6134b72bb2987fb"></a>**Coupling Noisy Pairwise Knowledge to the DAG Posterior for Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04559)* · [Paper](https://arxiv.org/abs/2610.04559)<br>
  Guoliang Xu, James E. Corter · Columbia University
- <a id="paper-c749e943da3bd0cf"></a>**D-World: An Explicit World-Language-Action Model with Recursive Self-Improvement under Dual Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17114)* · [Paper](https://arxiv.org/abs/2610.17114)<br>
  Xuan Wen, Baichao Wang · Geek+
- <a id="paper-0a2a037d592727e6"></a>**DAG-PnP: Plug-and-Play Causal Discovery with Diffusion Priors** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00302)* · [Paper](https://arxiv.org/abs/2612.00302)<br>
  Nicolas Zilberstein, Ali Azizpour, Gonzalo Mateos, Santiago Segarra · Rice University; University of Rochester
- <a id="paper-5330aa706a373476"></a>**DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29367)* · [Paper](https://arxiv.org/abs/2612.29367) · [Project](https://zsh2000.github.io/dangerworld/)<br>
  Shuhong Zheng et al. · NVIDIA; University of Toronto; Vector Institute; +3 institutions
- <a id="paper-0633613088e0edba"></a>**Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10531)* · [Paper](https://arxiv.org/abs/2612.10531) · [Project](https://motion-plan.github.io/) · [Code](https://github.com/yangruoliu/MoPlan)<br>
  Ruoliu Yang et al. · Nanjing University; Princeton University; UC San Diego; +1 institutions
- <a id="paper-6b6e5337c5fddd67"></a>**Decoupled Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.23535)* · [Paper](https://arxiv.org/abs/2609.23535)<br>
  Zhengkang Guan, Fei Wu, Kun Kuang · Zhejiang University
- <a id="paper-7b896146ad6a445e"></a>**Delta3R: Delta Memory for Streaming 3D Reconstruction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31363)* · [Paper](https://arxiv.org/abs/2612.31363) · [Project](https://dekuliutesla.github.io/delta3r.github.io/)<br>
  Yang Liu et al. · NLPR, MAIS, Institute of Automation, Chinese Academy of Sciences; University of Chinese Academy of Sciences; Peking University; +3 institutions
- <a id="paper-9f94bbfaed11244a"></a>**Demistifying Data and Simulator Assumptions in Supervised Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.37446)* · [Paper](https://arxiv.org/abs/2609.37446)<br>
  Pingchuan Ma, Rui Ding, Bojun Huang, Shuai Wang · Zhejiang University of Technology; Microsoft Research Asia; Sony Research; +1 institutions
- <a id="paper-07d8bb1a84049450"></a>**Denoising Predictive Coding: End-to-End Generative World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07941)* · [Paper](https://arxiv.org/abs/2612.07941) · [Project](https://kdwonn.github.io/dpc/) · [Code](https://github.com/kdwonn/DPC) · [HF Model](https://huggingface.co/kdwon/DPC)<br>
  Dongwon Kim et al. · KAIST; POSTECH; NYU
- <a id="paper-a072c63c00fb02d8"></a>**DexForesight: Grounding Dexterous Policies with Implicit Spatial Foresight** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11166)* · [Paper](https://arxiv.org/abs/2611.11166) · [Project](https://dexforesight.github.io/)<br>
  Zhongxi Chen et al. · Sharpa Robotics; SJTU-Sharpa Joint Lab for Embodied AI, SJTU; CUHK; +1 institutions
- <a id="paper-16e03f1af7ddd1bc"></a>**DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09718)* · [Paper](https://arxiv.org/abs/2612.09718) · [Project](https://zhaorw02.github.io/DexWAM) · [Code](https://github.com/zhaorw02/DexWAM) · [HF Model](https://huggingface.co/zzzrw/DexWAM)<br>
  Ruowen Zhao et al. · Tsinghua University; ShengShu
- <a id="paper-e4013570bfe49a9a"></a>**Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26213)* · [Paper](https://arxiv.org/abs/2612.26213)<br>
  Annah Augier, Arthur Chevalier, Benjamin Rey, Tony Tung · Presage Labs
- <a id="paper-cfc2e6a5c2589e80"></a>**Discrete Score Matching Enables Causal Discovery from Count Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39326)* · [Paper](https://arxiv.org/abs/2609.39326)<br>
  Euijong Song, Hyewon Park, Gunwoong Park · Seoul National University
- <a id="paper-fa84639cab6328b0"></a>**Do Probing and Steering Favor the Same Directions Within and Across Language Models?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19499)* · [Paper](https://arxiv.org/abs/2611.19499)<br>
  Afshin Sadeghi, Daniel Becker · Fraunhofer IAIS
- <a id="paper-fb5c1ea6bd74b79b"></a>**DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39488)* · [Paper](https://arxiv.org/abs/2611.39488) · [Project](https://cmlab-korea.github.io/DOMINO)<br>
  Jeahun Sung, Seungho Choi, Taekyung Kim, Jihyong Oh · Chung-Ang University; NAVER AI Lab
- <a id="paper-64767ecde1885924"></a>**DominoPlanner: Making Physical Dynamics Programmable in Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02403)* · [Paper](https://arxiv.org/abs/2612.02403) · [Project](https://infaaa.github.io/DominoPlanner) · [Code](https://github.com/inFaaa/DominoPlanner)<br>
  Jinfa Huang et al. · Meta Superintelligence Labs; University of Rochester; University of Southern California; +3 institutions
- <a id="paper-04293fffd82df8a2"></a>**DONK: Multiplayer World Models with Generative World State** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17162)* · [Paper](https://arxiv.org/abs/2612.17162) · [Project](https://enderfga.cn/DONK) · [Code](https://github.com/Enderfga/DONK) · [HF Model](https://huggingface.co/Enderfga/DONK)<br>
  Guian Fang et al. · National University of Singapore; The Chinese University of Hong Kong
- <a id="paper-a055728d0cef2896"></a>**DreamX: Video Diffusion Model is a Universal Latent Action Learner** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05377)* · [Paper](https://arxiv.org/abs/2611.05377) · [Project](https://cvlab-kaist.github.io/DreamX)<br>
  Jisoo Kim et al. · KAIST; NVIDIA
- <a id="paper-e7f702096599f515"></a>**DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04169)* · [Paper](https://arxiv.org/abs/2612.04169) · [Project](https://minseop-kwak.github.io/DriveBlox/)<br>
  Min-Seop Kwak et al. · University of Michigan; Astemo Americas, Inc.; KAIST
- <a id="paper-9dc52e7a6456f7e8"></a>**EdenLive: Real-Time Generative Rendering from Any Visual Reference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11880)* · [Paper](https://arxiv.org/abs/2612.11880) · [Project](https://vast-eden.ai/?p=edenlive) · [Code](https://github.com/VAST-AI-Research/EdenLive) · [HF Model](https://huggingface.co/VAST-AI/EdenLive)<br>
  Zehuan Huang et al. · VAST
- <a id="paper-a41fe3632e1522eb"></a>**EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37754)* · [Paper](https://arxiv.org/abs/2612.37754) · [Project](https://kyungwoncho.github.io/EgoUniVerse/)<br>
  Kyungwon Cho et al. · Seoul National University; NVIDIA
- <a id="paper-4d21a8985f606070"></a>**Eidetic Code World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28878)* · [Paper](https://arxiv.org/abs/2611.28878) · [Project](https://gabrielinger.github.io/Eidetic-Code-World-Model/)<br>
  Wenqing Tian, Zijian Zhang, Qiang Liu, Liang Wang · School of Artificial Intelligence, University of Chinese Academy of Sciences; Institute of Automation, Chinese Academy of Sciences
- <a id="paper-43034fc9cbb6bbe5"></a>**Emergent Effective Physics Inside Frozen Neural World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25794)* · [Paper](https://arxiv.org/abs/2612.25794)<br>
  Teng Cao, Yu Deng, Kristian Kersting · Artificial Intelligence and Machine Learning Lab, Technical University of Darmstadt, Germany; Hessian Center for Artificial Intelligence (hessian.AI), Germany; Department of Computer Science, Technical University of Darm-
stadt, Germany; +2 institutions
- <a id="paper-80919cf4f661c09c"></a>**Entity3R: An End-to-End Entity-Aware Geometric Foundation Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35909)* · [Paper](https://arxiv.org/abs/2611.35909) · [Project](https://liujf1226.github.io/Entity3R)<br>
  Jinfeng Liu et al. · The Hong Kong University of Science and Technology (HKUST); The Chinese University of Hong Kong (CUHK); Horizon Robotics
- <a id="paper-d5a2531a5439e31b"></a>**EventWorld: Forecasting Future Geometry from Events Alone** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03691)* · [Paper](https://arxiv.org/abs/2612.03691) · [Code](https://github.com/yan391/EventWorld)<br>
  Junhao Yan, Dachun Kai, Xiaoyan Sun · Wuhan University of Technology; Nanyang Technological University; University of Science and Technology of China
- <a id="paper-70931a7217d9c26a"></a>**EvoWorld: Towards Out-of-Sight World Evolution in Generative Video Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06748)* · [Paper](https://arxiv.org/abs/2611.06748) · [Project](https://tommy-bie.github.io/projects/evoworld/)<br>
  Yequan Bie et al. · The Hong Kong University of Science and Technology; Tencent; The Chinese University of Hong Kong
- <a id="paper-38f8157355787e3b"></a>**Experience Prompting: In-context Adaptation to Object Physics in Video Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34022)* · [Paper](https://arxiv.org/abs/2612.34022) · [Project](https://brown-palm.github.io/experience-prompting)<br>
  Zitian Tang et al. · Brown University
- <a id="paper-414191722bb5b1e9"></a>**Exploring Visual Representations for World-Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12528)* · [Paper](https://arxiv.org/abs/2612.12528) · [Code](https://github.com/robbyant-research/VR4WAM) · [Project](https://robbyant-research.github.io/VR4WAM) · [HF Model](https://huggingface.co/Robbyant-Research/VR4WAM)<br>
  Jiacheng Dong et al. · HKUST; Nanjing University; University of Nottingham; +1 institutions
- <a id="paper-8f93e04698f4ec5c"></a>**Fast World Models Without Losing Sight of Objects** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20875)* · [Paper](https://arxiv.org/abs/2612.20875)<br>
  Xingdong Li et al. · School of Software Technology, Zhejiang University; School of Computer Science and Technology, Beijing In-
stitute of Technology
- <a id="paper-a0f33b8064d69081"></a>**Follow the BEEP: Belief over Entities for Embodied Spatial Perception** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14252)* · [Paper](https://arxiv.org/abs/2612.14252)<br>
  Daniel Wang et al. · Yale University; Google; Carnegie Mellon University; +1 institutions
- <a id="paper-65b6e8c3b7795317"></a>**Forecast-Necessary Causal Discovery for Nonlinear Political Panel Data: Feedback, Functional Form, and the Dynamics of Democratization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34115)* · [Paper](https://arxiv.org/abs/2609.34115)<br>
  Michael Coppedge, Dmitry Zaytsev, Valentina Kuskova · Department of Political Science, University of Notre Dame; Kellogg Institute, University of Notre Dame; Lucy Family Institute for Data & Society, University of Notre Dame
- <a id="paper-4b07d15c7a2841bd"></a>**Foresight Forcing: Learning Spatial Foresight for Robotic Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30963)* · [Paper](https://arxiv.org/abs/2611.30963) · [Project](https://anson2333.github.io/foresight-forcing) · [Code](https://github.com/anson2333/ForesightForcing)<br>
  Mishuo Han et al. · Shanghai Jiao Tong University; The University of Hong Kong; Shanghai Innovation Institute; +4 institutions
- <a id="paper-db88335d47b78956"></a>**FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14271)* · [Paper](https://arxiv.org/abs/2612.14271) · [Project](https://freeground.github.io)<br>
  Omar Alama et al. · Carnegie Mellon University; Amazon; Massachusetts Institute of Technology
- <a id="paper-6d162290aa5ffd42"></a>**From States to Transitions: Revisiting Representation Alignment in World-Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24271)* · [Paper](https://arxiv.org/abs/2612.24271) · [Project](https://zhxie0117.github.io/drawam/)<br>
  Zhihao Xie et al. · The Chinese University of Hong Kong, Shenzhen; Huazhong University of Science and Technology; University of Science and Technology of China; +3 institutions
- <a id="paper-b24b420dd674a955"></a>**Functional Causal Discovery via Conditional Covariance Ordering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.27256)* · [Paper](https://arxiv.org/abs/2609.27256)<br>
  Keyu Li, Ruoxu Tan · School of Mathematical Sciences and School of Economics and Management, Tongji University
- <a id="paper-a0896f8b9bc1b487"></a>**Future Representation Distillation for Imagination-free World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04527)* · [Paper](https://arxiv.org/abs/2611.04527) · [Project](https://harryjo97.github.io/dreamfree/) · [Code](https://github.com/harryjo97/dreamfree)<br>
  Jaehyeong Jo et al. · KAIST
- <a id="paper-d3558f403ff7e3ce"></a>**GameRealm: Grounding Visual Learning in Interactive Games** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23140)* · [Paper](https://arxiv.org/abs/2611.23140) · [Project](https://weiguangzhao.github.io/GameRealm/) · [Dataset](https://huggingface.co/datasets/InternRobotics/GameRealm)<br>
  Weiguang Zhao et al. · Shanghai Artificial Intelligence Laboratory; Shanghai Jiao Tong University; Zhejiang University
- <a id="paper-738bf92c19532983"></a>**GameWM: Toward Next-Generation Video Games with Interaction-Centric World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19247)* · [Paper](https://arxiv.org/abs/2611.19247) · [Code](https://github.com/hebing-sjtu/GameWM) · [Project](https://game-world-model.github.io/) · [HF Model](https://huggingface.co/binghe-sjtu/GameWM)<br>
  Bing He et al. · Lightspeed Studios; Tencent
- <a id="paper-fbdc7546a094bc68"></a>**Gamma-Zero (γ_0): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44265)* · [Paper](https://arxiv.org/abs/2612.44265) · [Project](https://gamma0-robotics.github.io) · [Code](https://github.com/Gamma-Robot/Gamma-Zero) · [HF Model](https://huggingface.co/GammaRobotics/Gamma-Zero)<br>
  Jiakun Zheng et al. · Institute of Artificial Intelligence (TeleAI), China Telecom; Northwestern Polytechnical University; Fudan University; +2 institutions
- <a id="paper-d6361dc4d470facb"></a>**Generalizing Identifiability Results in Causal Discovery from Complete Data to Missing Data Settings** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19211)* · [Paper](https://arxiv.org/abs/2610.19211)<br>
  Matteo Ceriscioli, Shohei Shimizu, Mallika Gupta, Karthika Mohan · Oregon State University, Causal Intelligence and Reasoning Lab, Corvallis, USA; RIKEN Advanced Intelligence Project, Causal Inference Team, Tokyo, Japan; The University of Osaka, Reasoning for Intelligence Department, Osaka, Japan; +1 institutions
- <a id="paper-03aea9589c54c66f"></a>**Gluing Local Contexts into Global Meaning: A Sheaf-Theoretic Decomposition of Transformer Representations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17117)* · [Paper](https://arxiv.org/abs/2610.17117) · [Project](https://cwru-aism.github.io/gluing-lc-page/) · [Code](https://github.com/CWRU-AISM/gluing-lc)<br>
  Bryce Grant, Peng Wang · Case Western Reserve University
- <a id="paper-2f27afa59cd58208"></a>**GRAM: Geometric Relational Action Model for Robotic Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40603)* · [Paper](https://arxiv.org/abs/2612.40603) · [Project](https://xpeng-robotics.github.io/gram/)<br>
  Yingji Zhong et al. · HKUST; XPENG Robotics
- <a id="paper-21248301bbb3197e"></a>**GRAVITY: Physically Grounded Audio-Visual Object Removal** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00215)* · [Paper](https://arxiv.org/abs/2612.00215) · [Code](https://github.com/ZijunCui02/GRAVITY) · [Project](https://zijuncui.com/GRAVITY/) · [Dataset](https://huggingface.co/datasets/ZijunCui/IsaacWave)<br>
  Zijun Cui et al. · University of Texas at Dallas; ELLIS Institute Finland; Aalto University; +2 institutions
- <a id="paper-d541549944e89a17"></a>**Grounding Dexterous World Action Models in Physical Representations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24998)* · [Paper](https://arxiv.org/abs/2612.24998) · [Project](https://sage-physicalai.github.io/sage-dexman.github.io/) · [Code](https://github.com/Sage-PhysicalAI/Sage-DexMan)<br>
  Chaojian Shi et al. · Shanghai Artificial Intelligence Laboratory; Fudan University; East China Normal University; +1 institutions
- <a id="paper-d35315462f617efd"></a>**Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20272)* · [Paper](https://arxiv.org/abs/2612.20272) · [Code](https://github.com/DanHrmti/TeLAWM)<br>
  Dan Haramati, Chandradithya S Jonnalagadda, Akhil Bagaria, George Konidaris · Brown University; Amazon
- <a id="paper-c49ad3b799930c80"></a>**HiFOR: Hierarchical Foresight with Action-Guided World Grounding for Vision-Language-Action Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40373)* · [Paper](https://arxiv.org/abs/2610.40373)<br>
  Rongxing Ding et al. · Nanjing University of Science and Technology; National University of Singapore; Shenyang Institute of Automation, Chinese Academy of Sciences; +1 institutions
- <a id="paper-51292c25ec6bd8bf"></a>**HistoDelta: Forecasting Serial Histology by Learning Only What Changes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31846)* · [Paper](https://arxiv.org/abs/2612.31846) · [Project](https://vanlinlin.github.io/HistoDelta/)<br>
  Yu-Fan Lin et al. · University at Albany, SUNY; National Yang Ming Chiao Tung University; University of Bristol; +2 institutions
- <a id="paper-8e1c3a19e6adeb02"></a>**History Forcing: Distilling History-Dependent Continuations for Long-Horizon Video World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02782)* · [Paper](https://arxiv.org/abs/2611.02782) · [Code](https://github.com/ziplab/History-Forcing) · [Project](https://ziplab.co/History-Forcing-Project-Page/) · [HF Model](https://huggingface.co/xzxxntxdy/History-Forcing) · [Dataset](https://huggingface.co/datasets/xzxxntxdy/History-Forcing-Data)<br>
  Hangyi Kuang et al. · Zhejiang University; Microsoft Research; Monash University; +1 institutions
- <a id="paper-1ae898d2c889e954"></a>**HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40471)* · [Paper](https://arxiv.org/abs/2612.40471) · [Project](https://hoiworld4d.github.io/)<br>
  Shaocong Dong et al. · The Hong Kong University of Science and Technology; The Chinese University of Hong Kong; Shanghai Jiao Tong University; +2 institutions
- <a id="paper-7ba3c54cedcf58a8"></a>**HOIDirector: Unified Co-Generation of Motion and Videos for Hand-Object Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42892)* · [Paper](https://arxiv.org/abs/2612.42892) · [Project](https://daromog.github.io/HOIDIRECTOR)<br>
  David Romero et al. · MBZUAI; University of Oxford
- <a id="paper-b9a6b3cf4345027c"></a>**Holi-World: Building Holistic World Intelligence from Human-Ego Experience** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26549)* · [Paper](https://arxiv.org/abs/2610.26549) · [Project](https://github.com/Ropedia/holi-world) · [HF Model](https://huggingface.co/ropedia-ai/holiworld-vl) · [Dataset](https://huggingface.co/datasets/ropedia-ai/holiworld-data)<br>
  Hao Li et al. · Ropedia; NTU; HKUST; +1 institutions
- <a id="paper-137628e5f45d0875"></a>**How Far Can Coding Agents Go in Visual Generation?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19025)* · [Paper](https://arxiv.org/abs/2610.19025)<br>
  Hengguang Zhou et al. · University of California, Los Angeles; Tsinghua University
- <a id="paper-35b537da8eb5cf55"></a>**How long must an honest confidence interval be after causal discovery? Benign and malignant weak edges** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30256)* · [Paper](https://arxiv.org/abs/2611.30256) · [Code](https://github.com/Zrq23/honest-length-causal-discovery)<br>
  Ruiqi Zhao · School of Data Science, The Chinese University of Hong Kong, Shenzhen
- <a id="paper-12ca4a45f1a3899a"></a>**Hy-Nomas: Towards Free-form Interactive World Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36729)* · [Paper](https://arxiv.org/abs/2610.36729) · [Project](https://hy-nomas.hy.tencent.com/) · [Code](https://github.com/Tencent-Hunyuan/Hy-Nomas) · [HF Model](https://huggingface.co/tencent/Hy-Nomas) · [Dataset](https://huggingface.co/datasets/tencent/Hy-Nomas-Bench)<br>
  Tencent Hy Visual Generation Team · Tencent Hy
- <a id="paper-cff6e82a848858e5"></a>**Identifying ODEs from Unstructured Data with Causal Representation Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.37083)* · [Paper](https://arxiv.org/abs/2609.37083)<br>
  Alessandro Trenta, Riccardo Massidda, Davide Bacciu, Sara Magliacane · University of Pisa; Saarland Informatics Campus; Saarland University; +1 institutions
- <a id="paper-d9a31ee4b1b70b81"></a>**InterPlay: Bridging Physical Simulation and Flexible Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05419)* · [Paper](https://arxiv.org/abs/2612.05419) · [Project](https://genintel.github.io/InterPlay/)<br>
  Le´on Begiristain, Adam Kortylewski · University of Freiburg
- <a id="paper-c7734160e8269fd4"></a>**Interpretable confidence regions for causal discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17771)* · [Paper](https://arxiv.org/abs/2611.17771)<br>
  JIAN KANG, ARNAV MAZUMDER, GIOVANNI CARTER LEMBO, ARMEEN TAEB · University of Washington
- <a id="paper-18116c0d3d563b78"></a>**IPE: Inverse Physics Engine for Video** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06280)* · [Paper](https://arxiv.org/abs/2612.06280) · [Code](https://github.com/phai-lab/IPE) · [Project](https://inverse-physics-engine.github.io) · [HF Model](https://huggingface.co/nnuochen/IPE)<br>
  Nuo Chen et al. · Texas A&M University; Abaka AI; University of Texas at Austin; +2 institutions
- <a id="paper-d4efb0c6a2ce0b19"></a>**ITSY: Causal Discovery From Irregular Time-Series Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.23516)* · [Paper](https://arxiv.org/abs/2609.23516)<br>
  Wenbo Xu et al. · Renmin University of China; Zhejiang University
- <a id="paper-149206504fcaa9cd"></a>**JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10944)* · [Paper](https://arxiv.org/abs/2612.10944) · [Project](https://mengmouxu.github.io/Jam/) · [Code](https://github.com/Mengmouxu/JAM) · [HF Model](https://huggingface.co/Mengmouxu/JAM-LIBERO-Small) · [HF Model](https://huggingface.co/Mengmouxu/JAM-RoboTwin-Base)<br>
  Yanxu Meng, Yibin Yan, Ya Zhang, Weidi Xie · School of Artificial Intelligence, Shanghai Jiao Tong University
- <a id="paper-7e8ccb6cc6f72d87"></a>**JanusWorld: Your World Generator is Also a World Memorizer** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13205)* · [Paper](https://arxiv.org/abs/2612.13205) · [Project](https://nagara214.github.io/JanusWorld/)<br>
  Zhengxuan Wei et al. · Nanjing University; ShanghaiTech University; Tsinghua University; +1 institutions
- <a id="paper-9fe908410ea02221"></a>**JEPA4R: Embodied JEPA World Models with 4D Point Planning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19771)* · [Paper](https://arxiv.org/abs/2611.19771) · [Code](https://github.com/AIGeeksGroup/JEPA4R) · [Project](https://aigeeksgroup.github.io/JEPA4R)<br>
  Jiarui Dong et al. · Peking University; UC Berkeley BAIR; Brown University; +1 institutions
- <a id="paper-0471fe9df9d7416f"></a>**Just-in-Time Worlds: An Agentic World Model That Grows Where You Go** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22951)* · [Paper](https://arxiv.org/abs/2612.22951) · [Project](https://volcverse.github.io/JiT-World/) · [Code](https://github.com/TencentARC/JiT-World) · [HF Model](https://huggingface.co/TencentARC/JiT-World)<br>
  Canyu Zhao et al. · Zhejiang University; Tencent ARC Lab; Nanjing University
- <a id="paper-b5526b116c6f04a4"></a>**JVT: Just Video Transformer makes pixel-space video diffusion simple** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18549)* · [Paper](https://arxiv.org/abs/2611.18549)<br>
  Jianjun Zhou, Hua Geng, Haoyu Guo · Zhejiang University; Shanghai Innovation Institute; Shanghai AI Laboratory
- <a id="paper-2548a17bb5fdb4de"></a>**Kinvas: Grounding World Action Models with Kinematic Canvases** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44926)* · [Paper](https://arxiv.org/abs/2612.44926) · [Project](https://wrchen530.github.io/kinvas/)<br>
  Weirong Chen et al. · Meta Reality Labs Research; Technical University of Munich; Munich Center for Machine Learning
- <a id="paper-061f45c85c0da0cf"></a>**L3G-World: Real-Time Infinite World Generation with Latent 3D Gaussian Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40614)* · [Paper](https://arxiv.org/abs/2610.40614) · [Project](https://cvlab-kaist.github.io/L3G-World/) · [Code](https://github.com/cvlab-kaist/L3G-World)<br>
  Jinhyeok Choi et al. · KAIST AI; Ewha Womans University; KAIST Urban AI Institute
- <a id="paper-4934e32c8ead615a"></a>**LaLa-World: Scaling Latent World Models with Natural Language Actions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27851)* · [Paper](https://arxiv.org/abs/2610.27851) · [Project](https://june-page.github.io/lala-world/) · [Code](https://github.com/junha1125/LaLa-World)<br>
  Junha Song et al. · NAVER AI Lab; Georgia Institute of Technology; Brown University; +1 institutions
- <a id="paper-d05bdf1603a1abe0"></a>**LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38945)* · [Paper](https://arxiv.org/abs/2611.38945) · [Project](https://landv-wm.github.io/) · [Code](https://github.com/fjscfy/LandV) · [HF Model](https://huggingface.co/feng8/LandV)<br>
  Jiasong Feng et al. · Tianjin University; Li Auto Inc.; Zhejiang University
- <a id="paper-4f0706d28b33b8b2"></a>**Language Models as AI Research World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.12235)* · [Paper](https://arxiv.org/abs/2610.12235)<br>
  Zijun Wang et al. · Amazon; UC Santa Cruz; Emory University; +2 institutions
- <a id="paper-394a75ef47c36940"></a>**Latent Assembly: Causal Discovery and Cross-Task Linking of Executable Operations in Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39310)* · [Paper](https://arxiv.org/abs/2611.39310)<br>
  Yuhan Chen, Yang Zhang, Matthew Feng · University of California, San Diego
- <a id="paper-fb178d6f0b7ce17c"></a>**LeanWAM: Learning Latent World Action Models from Frozen Video Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31740)* · [Paper](https://arxiv.org/abs/2611.31740) · [Project](https://shaolonl-16.github.io/leanwam/)<br>
  Shaolong Li, Hongze Fu, Joyce Chai, Yinpei Dai · University of Michigan
- <a id="paper-b2edd9dbadf5564e"></a>**Learning the 4D World through Point Trajectory Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28594)* · [Paper](https://arxiv.org/abs/2610.28594) · [Project](https://rootyjeon.github.io/video-point-model/) · [Code](https://github.com/rootyJeon/VPM) · [Dataset](https://huggingface.co/datasets/rooty2020/VPM-Data) · [Dataset](https://huggingface.co/datasets/rooty2020/VP-WorldBench) · [HF Model](https://huggingface.co/rooty2020/VPM-DROID)<br>
  Byungwoo Jeon et al. · KAIST; ETH Z¨urich; Seoul National University; +3 institutions
- <a id="paper-967d17401c2d236d"></a>**Learning the dynamics of clinical trajectories during hospitalization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47620)* · [Paper](https://arxiv.org/abs/2612.47620)<br>
  Chenglong Ma et al. · Ant Group; Fudan University; Shanghai Innovation Institute; +10 institutions
- <a id="paper-bd47fcb8dbe6a4fd"></a>**Learning to evolve by matching velocities** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.00448)* · [Paper](https://arxiv.org/abs/2611.00448) · [Code](https://github.com/farenga/velocity-matching)<br>
  Nicola Farenga, Andrea Manzoni · MOX, Department of Mathematics, Politecnico di Milano, Milan, Italy
- <a id="paper-07dc4a4232e04281"></a>**Learning What Actions Change: Action Effect Matching for Dynamics-Faithful World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25980)* · [Paper](https://arxiv.org/abs/2611.25980)<br>
  John Won, Yonghoon Dong, Jinwoo Shin · KAIST; RLWRLD
- <a id="paper-b25f206861560f24"></a>**LO-World: Unified BEV Latent Modeling for Joint 4D Occupancy and LiDAR Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11912)* · [Paper](https://arxiv.org/abs/2611.11912) · [Code](https://github.com/lzzzzzm/LO-World)<br>
  Zhimin Liao, Ping Wei, Kai Mao, Shuaijia Chen · National Key Laboratory of Human-Machine Hybrid Augmented Intelligence Institute of Artificial Intelligence and Robotics, Xi’an Jiaotong University
- <a id="paper-95930f7fea9bbae6"></a>**Local Causal Discovery from Multiple Interventional Datasets with Latent Variables** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10686)* · [Paper](https://arxiv.org/abs/2612.10686) · [Code](https://github.com/lxydpgid-alt/MILCS)<br>
  Xingyu Liu et al. · Beijing Technology and Business University; Fudan University; Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences; +4 institutions
- <a id="paper-ff6b5cf9dda68982"></a>**Local Constraint-Based Causal Discovery in the Presence of Cycles and Latent Variables** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36205)* · [Paper](https://arxiv.org/abs/2612.36205)<br>
  Zheng Li et al. · Fudan University; Beijing Technology and Business University; Shenzhen Institutes of Advanced Technology
- <a id="paper-c49994cd61004d2c"></a>**Local Fisher Information Enables Sparse Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04291)* · [Paper](https://arxiv.org/abs/2610.04291)<br>
  Byeongguk Kang, Donghyeon Lee, Euijong Song, Gunwoong Park · Seoul National University
- <a id="paper-9e615d81fcc7b26a"></a>**Look Back: Reinforcement Learning with Counterfactual World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29259)* · [Paper](https://arxiv.org/abs/2611.29259) · [Code](https://github.com/ToghrulAbbasov19/look-back) · [Model](https://drive.google.com/drive/folders/1iSWp6yQBZ7FBg_K1AQOWFFhyr3m_R_Zp)<br>
  Jinwoo Kim et al. · KAIST; NYU; MIT
- <a id="paper-994c8a84ad65793d"></a>**Looking Ahead: Modeling Future Evolution in Autoregressive Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29989)* · [Paper](https://arxiv.org/abs/2610.29989) · [Code](https://github.com/TencentARC/Looking-Ahead) · [Project](https://hellorpg.github.io/looking-ahead/) · [HF Model](https://huggingface.co/TencentARC/Looking-Ahead) · [Dataset](https://huggingface.co/datasets/TencentARC/Looking-Ahead)<br>
  Ruopeng Gao et al. · Nanjing University; ARC Lab, Tencent IEG; Zhejiang University
- <a id="paper-39f16c9c99af859c"></a>**LQ-Molecule: Modeling all-atom biomolecular dynamics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11317)* · [Paper](https://arxiv.org/abs/2612.11317) · [Code](https://github.com/LingQiong-AI-Lab/LQ-Molecule) · [HF Model](https://huggingface.co/LingQiongAILab/LQ-Molecule)<br>
  Yi Wang et al. · LingQiong AI Lab; Shanghai Smart Logic Technology
- <a id="paper-5e84c8d94c47310c"></a>**LynnReal-Hand: Unlocking World Interaction with Hand Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21479)* · [Paper](https://arxiv.org/abs/2611.21479) · [Code](https://github.com/LynnReal-AI/LynnReal) · [HF Model](https://huggingface.co/shaohao011/LynnReal-Hand-Base-1.0) · [HF Model](https://huggingface.co/shaohao011/LynnReal-Hand-Fast-preview) · [HF Model](https://huggingface.co/shaohao011/LynnReal-ultra-fast-vae-1.0)<br>
  LynnReal AI et al. · LynnReal AI; Shanghai Innovation Institute; Shanghai Jiao Tong University; +2 institutions
- <a id="paper-15583e96efa31be1"></a>**Lyris: Layout-Guided Long Video Generation with Persistent 3D Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31239)* · [Paper](https://arxiv.org/abs/2611.31239) · [Project](https://research.nvidia.com/labs/sil/projects/lyris/)<br>
  Chen Wang et al. · NVIDIA; University of Pennsylvania
- <a id="paper-7cea29ac9f6e3f51"></a>**Mapping and Advancing the Scalability-Accuracy Frontier of Nonlinear Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.03258)* · [Paper](https://arxiv.org/abs/2610.03258)<br>
  Hendrik Suhr, Sascha Xu, Jilles Vreeken · CISPA Helmholtz Center for Information Security
- <a id="paper-f9fb7f276f2a7a00"></a>**MARCEDES: Score-based causal discovery under non-Gaussianity with continuous optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.30643)* · [Paper](https://arxiv.org/abs/2609.30643)<br>
  Anamitra Chaudhuri, Anirban Bhattacharya, Yang Ni · Florida State University; Texas A&M University; The University of Texas at Austin
- <a id="paper-9f5f55004613006b"></a>**MARL-CD: Cooperative Multi-Agent Reinforcement Learning for Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21466)* · [Paper](https://arxiv.org/abs/2612.21466)<br>
  Yuan Le · School of Mathematics and Statistics, Fuzhou University
- <a id="paper-1eb09fdc29281f30"></a>**MaskWM: Object-Centric World Modeling via Mask-Derived Geometry** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07627)* · [Paper](https://arxiv.org/abs/2612.07627)<br>
  Kyungrae Kang, Hyunuk Shin, Dongwon Kim, Suha Kwak · POSTECH; KAIST
- <a id="paper-2f827edaf65ada6c"></a>**MemCWM: Memory for Revisits in Code World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06486)* · [Paper](https://arxiv.org/abs/2612.06486) · [Project](https://leduy99.github.io/MemCWM) · [Code](https://github.com/leduy99/MemCWM) · [HF Model](https://huggingface.co/leduy99/MemCWM)<br>
  Duy Le Dinh Anh et al. · Mohamed bin Zayed University of Artificial Intelligence
- <a id="paper-7d26a5c9a55b02eb"></a>**Memento 3: Model-Based Recursive Self-Improvement through Reflective Rulebooks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11794)* · [Paper](https://arxiv.org/abs/2610.11794)<br>
  Haoyu Zhao et al. · University College London; Huawei Noah’s Ark Lab, UK; University of Liverpool
- <a id="paper-d08f469675574b9b"></a>**Memor: Scaling Flexible Memory Decoding for Spatial Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38632)* · [Paper](https://arxiv.org/abs/2612.38632) · [Project](https://facebookresearch.github.io/memor/index.html) · [Code](https://github.com/facebookresearch/memor) · [HF Model](https://huggingface.co/facebook/memor)<br>
  Nikhil Keetha et al. · Meta; Carnegie Mellon University
- <a id="paper-49ba88759a6d55da"></a>**MetaBioFab: towards a world model for self-building and self-planning biofoundries** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01229)* · [Paper](https://arxiv.org/abs/2612.01229)<br>
  Yuan Gao, Tong Si · State Key Laboratory for Quantitative Synthetic Biology, Shenzhen Institute of Synthetic Biology, Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences; University of Chinese Academy of Sciences; Department of Biological Sciences, Faculty of Synthetic Biology, Shenzhen University of Advanced Technology
- <a id="paper-c184d11604646ae2"></a>**Metric 4D Modeling for Embodied Perception** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35119)* · [Paper](https://arxiv.org/abs/2611.35119) · [Project](https://facebookresearch.github.io/rlr_scale4d/) · [Code](https://github.com/facebookresearch/rlr_scale4d) · [HF Model](https://huggingface.co/facebook/SCALE4D)<br>
  Di Liu et al. · Reality Labs Research, Meta; University of Virginia
- <a id="paper-221e6904b554c23f"></a>**Mira-Action: Canonical Visual Action Maps for Robotic World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36781)* · [Paper](https://arxiv.org/abs/2612.36781)<br>
  Zeyuan He et al. · The University of Hong Kong; The Chinese University of Hong Kong, Shenzhen; VAST; +1 institutions
- <a id="paper-17515b332ee84094"></a>**Mixed-Integer Programming for Causal Discovery with Unknown Hard-Intervention Targets** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01267)* · [Paper](https://arxiv.org/abs/2611.01267) · [Code](https://github.com/AtomXT/micodag-intervenion)<br>
  Tong Xu, Armeen Taeb, Simge K¨uc¸¨ukyavuz, Ali Shojaie · Northwestern University; University of Washington
- <a id="paper-fc860eb46913be72"></a>**MLE-World: Predicting Machine Learning Experiment Outcomes with a Learned World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37175)* · [Paper](https://arxiv.org/abs/2610.37175) · [Project](https://mle-world.github.io/)<br>
  Brian Ko et al. · University of Washington; University of Illinois at Urbana-Champaign; University of Oxford; +2 institutions
- <a id="paper-167e846379f2ca86"></a>**Motion World Models for Robot Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41448)* · [Paper](https://arxiv.org/abs/2612.41448) · [Project](https://lostxine.github.io/MWMs/) · [Code](https://github.com/LostXine/MWMs) · [HF Model](https://huggingface.co/variante/MWMs-CALVIN)<br>
  Xiang Li et al. · Department of Computer Science, Stony Brook University
- <a id="paper-7384b2a356b62279"></a>**Mundo: Towards Customizable World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37932)* · [Paper](https://arxiv.org/abs/2611.37932) · [Project](https://mundo-world-model.github.io/) · [Code](https://github.com/Luo-Yihang/Mundo) · [HF Model](https://huggingface.co/Luo-Yihang/Mundo)<br>
  Yihang Luo et al. · S-Lab, Nanyang Technological University; Imperial College London; University of Oxford; +1 institutions
- <a id="paper-de0519c06c54d0c9"></a>**Non-penetrating World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27963)* · [Paper](https://arxiv.org/abs/2611.27963) · [Project](https://nopeworld.github.io) · [Code](https://github.com/yuhangdai427/NoPeWorld) · [HF Model](https://huggingface.co/PeterDAI/NoPeWorld) · [Dataset](https://huggingface.co/datasets/PeterDAI/NoPeBench)<br>
  Yuhang Dai et al. · Learning & Generation Lab, The Hong Kong Polytechnic University
- <a id="paper-07fc7d795303a645"></a>**Nostos: Towards Place Permanence in Interactive World Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04759)* · [Paper](https://arxiv.org/abs/2612.04759) · [Project](https://bincver.github.io/nostos) · [Code](https://github.com/BinCVER/nostos)<br>
  Guoxi Huang · Aston University
- <a id="paper-87bd413320e9c2f6"></a>**Not All Features Are Created Equal: A Mechanistic Study of Vision-Language-Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2603.19233)* · [Paper](https://arxiv.org/abs/2603.19233) · [Code](https://github.com/CWRU-AISM/action-atlas) · [Project](https://cwru-aism.github.io/vla-interp-page/) · [Project](https://action-atlas.com/)<br>
  Bryce Grant, Xijia Zhao, Peng Wang · Case Western Reserve University
- <a id="paper-03cd772fd0e1b0e0"></a>**Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06293)* · [Paper](https://arxiv.org/abs/2612.06293) · [Code](https://github.com/insait-institute/halotok) · [Dataset](https://huggingface.co/datasets/INSAIT-Institute/halotok-plausibility) · [Dataset](https://huggingface.co/datasets/INSAIT-Institute/halotok-cause-and-count)<br>
  Saman Motamed, Minghao Chen, Luc Van Gool, Iro Laina · INSAIT, Sofia University “St. Kliment Ohridski”; University of Oxford
- <a id="paper-59606472f88d5718"></a>**Object Anchor:Scaling Instance-Centric Generative Video Rendering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14777)* · [Paper](https://arxiv.org/abs/2612.14777)<br>
  Liujia Ma et al. · SSE, CUHKSZ; GenuX; FNii-Shenzhen
- <a id="paper-33c6897d9c4b5a07"></a>**OMEN: An Order-Modular Approach to Meta-Learned Bayesian Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31767)* · [Paper](https://arxiv.org/abs/2612.31767) · [Code](https://github.com/shrenikvz/OMEN)<br>
  Shrenik Zinage, Rosen Ting-Ying Yu, Faez Ahmed · Massachusetts Institute of Technology
- <a id="paper-d7a6e12c7166e4a3"></a>**OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09231)* · [Paper](https://arxiv.org/abs/2612.09231) · [Project](https://omnidimm.epfl.ch/) · [Code](https://github.com/EPFL-VILAB/omnidimm)<br>
  Jason Toskov et al. · Swiss Federal Institute of Technology Lausanne (EPFL); IRI, CSIC–UPC; Apple; +1 institutions
- <a id="paper-9ab77a7a8cd518ce"></a>**OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32473)* · [Paper](https://arxiv.org/abs/2611.32473) · [Project](https://omnipersist.github.io/) · [Code](https://github.com/cszhilu1998/OmniPersist)<br>
  Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He · Singapore Management University; Harbin Institute of Technology; Fuzhou University
- <a id="paper-34d48342514fb57e"></a>**OmniSyntax: Code as a Unified Multimodal Representation for Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15424)* · [Paper](https://arxiv.org/abs/2612.15424) · [Project](https://banyuanhao.github.io/OmniSyntax-Page/)<br>
  Yuanhao Ban et al. · University of California, Los Angeles; Tsinghua University
- <a id="paper-bed2b1a28486dea6"></a>**On the Token Collapse Phenomenon in Textual Graph Soft Prompting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31572)* · [Paper](https://arxiv.org/abs/2610.31572) · [Code](https://github.com/difra100/Token_Collapse_KGQA)<br>
  Andrea Giuseppe Di Francesco et al. · Sapienza University of Rome, Rome, Italy; ISTI-CNR, Pisa, Italy; University of Cambridge, Cambridge, UK; +1 institutions
- <a id="paper-273ebb354b4bd3a4"></a>**One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41456)* · [Paper](https://arxiv.org/abs/2612.41456) · [Code](https://github.com/H-EmbodVis/Uspace) · [HF Model](https://huggingface.co/Catalan258/Uspace-4B) · [HF Model](https://huggingface.co/Catalan258/Uspace-9B)<br>
  Yiran Guan et al. · Huazhong University of Science and Technology; SeerRay-Lab, Xiaomi
- <a id="paper-da20115bbd557452"></a>**One Prior, Two Dynamics: Repurposing Video Diffusion Transformers for Self-Supervised Latent Action Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26617)* · [Paper](https://arxiv.org/abs/2611.26617) · [Project](https://showlab.github.io/o2laf)<br>
  Yuxin Jiang et al. · Show Lab, National University of Singapore; A*STAR, Singapore; Tencent; +1 institutions
- <a id="paper-5f0079f359ac2a5a"></a>**One Representation to Rule Them All -- Open-Vocabulary Change Detection from Text or Visual Examples** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34430)* · [Paper](https://arxiv.org/abs/2611.34430)<br>
  Blaˇz Rolih, Matic Fuˇcka, Filip Wolf, Luka ˇCehovin Zajc · University of Ljubljana, Faculty of Computer and Information Science, Slovenia
- <a id="paper-11a0170b8097038e"></a>**One Thing Leads to Another: The Essentials of Time Series Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.13430)* · [Paper](https://arxiv.org/abs/2610.13430) · [Project](https://github.com/CHAI-UK/Awesome-Time-Series-Causal-Discovery)<br>
  Kurt Butler et al. · The University of Edinburgh; Causality in Healthcare AI Hub (CHAI); University College London
- <a id="paper-33f13c12a6d20792"></a>**Oneira: From Open-Ended Generation to Open-World Interaction in Video World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.01614)* · [Paper](https://arxiv.org/abs/2610.01614) · [Project](https://madaoer.github.io/projects/oneira/) · [Code](https://github.com/Madaoer/Oneira) · [HF Model](https://huggingface.co/Madaoer-Otaku/Oneira_example_weights) · [Dataset](https://huggingface.co/datasets/Madaoer-Otaku/Oneira_example_data)<br>
  Xindi Yang et al. · Monash University; University of Bristol; Dalian University of Technology; +2 institutions
- <a id="paper-28263e185eb4c918"></a>**Optimal Correction Sets for Provable Redress of Contestable Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33138)* · [Paper](https://arxiv.org/abs/2610.33138) · [Code](https://github.com/briziorusso/ArgCausalDisco)<br>
  Fabrizio Russo et al. · Imperial College London, London, United Kingdom; University of Calabria, Rende, Italy
- <a id="paper-d6c503341960b1da"></a>**OSWAM: An Effective World Action Model with One-Step Action Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35850)* · [Paper](https://arxiv.org/abs/2610.35850) · [Project](https://gwenzhang.github.io/OSWAM) · [Code](https://github.com/PolyU-VCLab/OSWAM)<br>
  Guowen Zhang et al. · The Hong Kong Polytechnic University
- <a id="paper-b30aedba981183d1"></a>**OverSeer: Multi-Agent World Models Beyond What Agents See** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28554)* · [Paper](https://arxiv.org/abs/2610.28554) · [Project](https://runjiali-rl.github.io/OverSeer/)<br>
  Runjia Li et al. · Meta AI; University of Oxford
- <a id="paper-5d8f6f6ceb4db4a7"></a>**PACO: Partial-order-Augmented Continuous Optimization for Differentiable Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19650)* · [Paper](https://arxiv.org/abs/2612.19650)<br>
  Xiaoxuan Li et al. · UNSW Sydney; Adobe Research; University of California San Diego
- <a id="paper-e546346a797ddaac"></a>**PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38268)* · [Paper](https://arxiv.org/abs/2611.38268) · [Code](https://github.com/ifm-ai/PAN2) · [HF Model](https://huggingface.co/IFM/PAN2) · [Project](https://ifm.ai/pan/)<br>
  Jiuhai Chen et al. · Institute of Foundation Models, Mohamed bin Zayed University of Artificial Intelligence
- <a id="paper-5bf30fccc57199a6"></a>**PanDWM: Panoramic 4D Driving World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19857)* · [Paper](https://arxiv.org/abs/2611.19857) · [Code](https://github.com/AIGeeksGroup/PanDWM) · [Project](https://aigeeksgroup.github.io/PanDWM)<br>
  Jiajun Sun et al. · Shenzhen University; Peking University; The University of Melbourne; +1 institutions
- <a id="paper-099584d4e83d7ca9"></a>**PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47118)* · [Paper](https://arxiv.org/abs/2612.47118) · [Project](https://haowensun-me.github.io/panoexchange)<br>
  Haowen Sun et al. · Tsinghua University; University of California, Berkeley; VinUniversity
- <a id="paper-fbdf4a5c99852077"></a>**Particle Forcing: Guiding Spatio-Temporal Layouts, Learning Physics-Aware Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37479)* · [Paper](https://arxiv.org/abs/2611.37479) · [Code](https://github.com/Brady-png/ParForce) · [Project](https://brady-png.github.io/parforce-project/) · [HF Model](https://huggingface.co/BRADY99/ParForce)<br>
  Liang Dong et al. · Shanghai Jiao Tong University; Carnegie Mellon University; Nanjing University; +1 institutions
- <a id="paper-9012c023703e1f65"></a>**PDRVLA: A Vision-Language-Action Model with Physical Dynamics Representations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37381)* · [Paper](https://arxiv.org/abs/2610.37381)<br>
  Hanqing Wang et al. · Peking University; JD.com
- <a id="paper-c0636e6d1cd0489b"></a>**Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28983)* · [Paper](https://arxiv.org/abs/2612.28983) · [Code](https://github.com/Open-X-Humanoid/Pelican-Sim2.0) · [Project](https://zoushilong1024.github.io/Pelican-Sim2.0/) · [HF Model](https://huggingface.co/ShilongZou/Pelican-Sim2.0)<br>
  Beijing Innovation Center of Humanoid Robotics (X-Humanoid) WFM System Group · Beijing Innovation Center of Humanoid Robotics (X-Humanoid)
- <a id="paper-fac933124940db25"></a>**PhysGenHOI: Physics-Conditioned Hand-Object Interaction Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02329)* · [Paper](https://arxiv.org/abs/2612.02329) · [Project](https://binzhuxie.github.io/PhysGenHOI/)<br>
  Binzhu Xie et al. · The Chinese University of Hong Kong; Khalifa University; Adobe Research
- <a id="paper-75a179287ec50fcb"></a>**Physics-constrained differentiable causal discovery of constitutive mechanisms through boundary value problems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16468)* · [Paper](https://arxiv.org/abs/2611.16468)<br>
  Michael Kraus · Institute of Structural Mechanics and Design (ISM+D), Technical University of Darmstadt
- <a id="paper-c30ad45a06557efa"></a>**Physis-Lang: Self-Evolving Language as a Physical Representation for Video World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.40358)* · [Paper](https://arxiv.org/abs/2609.40358) · [Project](https://elemmire1.github.io/physis-lang/)<br>
  Liming Lu et al. · NVIDIA; MIT; University of Oxford
- <a id="paper-64dc66d0c1650b10"></a>**PhysLDM: Latent Diffusion for High-Fidelity Deformable Simulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.07609)* · [Paper](https://arxiv.org/abs/2610.07609) · [Project](https://yucrazing.github.io/physldm/)<br>
  Yu Zhang, Xudong Xu, Xingang Pan · S-Lab, Nanyang Technological University, Singapore; Shanghai Artificial Intelligence Laboratory, Shanghai, China
- <a id="paper-425c18d53155d6f1"></a>**PhyState: From RGB to Physics-Grounded 4D Latent World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28870)* · [Paper](https://arxiv.org/abs/2612.28870) · [Project](https://phystate.github.io/)<br>
  Yuqun Wu et al. · Stability AI; University of Illinois Urbana-Champaign
- <a id="paper-6d83da79f23afe7b"></a>**PixelWorld: Physically Consistent Video Generation with Pixel Programming** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47147)* · [Paper](https://arxiv.org/abs/2612.47147) · [Code](https://github.com/Sphere-AI-Lab/PixelWorld) · [Project](https://spherelab.ai/PixelWorld/)<br>
  Siyuan Ma et al. · CUHK; ByteDance; Westlake University; +7 institutions
- <a id="paper-ddf4e6cb38214141"></a>**PlayGen2: Learning Real-Time Playable Worlds with Explicit 3D State** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.07867)* · [Paper](https://arxiv.org/abs/2611.07867) · [Code](https://github.com/MajorDavidZhang/PlayGen-2)<br>
  Jihai Zhang et al. · The Chinese University of Hong Kong; Wellington College; Tencent; +1 institutions
- <a id="paper-2102d3283221181c"></a>**Point Dynamics as Proxy for Robotic World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25946)* · [Paper](https://arxiv.org/abs/2611.25946) · [Project](https://marsaki.github.io/point-dynamics-proxy/)<br>
  Dong An et al. · Institute of Foundation Models; Mohamed bin Zayed University of Artificial Intelligence
- <a id="paper-a78957d0a546188f"></a>**PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.43639)* · [Paper](https://arxiv.org/abs/2612.43639) · [Project](https://godnpeter.github.io/PointmapVLA-projectpage/) · [Code](https://github.com/DAVIAN-Robotics/PointmapVLA) · [HF Model](https://huggingface.co/DAVIAN-Robotics/PointmapVLA-Pretrained)<br>
  Dongyoon Hwang et al. · KAIST AI; Holiday Robotics
- <a id="paper-28020b0002ce0d58"></a>**PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07628)* · [Paper](https://arxiv.org/abs/2612.07628) · [Code](https://github.com/SNU-VGILab/pokeworld) · [Project](https://sisyphm.com/pokeworld-page/) · [HF Model](https://huggingface.co/sisyphm/pokeworld) · [Dataset](https://huggingface.co/datasets/sisyphm/pokeworld-recordings)<br>
  Minhyuk Hwang, Joonghyuk Shin, Jaesik Park · Seoul National University
- <a id="paper-07f581e485bcadb4"></a>**Predictive Closure: A Set-Level Characterization of JEPA's Feature Selection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27364)* · [Paper](https://arxiv.org/abs/2610.27364) · [Code](https://github.com/Mosh0110/predictive-closure)<br>
  Mosh Levy, Aly Lidayan, Yoav Goldberg · Bar-Ilan University; University of California, Berkeley; Allen Institute for AI
- <a id="paper-c0b4e092d8f1862d"></a>**Predictive Surprise as Self-Grounding Concept Bottleneck for Interpretable Time Series** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12955)* · [Paper](https://arxiv.org/abs/2611.12955) · [Code](https://github.com/Sachithx/ConceptTime)<br>
  Sachith Abeywickrama et al. · Nanyang Technological University; Institute of Advanced Intelligence and Computing (IAIC), A*STAR; Department of Computer Science, Khalifa University; +1 institutions
- <a id="paper-8d5220989949f5cf"></a>**PrimeSim: A Generalist World Model Simulator from Large-Scale Cross-Embodiment Demonstrations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04870)* · [Paper](https://arxiv.org/abs/2611.04870) · [Project](https://primebottech.github.io/PrimeSim-website)<br>
  Travis Davies et al. · PrimeBot Research; Southeast University; Shanghai Jiao Tong University; +5 institutions
- <a id="paper-da238e820c03f75d"></a>**Prior-Driven Multi-Scale Causal Discovery in Topological Event Sequences for Anomaly Tracing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38677)* · [Paper](https://arxiv.org/abs/2611.38677)<br>
  Jiyu Tian, Mingchu Li, Liming Chen, M-Tahar Kechadi · Dalian University of Technology; Jiangxi Normal University; University College Dublin
- <a id="paper-272dd2a6c86727a9"></a>**Probing Spatial State Representations in Visual Foundation Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40636)* · [Paper](https://arxiv.org/abs/2610.40636) · [Project](https://yyyybq.github.io/probing-spatial-state/) · [Code](https://github.com/yyyybq/Probing_Spatial_State_Release)<br>
  Baiqiao Yin et al. · New York University; Nanyang Technological University; The Hong Kong University of Science and Technology; +1 institutions
- <a id="paper-55f30063948e4566"></a>**Projective Steering of In Situ-Identified Attention Heads Improves Directional Relation Prediction in Vision-Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38708)* · [Paper](https://arxiv.org/abs/2611.38708)<br>
  Patricia St¨ohr, Hannah Kniesel, Timo Ropinski · Ulm University
- <a id="paper-db2f2ea048cd3583"></a>**Proving and Improving the Platonic Representation Hypothesis with JEPAs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39302)* · [Paper](https://arxiv.org/abs/2610.39302) · [Code](https://github.com/galilai-group/prh-proof) · [Project](https://huggingface.co/spaces/galilai-group/prh_demo)<br>
  Randall Balestriero, Yann LeCun · Brown University; New York University; AMI Labs
- <a id="paper-ba5b84051bbc46cb"></a>**Proxy-Adjusted Causal Discovery from Targeted Interventions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.23897)* · [Paper](https://arxiv.org/abs/2609.23897)<br>
  Li Chen, Wei Pan, Xiaotong Shen · University of Minnesota
- <a id="paper-f37688b1a76cb9e9"></a>**ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10888)* · [Paper](https://arxiv.org/abs/2612.10888) · [Project](https://yuanhong-zheng.github.io/proxyeditor/) · [Code](https://github.com/Yuanhong-Zheng/proxyeditor) · [HF Model](https://huggingface.co/zyh200727/ProxyEditor)<br>
  Yuanhong Zheng et al. · PKU; Kling AI Research; HKUST (GZ); +2 institutions
- <a id="paper-100a08dc6c6bf429"></a>**RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05501)* · [Paper](https://arxiv.org/abs/2612.05501) · [Project](https://radgb.github.io/) · [Code](https://github.com/RadGB/RadGB)<br>
  Merav Keidar, Tzofi Klinghoffer, Tomer Borreda, Or Litany · Technion; MIT; NVIDIA
- <a id="paper-fda1c36ecdaae901"></a>**Radio2Map: Reading 3D Cities from Sparse Radio Measurements with an Image Editor** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03464)* · [Paper](https://arxiv.org/abs/2612.03464)<br>
  Xin Li, Yiyang Zhu, Chau Yuen · Nanyang Technological University; OpenMaxwell
- <a id="paper-328d19a6d649c766"></a>**Rate-Based Causal Discovery for Heavy-Tailed Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15051)* · [Paper](https://arxiv.org/abs/2610.15051)<br>
  Vishal Routh · University of Georgia
- <a id="paper-0ce4928ba2e43105"></a>**Real-Time VLAs with World Model Foresight** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17132)* · [Paper](https://arxiv.org/abs/2612.17132) · [Project](https://wm4vla.github.io/) · [Code](https://github.com/ky-ji/WM4VLA) · [HF Model](https://huggingface.co/Kerwin0001/WM4VLA)<br>
  Kangye Ji et al. · Tsinghua University; Peking University; Velabot AI
- <a id="paper-f2e625c2bdaacdb1"></a>**Recovered or Memorized? Investigating Dynamical Consistency and Faithfulness in World Model Latents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18807)* · [Paper](https://arxiv.org/abs/2611.18807) · [Code](https://github.com/jfran03/dynamical-investigation)<br>
  Jerome Francisco, Kyle Deng, George Flint, Kevin Zhu · Southern Alberta Institute of Technology; Carleton University; University of California, Berkeley; +1 institutions
- <a id="paper-83c6d79bf4cdf343"></a>**Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41277)* · [Paper](https://arxiv.org/abs/2611.41277) · [Project](https://aawangas.github.io/ref-renderer/)<br>
  Anbang Wang et al. · The Hong Kong University of Science and Technology; Tencent
- <a id="paper-07ba9b81fc275bba"></a>**Relational Learning as World Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.16763)* · [Paper](https://arxiv.org/abs/2610.16763) · [Code](https://github.com/oooranz/TabWM) · [HF Model](https://huggingface.co/oooranz/TabWM)<br>
  Zheyu Zhang, Gjergji Kasneci · Technical University of Munich; Munich Center for Machine Learning (MCML)
- <a id="paper-a77e0de913ae3ba2"></a>**Residual-Based Causal Discovery via Pretrained In-Context Quantile Regression** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29530)* · [Paper](https://arxiv.org/abs/2610.29530) · [Code](https://github.com/causality-lab/loscar)<br>
  Daniel Klippert, Quang Nhat Huynh, Alexander Marx · TU Dortmund University; Research Center Trustworthy Data Science and Security, University Alliance Ruhr; University of M¨unster
- <a id="paper-2a0760082899cf77"></a>**ResWAM: Learning What Changes, Not What Stays, for World-Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19559)* · [Paper](https://arxiv.org/abs/2611.19559) · [Code](https://github.com/OPTML-Group/ResWAM)<br>
  Chongyu Fan et al. · Michigan State University; Cisco; University of Michigan; +1 institutions
- <a id="paper-eabdb5a997114a12"></a>**Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41457)* · [Paper](https://arxiv.org/abs/2612.41457) · [Project](https://scene-graph.github.io/survey/)<br>
  Shengqiong Wu et al. · University of Oxford; University of Bath; The Hong Kong University of Science and Technology; +2 institutions
- <a id="paper-48ad5131a0648190"></a>**ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22746)* · [Paper](https://arxiv.org/abs/2612.22746) · [Project](https://wswdx.github.io/ReWAM/)<br>
  Dongxu Wei et al. · Westlake University; Afari Intelligent Drive
- <a id="paper-8202760640131977"></a>**Right Screen, Wrong Transition: World Models as Verifiers for GUI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11942)* · [Paper](https://arxiv.org/abs/2610.11942) · [Code](https://github.com/jiamingzhang94/lgwm) · [Dataset](https://huggingface.co/datasets/jiamingzz/lgwm-data) · [HF Model](https://huggingface.co/jiamingzz/lgwm)<br>
  Jiaming Zhang et al. · Nanyang Technological University; Institute of Science Tokyo; Sony AI
- <a id="paper-1db91b969315e0dd"></a>**RoboForcing: Streaming Action-Conditioned World Models across Embodiments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28590)* · [Paper](https://arxiv.org/abs/2612.28590) · [Project](https://unia0735.github.io/roboforcing/)<br>
  Runjia Qian et al. · Riemann Dynamics; NTU; SJTU; +3 institutions
- <a id="paper-d7f2c0ab49b50257"></a>**Roll-JEPA: Compressing the World Without Losing Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37438)* · [Paper](https://arxiv.org/abs/2612.37438) · [Project](https://teee000.github.io/Roll-JEPA/) · [Code](https://github.com/teee000/Roll-JEPA)<br>
  Fan Yang et al. · Tianjin University; The Hong Kong University of Science and Technology; Shenzhen University of Advanced Technology
- <a id="paper-9a7fdd3c6dd57014"></a>**Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26855)* · [Paper](https://arxiv.org/abs/2610.26855) · [Project](https://ropedia.github.io/ropedia-w0/) · [Code](https://github.com/Ropedia/ropedia-w0) · [HF Model](https://huggingface.co/ropedia-ai/Ropedia-W0)<br>
  Tianqi Liu et al. · Nanyang Technological University; Ropedia; Duke University; +2 institutions
- <a id="paper-e0ce81ff789e9233"></a>**RynnUnify: Towards Unified Embodied Brain** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32965)* · [Paper](https://arxiv.org/abs/2610.32965) · [Code](https://github.com/alibaba-damo-academy/RynnUnify) · [Project](https://alibaba-damo-academy.github.io/RynnUnify.github.io) · [HF Model](https://huggingface.co/Alibaba-DAMO-Academy/RynnUnify-Base) · [HF Model](https://huggingface.co/Alibaba-DAMO-Academy/RynnUnify-Agentic-Reasoner) · [HF Model](https://huggingface.co/Alibaba-DAMO-Academy/RynnUnify-WAM-RoboCasa)<br>
  Minghao Zhu et al. · DAMO Academy, Alibaba Group; Hupan Lab
- <a id="paper-3efc09e769e337d1"></a>**RynnWorld-Latent: A Cross-Embodiment World Model Conditioned on Universal Latent Actions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36791)* · [Paper](https://arxiv.org/abs/2610.36791) · [Project](https://alibaba-damo-academy.github.io/RynnWorld-Latent.github.io) · [Code](https://github.com/alibaba-damo-academy/RynnWorld-Latent) · [HF Model](https://huggingface.co/Alibaba-DAMO-Academy/RynnWorld-Latent)<br>
  Haoyu Zhao et al. · DAMO Academy, Alibaba Group; Hong Kong Embodied AI Lab; CUHK; +1 institutions
- <a id="paper-14788472ce7d423e"></a>**S-Mind: Internalizing Multi-View Geometry for Spatial Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28649)* · [Paper](https://arxiv.org/abs/2611.28649) · [Project](https://kanaboon1.github.io/S-Mind/) · [Code](https://github.com/KANABOON1/S-Mind) · [HF Model](https://huggingface.co/KANABOON1/S-Mind) · [Dataset](https://huggingface.co/datasets/KANABOON1/S-Mind-Data)<br>
  Muxin Fu et al. · The Hong Kong University of Science and Technology; Nanyang Technological University; National University of Singapore; +1 institutions
- <a id="paper-a293907f11982b44"></a>**Sample Dependence-Aware Blind Source Separation for Linear Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.06656)* · [Paper](https://arxiv.org/abs/2610.06656)<br>
  Cihan Eralp Kumbasar, Emin Erdem Kumbasar, T¨ulay Adali · University of Maryland Baltimore County
- <a id="paper-3d80f1abd6ff2ffd"></a>**ScaleNav: Scalable Internet Video Pretraining for Language-Conditioned Local Navigation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25690)* · [Paper](https://arxiv.org/abs/2610.25690) · [Project](https://zju3dv.github.io/ScaleNav/) · [Code](https://github.com/MachEmbodied/ScaleNav)<br>
  Yihui Yang et al. · Zhejiang University; Li Auto Inc.; Shenzhen University
- <a id="paper-9f6561b2a28884a6"></a>**SCDM: Scalable Causal Discovery in Nonlinear Temporal Systems with Meta-Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29992)* · [Paper](https://arxiv.org/abs/2610.29992) · [Project](https://shaogangren.github.io/SCDM/) · [Code](https://github.com/ShaogangRen/SCDM)<br>
  Jingbo Wang, Kegeng Tang, Zihao Wang, Shaogang Ren · University of Tennessee at Chattanooga
- <a id="paper-1fea257ddc4d4031"></a>**SCENARIO: Physically Controllable Video Generation with Physical Scene Guidance** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39719)* · [Paper](https://arxiv.org/abs/2611.39719) · [Code](https://github.com/Hammour-steak/SCENARIO) · [Project](https://scenario-video.github.io) · [Dataset](https://github.com/Hammour-steak/SCENARIO-Data) · [Dataset](https://huggingface.co/datasets/Hammour/SCENARIO-Data)<br>
  Conghan Yue et al. · Institute of Trustworthy Embodied AI, Fudan University; China Mobile Shanghai ICT Co., Ltd.
- <a id="paper-22188cb2f25beed0"></a>**SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning over Videos** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26210)* · [Paper](https://arxiv.org/abs/2612.26210) · [Project](https://visionary-laboratory.github.io/SceneCompiler/)<br>
  Yiming Zhang et al. · Shanghai Jiao Tong University; Cornell University; University of Science and Technology of China; +2 institutions
- <a id="paper-b345d92ddaa66950"></a>**Schema-Guided LLM Verification and Conflict Resolution between LLM-Based and Data-Driven Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37328)* · [Paper](https://arxiv.org/abs/2611.37328) · [Code](https://github.com/Amana-Batool/Framework-LLM-CR)<br>
  Amana Batool et al. · Griffith University; University of Minnesota
- <a id="paper-f8c5834bbedb66ee"></a>**Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04349)* · [Paper](https://arxiv.org/abs/2612.04349) · [Project](https://cvlab-kaist.github.io/Quartet4D)<br>
  Woojeong Jin et al. · KAIST AI; NAVER Cloud
- <a id="paper-e2d8ec7bb639f952"></a>**Self-Distilling Future Video Representations for World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30320)* · [Paper](https://arxiv.org/abs/2610.30320) · [Project](https://huiwon-jang.github.io/FRED/) · [Code](https://github.com/suhyeok-jang/FRED)<br>
  Huiwon Jang et al. · KAIST; RLWRLD
- <a id="paper-1b0d865631d79753"></a>**Self-Supervised Camera-Controllable World Models with Latent Transform Attention** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15909)* · [Paper](https://arxiv.org/abs/2612.15909) · [Project](https://joon-stack.github.io/LTA/) · [Code](https://github.com/joon-stack/LTA) · [HF Model](https://huggingface.co/quiet-storm/LTA)<br>
  Youngjoon Jeong et al. · Seoul National University; Massachusetts Institute of Technology; KAIST; +3 institutions
- <a id="paper-9dccded95c260966"></a>**Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11222)* · [Paper](https://arxiv.org/abs/2612.11222) · [Project](https://seoul-drive-model.github.io)<br>
  Hyunwook Choi et al. · KAIST AI; NAVER AI Lab; SNU AIIS
- <a id="paper-a760ce56b81ba625"></a>**Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05086)* · [Paper](https://arxiv.org/abs/2612.05086) · [Project](https://seoul-world-model-2.github.io)<br>
  Geon Yeong Park et al. · KAIST AI; NAVER AI Lab; NAVER LABS; +1 institutions
- <a id="paper-809cf97dbbeca154"></a>**ShowNow: Fine-Grained Speculative Streaming for Responsive World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34693)* · [Paper](https://arxiv.org/abs/2611.34693) · [Code](https://github.com/showlab/ShowNow) · [HF Model](https://huggingface.co/songyiren/ShowNow-5B-8F) · [Dataset](https://huggingface.co/datasets/songyiren/ShowNow-MultiFuture)<br>
  Yiren Song, Guian Fang, Mike Zheng Shou · Show Lab, National University of Singapore
- <a id="paper-a18dad02bc132ecb"></a>**Simulator-as-Proxy World Model for Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32786)* · [Paper](https://arxiv.org/abs/2611.32786) · [Project](https://sim-pwm.pages.dev/) · [Code](https://github.com/TingtingLiao/SimPWM)<br>
  Tingting Liao et al. · Mohamed bin Zayed University of Artificial Intelligence; University of California, San Diego; Pinscreen
- <a id="paper-ff5ed4b91b994247"></a>**Skeleton-Grounded Latent Action Model for Robot World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31474)* · [Paper](https://arxiv.org/abs/2610.31474) · [Project](https://aopolin-lv.github.io/SkeLAM/)<br>
  Qi Lv et al. · HIT (Shenzhen); Show Lab, NUS; Ping An Tech
- <a id="paper-59d34218b71e191a"></a>**SLALOM: Streaming Localization And Long-term Object Mapping from Video** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42257)* · [Paper](https://arxiv.org/abs/2612.42257) · [Project](https://fischer-tom.github.io/projects/slalom/)<br>
  Tom Fischer et al. · University of Technology Nuremberg; Inria; ´Ecole normale sup´erieure; +2 institutions
- <a id="paper-fccc1ba3d58415fb"></a>**Slot-JEPA: Object-Structured Prediction Interfaces for Latent World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28074)* · [Paper](https://arxiv.org/abs/2610.28074) · [Code](https://github.com/KID-7391/Slot-JEPA)<br>
  Peisong Wen et al. · School of Computer Science and Technology, University of Chinese Academy of Sciences; State Key Laboratory of AI Safety, Institute of Computing Technology, Chinese Academy of Sciences; Beijing Academy of Artificial Intelligence; +2 institutions
- <a id="paper-c240ab3711bca186"></a>**Solv3R: 3D Looped Transformer as a Multi-view Solver** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02857)* · [Paper](https://arxiv.org/abs/2611.02857) · [Project](https://ubc-vision.github.io/solv3r/)<br>
  Jeong-gi Kwak et al. · University of British Columbia; Wayve Labs; Simon Fraser University; +3 institutions
- <a id="paper-4193312b20abb0e8"></a>**SpaceNeXt: Spatial Understanding Is All About Language-Geometry Consistency** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30876)* · [Paper](https://arxiv.org/abs/2612.30876) · [Project](https://spacenext-si.github.io/)<br>
  Yunheng Li et al. · VCIP, CS, Nankai University; NKIARI, Shenzhen Futian; Nanyang Technological University; +1 institutions
- <a id="paper-b72cadb5b3a0c515"></a>**Spatial Harness: Grounding Spatial Reasoning in Executable World States with Physics Engines** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11344)* · [Paper](https://arxiv.org/abs/2611.11344) · [Code](https://github.com/tmlr-group/Spatial-Harness)<br>
  Chentao Cao et al. · Hong Kong Baptist University; ByteDance Seed
- <a id="paper-4da3aa92b91598c3"></a>**Spectral World Renderer: Unified 3D Hyperspectral Unmixing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19520)* · [Paper](https://arxiv.org/abs/2610.19520) · [Project](https://ming053l.github.io/Spectral-World-Renderer/) · [Code](https://github.com/ming053l/Spectral-World-Renderer) · [Dataset](https://huggingface.co/datasets/ming0531/SWR-Bench)<br>
  Chia-Ming Lee et al. · University at Albany, State University of New York; National Yang Ming Chiao Tung University; National Cheng Kung University
- <a id="paper-07d363d78c9dadb1"></a>**SpecWM: Turning Verification into Refinement for Streaming World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26211)* · [Paper](https://arxiv.org/abs/2611.26211)<br>
  Jiaming Li et al. · Huazhong University of Science and Technology; Tencent; Peking University; +1 institutions
- <a id="paper-9fd12fe38f3562bf"></a>**STAGE: Spatio-Temporal Augmented Graph Expansion for Weakly Supervised Cross-Tweet Event Causality Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26255)* · [Paper](https://arxiv.org/abs/2611.26255)<br>
  Hieu Minh Duong, Todd Gary, Eugene Levin, Long Nguyen · University of Louisville; Meharry Medical College
- <a id="paper-6ff444437deb0829"></a>**Staged directed acyclic graphs for context-specific causal discovery in health data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32378)* · [Paper](https://arxiv.org/abs/2612.32378)<br>
  Manuele Leonelli · School of Science and Technology, IE University
- <a id="paper-9689553423421d52"></a>**State World Models: Execute the Rules, Generate the Pixels** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26811)* · [Paper](https://arxiv.org/abs/2610.26811) · [Code](https://github.com/Zhangyr2022/StateWorldModel) · [Project](https://ivg-yanranzhang.github.io/StateWorldModel/) · [Dataset](https://huggingface.co/datasets/Louis0411/StateWorldModel)<br>
  Chan Yan Ki et al. · Department of Automation, Tsinghua University, China; GigaAI
- <a id="paper-396fd4621d154ffe"></a>**StateFlow: Modeling Out-of-Sight State Evolution of Video World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31529)* · [Paper](https://arxiv.org/abs/2612.31529) · [Project](https://sihuiji.github.io/StateFlow.github.io/)<br>
  Sihui Ji et al. · The University of Hong Kong; Adobe Research
- <a id="paper-5ee0455a5de2daf4"></a>**States Before Pixels: Large-scale Text-to-Video Generation in Representation Space** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35523)* · [Paper](https://arxiv.org/abs/2612.35523) · [Project](https://tianxingwu.github.io/pages/WorldFlow/) · [Code](https://github.com/KlingAIResearch/WorldFlow)<br>
  Tianxing Wu et al. · Nanyang Technological University; KlingAI Research; The University of Hong Kong
- <a id="paper-bcf3506533d1345c"></a>**Statistical Inference for Causal Discovery under Selection and Latent Variables via Single-Target Interventions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.28856)* · [Paper](https://arxiv.org/abs/2609.28856)<br>
  Xiaotian Hou, Kwangmoon Park, Hongzhe Li · University of Pennsylvania
- <a id="paper-c36a7ebcd0bd12a0"></a>**Steering Black-Box Large Language Model Agents with Pitfall Anticipation World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29139)* · [Paper](https://arxiv.org/abs/2610.29139)<br>
  Jiongxiao Wang et al. · University of Wisconsin–Madison; AWS AI
- <a id="paper-0c32b0359290f13c"></a>**SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38982)* · [Paper](https://arxiv.org/abs/2612.38982) · [Code](https://github.com/Thrillcrazyer/SunyaWM) · [Project](https://thrillcrazyer.github.io/BuddhaWM) · [HF Model](https://huggingface.co/Thrillcrazyer/SunyaWM)<br>
  Taekhyun Park, Minseop Kim, Sunghyun Sim, Hyerim Bae · Pusan National University; Changwon National University
- <a id="paper-b5ae238af68ca3a1"></a>**SuperArt: Articulated Object Decomposition with Consistent Superquadrics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10413)* · [Paper](https://arxiv.org/abs/2612.10413) · [Project](https://da-eun07.github.io/superart/)<br>
  Daeun Lee et al. · Seoul National University; IMPA; ETH Zurich; +1 institutions
- <a id="paper-a4254c0719163aa0"></a>**Supervise Relations, Not Answers: Relational State Identification for Spatial World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41228)* · [Paper](https://arxiv.org/abs/2611.41228)<br>
  Yihao Hu et al. · Ant International; Westlake University; University of Science and Technology of China
- <a id="paper-8c8f7ed5bf9a5333"></a>**SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29342)* · [Paper](https://arxiv.org/abs/2612.29342) · [Project](https://dagroup-pku.github.io/SwiftWAM/) · [Code](https://github.com/DAGroup-PKU/SwiftWAM) · [HF Model](https://huggingface.co/Laplx/SwiftWAM)<br>
  Hao Chen et al. · Peking University
- <a id="paper-506b9ca9ad2bfeba"></a>**Synchro: Learning a Unified Video World Model with View-Time Autoregression** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04228)* · [Paper](https://arxiv.org/abs/2612.04228) · [Project](https://synchro-world-model.github.io/)<br>
  Zun Wang et al. · UNC Chapel Hill; Adobe Research; Roblox
- <a id="paper-d4ff69c3b973608c"></a>**Taking Apart and Putting Together: Tracking Objects Through Physical Transformations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27398)* · [Paper](https://arxiv.org/abs/2611.27398) · [Project](https://davidegardenal.github.io/tipo-tracking)<br>
  Davide Gardenal et al. · University of Trento; AMIAD, Pôle Recherche, Palaiseau; Fondazione Bruno Kessler
- <a id="paper-52061fc0e3d2f2da"></a>**Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41771)* · [Paper](https://arxiv.org/abs/2611.41771) · [Code](https://github.com/leggedrobotics/terrain-grounded-imagination)<br>
  Matthias Heyrman, Marco Hutter · Robotic Systems Lab, ETH Z¨urich
- <a id="paper-ecac0d090e344ca4"></a>**The Geometry of Action-Induced Change in World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39633)* · [Paper](https://arxiv.org/abs/2612.39633) · [Code](https://github.com/yupuyao/l2wm) · [Project](https://yupuyao.github.io/l2wm.github.io)<br>
  Yupu Yao, Lu Cheng · Pennsylvania State University
- <a id="paper-c7e757199e9fcb15"></a>**The Statistical Cost of Causal Discovery with Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34050)* · [Paper](https://arxiv.org/abs/2609.34050)<br>
  Sunmin Oh, Seungsu Han, Gunwoong Park · Seoul National University; Princeton University
- <a id="paper-5a7fbd132c54f7e8"></a>**Time Series Structure Learning with Local Causal Parent Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26232)* · [Paper](https://arxiv.org/abs/2611.26232) · [Code](https://github.com/jmaasch/itpd)<br>
  Jacqueline Maasch et al. · Cornell Tech; Abel AI; Arizona State University
- <a id="paper-11a223b079e00481"></a>**Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13532)* · [Paper](https://arxiv.org/abs/2612.13532) · [Project](https://bl9cksheep.github.io/touch-in-the-loop/) · [Code](https://github.com/bl9cksheep/touch-in-the-loop-code)<br>
  Moyang Liu et al. · Beihang University, Beijing, China; National University of Singapore, Singapore; TARS Robotics, Shanghai, China; +2 institutions
- <a id="paper-7aa7b9d643d15ca5"></a>**Toward Social World Models: Emergent Stories and Playable Cinematic Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35062)* · [Paper](https://arxiv.org/abs/2611.35062)<br>
  Zoooo team · Banana Lab; HKUST; Stanford University
- <a id="paper-fd32bdeee4fbc00c"></a>**Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22942)* · [Paper](https://arxiv.org/abs/2612.22942) · [Project](https://cvlab-kaist.github.io/TAM)<br>
  Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh · KAIST AI; Queen Mary University of London
- <a id="paper-6a68af507ae4fe73"></a>**Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06312)* · [Paper](https://arxiv.org/abs/2612.06312)<br>
  Jerry Xiong, Ying Shen, Ismini Lourentzou · University of Illinois Urbana-Champaign
- <a id="paper-101b702956cd1a4f"></a>**ULoC: A Sparse Foundation Model for the Unified Ladder of Causation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27545)* · [Paper](https://arxiv.org/abs/2612.27545) · [HF Model](https://huggingface.co/liminalplanes/uloc)<br>
  Max Pagels · Independent Researcher
- <a id="paper-9d2f4f43a3663915"></a>**UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02942)* · [Paper](https://arxiv.org/abs/2612.02942) · [Project](https://yeyinglab.github.io/UnboundRun/) · [Code](https://github.com/YeyingLab/UnboundRun) · [HF Model](https://huggingface.co/dxy214/UnboundRun) · [Dataset](https://huggingface.co/datasets/teawhite/GameCrafter-Parkour-v3)<br>
  Xiyao Deng, Zhiyang Deng, Xingyi Yang, Yeying Jin · Tencent; National University of Singapore; The Hong Kong Polytechnic University
- <a id="paper-5a5b4412db66e640"></a>**Unified Law for Visual Tasks (The Four Laws of Computer Vision)** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24917)* · [Paper](https://arxiv.org/abs/2611.24917) · [Project](https://world-snapshot.github.io/WSMs) · [Code](https://github.com/World-Snapshot/WSMs) · [Code](https://github.com/World-Snapshot/ControlWorld) · [Code](https://github.com/World-Snapshot/wsg)<br>
  Sen Fang et al. · Rutgers; NTU; UCF; +2 institutions
- <a id="paper-978ab1548d321e02"></a>**UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07585)* · [Paper](https://arxiv.org/abs/2612.07585) · [Code](https://github.com/AresCheah/UniGaussianGPT)<br>
  Yuchen Xie et al. · Nanyang Technological University; Zhejiang University; Monash University
- <a id="paper-2bf9cca50cec1727"></a>**UniWAVE: Unifying World as Video for Embodied Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11656)* · [Paper](https://arxiv.org/abs/2612.11656) · [Project](https://joshmiao.github.io/UniWAVE)<br>
  Yikun Miao et al. · The Hong Kong University of Science and Technology (HKUST); KlingAI Research
- <a id="paper-b5d2aa481edfee3f"></a>**Unsupervised learning of physical concepts via causal representation learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36683)* · [Paper](https://arxiv.org/abs/2611.36683)<br>
  Callum Duffy, Carl Fredriksson, Michael O’Riordan, Ciar´an M. Gilligan-Lee · University College London; Spotify
- <a id="paper-9f0b1afaa9684d4a"></a>**Using Heteroscedasticity for Causal Discovery under Hidden Confounding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21219)* · [Paper](https://arxiv.org/abs/2610.21219)<br>
  Jing Zou, Wei Li, Wei Lin · Peking University; Renmin University of China
- <a id="paper-cf2e288d5f7302fd"></a>**VCLMU: Mechanism-Centric Virtual Cell World Modeling for Perturbation Response** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04475)* · [Paper](https://arxiv.org/abs/2610.04475)<br>
  Yuwei Miao et al. · Johnson & Johnson Innovative Medicine; University of Texas at Arlington
- <a id="paper-9366449b47204c4e"></a>**Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39604)* · [Paper](https://arxiv.org/abs/2612.39604) · [Project](https://nagara214.github.io/video-editing-as-coding/)<br>
  Zhengxuan Wei et al. · Nanjing University; ShanghaiTech University; Tsinghua University; +1 institutions
- <a id="paper-4ecb3c693a68bb28"></a>**VideoCoS: When Do Executable World States Help Video Reasoning and Generation?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35375)* · [Paper](https://arxiv.org/abs/2611.35375) · [Project](https://videocos.github.io)<br>
  Shoubin Yu et al. · UNC Chapel Hill
- <a id="paper-6057a7437a99f1c3"></a>**Vision-Language-Delta-Action: Learning Compact Deltas as Actionable Transition Interfaces for Robotic Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25874)* · [Paper](https://arxiv.org/abs/2610.25874) · [Code](https://github.com/baidu-baige/LoongForge/tree/master/cookbook/loongforge-vlda) · [Project](https://baidu-baige.github.io/LoongForge/projects/vlda.html) · [Code](https://github.com/baidu-baige/LoongForge)<br>
  Lingsen Zhang et al. · Harbin Institute of Technology, Shenzhen; Baidu, Inc.; Shenzhen Loop Area Institute
- <a id="paper-341ba2f019ab9820"></a>**VoxWM: A Self-Evolving Voxel World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37697)* · [Paper](https://arxiv.org/abs/2612.37697)<br>
  Xingjian Tian et al. · Tsinghua University
- <a id="paper-8ae2ab7860864afe"></a>**WAM Beats VLA on Most Tasks in a Controlled Comparison** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41454)* · [Paper](https://arxiv.org/abs/2612.41454) · [Code](https://github.com/iPPLab/WAM-vs-VLA)<br>
  Ying Wu et al. · Peking University; Southern University of Science and Technology; National University of Singapore
- <a id="paper-9dd10e18f9f3748f"></a>**WAMderer: Spatially Grounded World-Action Model for Coherent Traversals** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04359)* · [Paper](https://arxiv.org/abs/2612.04359) · [Project](https://cvlab-kaist.github.io/WAMderer/)<br>
  Siyoon Jin et al. · KAIST AI; NAVER LABS
- <a id="paper-e79d002c5ad80bc3"></a>**WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.48085)* · [Paper](https://arxiv.org/abs/2612.48085) · [Project](https://guanjiechen118.github.io/WeaveWAM/)<br>
  Guanjie Chen et al. · Riemann Dynamics; Shanghai Jiao Tong University; University of Science and Technology of China; +4 institutions
- <a id="paper-e0d85a6a743aa3b2"></a>**What Do Converging Representations Share? A Channel-Theoretic Content Decomposition of Cross-Modal Alignment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08354)* · [Paper](https://arxiv.org/abs/2612.08354) · [Code](https://github.com/fatihkutlu/converging-representations)<br>
  Fatih Kutlu · Department of Artificial Intelligence and Robotics, Van Yüzüncü Yıl University
- <a id="paper-25be5f1bd7762386"></a>**What Makes a Good Symbol for Hybrid Discrete-Continuous Planning?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23010)* · [Paper](https://arxiv.org/abs/2610.23010) · [Project](https://pyywill.github.io/good-symbols/)<br>
  Yiyuan Pan, Changliu Liu, Jiayuan Mao · Carnegie Mellon University; University of Pennsylvania
- <a id="paper-9d874ddba81c3bbf"></a>**What Memory Do World Models Need?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13504)* · [Paper](https://arxiv.org/abs/2612.13504)<br>
  Mingxuan Cui, Shihua Zhang, Haiquan Lu, Xinchao Wang · National University of Singapore
- <a id="paper-15e8418a00dbc25d"></a>**When Should Semantic Priors Enter Partially-Identified Causal Discovery?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14736)* · [Paper](https://arxiv.org/abs/2611.14736)<br>
  Muhammad Ahmed Mohsin et al. · Stanford University; FAST-NUCES; University of Virginia; +3 institutions
- <a id="paper-634012c17fabd8a9"></a>**WM^MLLM: Turning MLLMs into World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24193)* · [Paper](https://arxiv.org/abs/2611.24193) · [Project](https://ztmotalee.github.io/wmmllm/)<br>
  Baiang Li et al. · Princeton University; NVIDIA; OpenEnvision
- <a id="paper-d493bc0c1e2ede99"></a>**Words as Coordinates: Replacing Sparse Autoencoders with Counterfactual Lexical Bases** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09835)* · [Paper](https://arxiv.org/abs/2612.09835) · [Code](https://github.com/k-Jayus/CLB)<br>
  Kaixiang Shu · Independent Researcher
- <a id="paper-95ac8f186579501d"></a>**World As a Program: Programmable Spatial Reasoning for Multimodal LLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40532)* · [Paper](https://arxiv.org/abs/2611.40532) · [Project](https://dreammr.github.io/WoRld-As-a-Program/)<br>
  Wenbin Wang et al. · Wuhan University; Alibaba Group; Beijing Institute of Technology; +1 institutions
- <a id="paper-51b526cf48936017"></a>**World Model Interpretability: From Decoding Representations to Understanding Latent Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25296)* · [Paper](https://arxiv.org/abs/2610.25296) · [Project](https://github.com/Jize-W/Awesome-World-Model-Interpretability)<br>
  Jize Wang et al. · School of Automation and Intelligent Sensing, Shang- hai Jiao Tong University; College of Computing and Data Science, Nanyang Technological University
- <a id="paper-86ec20b09c6a190c"></a>**World Models as Native Latent Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30898)* · [Paper](https://arxiv.org/abs/2611.30898) · [Project](https://pawteam-eai.github.io/native-lam/)<br>
  Qinyue Li et al. · SenseTime Research, Singapore; S-Lab, Nanyang Technological University; ACE Robotics
- <a id="paper-4fab9a768e49ef16"></a>**World Models with Configurable Perception** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27914)* · [Paper](https://arxiv.org/abs/2610.27914) · [Project](https://configwm.github.io) · [Code](https://github.com/yijunshens/ConfigWM) · [Dataset](https://huggingface.co/datasets/YijunShen/ConfigWM)<br>
  Yĳun Shen et al. · East China Normal University; HKUST
- <a id="paper-c4628148d474f124"></a>**World Turing Machine: Learning Read-Write Memory for 3D Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00140)* · [Paper](https://arxiv.org/abs/2612.00140) · [Project](https://mingrui-wu.github.io/worldtm/)<br>
  Mingrui Wu et al. · University of Chinese Academy of Sciences; Westlake University
- <a id="paper-211baf1e65d393a4"></a>**World2Code: Rethinking the Role of Video Diffusion in Code World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41084)* · [Paper](https://arxiv.org/abs/2612.41084) · [Project](https://kevinwang363.github.io/World2Code/)<br>
  Xuechen Wang et al. · AGI Lab, Westlake University; Zhejiang University
- <a id="paper-324d29b3144b8233"></a>**world2vec: Mechanistic world models through latent dynamics learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40637)* · [Paper](https://arxiv.org/abs/2610.40637)<br>
  Tobias Schmidt, Rodrigo Gonzalez Laiz, Krisztián Szuppinger, Steffen Schneider · Helmholtz Munich; Munich Center for Machine Learning (MCML)
- <a id="paper-eb71bae0a95330cc"></a>**WorldBind: Surfel-Anchored Memory for Persistent World Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47186)* · [Paper](https://arxiv.org/abs/2612.47186) · [Project](https://jarrentwu1031.github.io/WorldBind) · [Code](https://github.com/TencentARC/WorldBind) · [HF Model](https://huggingface.co/TencentARC/WorldBind-Base) · [HF Model](https://huggingface.co/TencentARC/WorldBind-Fast)<br>
  Zijie Wu et al. · Huazhong University of Science and Technology; ARC Lab, Tencent IEG
- <a id="paper-ac15d2530c406467"></a>**WorldCompiler: Learn What the View Shows, Execute How the World Changes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41237)* · [Paper](https://arxiv.org/abs/2611.41237)<br>
  Yihao Hu et al. · Ant International; Westlake University; University of Science and Technology of China
- <a id="paper-af4a8c160b0bb6aa"></a>**WorldFlow: Joint Video and 3D Motion Prediction via Large-Scale Pretraining** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39278)* · [Paper](https://arxiv.org/abs/2610.39278) · [Project](https://worldflow-rbs.github.io/)<br>
  Yuhao Lu et al. · RoboScience; National University of Singapore
- <a id="paper-79f36c0e487cca86"></a>**WorldLatent: A Unified 4D Latent Space for World Perception and Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31209)* · [Paper](https://arxiv.org/abs/2611.31209)<br>
  Jingxi Chen et al. · University of Maryland, College Park; Google
- <a id="paper-25475198f8184f2e"></a>**WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11702)* · [Paper](https://arxiv.org/abs/2612.11702) · [Project](https://luocfprime.github.io/WorldRender/)<br>
  Chaofan Luo et al. · ARC Lab, Tencent IEG; Independent Researcher; Tsinghua University; +1 institutions
- <a id="paper-2ce81d0e61aacc28"></a>**WorldRuler: Interactive World Modeling under Configurable Rules** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24869)* · [Paper](https://arxiv.org/abs/2611.24869) · [Project](https://alaya-lab.github.io/WorldRuler) · [Code](https://github.com/AlayaLab/WorldRuler) · [Dataset](https://huggingface.co/datasets/AlayaLab/RuleVerse)<br>
  Mingliang Zhai et al. · Alaya Lab; Beijing Institute of Technology; Shanghai Innovation Institute; +2 institutions
- <a id="paper-01f70cb085f1cddc"></a>**Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09618)* · [Paper](https://arxiv.org/abs/2612.09618) · [Project](https://kowoonho.github.io/Worlds-at-Anchor/)<br>
  Woonho Ko et al. · Yonsei University
- <a id="paper-5083cfdffdde0056"></a>**WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15307)* · [Paper](https://arxiv.org/abs/2612.15307) · [Project](https://manifoldai-research.github.io/worldscape-V3-preview/)<br>
  Jianjie Fang et al. · Tsinghua University; Manifold AI; Zhongguancun Academy; +2 institutions
- <a id="paper-b7765a43c46af2b6"></a>**WorldStream: Streaming Interactive 3D Worlds with Hierarchical Planning and Persistent State** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28827)* · [Paper](https://arxiv.org/abs/2610.28827) · [Project](https://krennic999.github.io/WorldStream/) · [Project](https://krennic999.github.io/WorldStream/blog/)<br>
  Xiaoxiao Ma et al. · University of Science and Technology of China; Joy Future Academy, JD
- <a id="paper-42597acd4531b889"></a>**WorldVerse: Any Views To Compose, One World To Traverse** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39578)* · [Paper](https://arxiv.org/abs/2612.39578) · [Project](https://world-verse.github.io)<br>
  Yuxue Yang et al. · University of Chinese Academy of Sciences; Institute of Automation, Chinese Academy of Sciences; Tencent Hunyuan
- <a id="paper-c170eb9509688676"></a>**Write, Evolve, Read: Streaming Cameras into a Persistent World State for 4D Occupancy Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30573)* · [Paper](https://arxiv.org/abs/2611.30573) · [Code](https://github.com/wangzian828/PersistWorld) · [Project](https://wangzian828.github.io/PersistWorld)<br>
  ZiAn Wang et al. · Jilin University; Shanghai Jiao Tong University; Huazhong University of Science and Technology; +1 institutions
- <a id="paper-7c0543a2463a80ee"></a>**Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06836)* · [Paper](https://arxiv.org/abs/2612.06836) · [Code](https://github.com/xieshuaiyang02/Phi-WAM) · [Project](https://phi-wam.netlify.app/) · [HF Model](https://huggingface.co/shuaiyangX/Phi-WAM-LIBERO-Long)<br>
  Shuaiyang Xie et al. · Ocean University of China; University of Science and Technology of China; five-ages
- <a id="paper-14628d0452b3d705"></a>**Ψ-0.6: Adaptive Streams of Thought in a Unified Vision-Language World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32177)* · [Paper](https://arxiv.org/abs/2610.32177) · [Project](https://github.com/neuroailab/psi-0.6)<br>
  Khai Loong Aw et al. · Stanford University

### 2023

- <a id="f06"></a>**DreamCoder: Growing generalizable, interpretable knowledge with wake-sleep Bayesian program learning** · *[Philosophical Transactions of the Royal Society A 2023](https://doi.org/10.1098/rsta.2022.0050)* · [Paper](https://arxiv.org/abs/2006.08381) · [Code](https://github.com/ellisk42/ec)<br>
  Kevin Ellis et al. · MIT; NeuroSpin; Center for Brains, Minds and Machines
- <a id="csiva"></a>**Learning to Induce Causal Structure** · *[ICLR 2023](https://openreview.net/forum?id=hp_RwhKDJ5)* · [Paper](https://arxiv.org/abs/2204.04875)<br>
  Nan Rosemary Ke et al. · DeepMind; Mila; Polytechnique Montréal; +2 institutions

### 2022

- <a id="avici"></a>**Amortized Inference for Causal Structure Learning** · *[NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/54f7125dee9b8b3dc798bb9a082b09e2-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2205.12934) · [Code](https://github.com/larslorch/avici)<br>
  Lars Lorch et al. · ETH Zurich; Max Planck Institute for Intelligent Systems
- <a id="dag-gflownet"></a>**Bayesian Structure Learning with Generative Flow Networks** · *[UAI 2022](https://proceedings.mlr.press/v180/deleu22a.html)* · [Paper](https://arxiv.org/abs/2202.13903) · [Code](https://github.com/tristandeleu/jax-dag-gflownet)<br>
  Tristan Deleu et al. · Mila, Université de Montréal; Technical University of Munich; KTH Royal Institute of Technology; +1 institutions
- <a id="citris"></a>**CITRIS: Causal Identifiability from Temporal Intervened Sequences** · *[ICML 2022](https://proceedings.mlr.press/v162/lippe22a.html)* · [Paper](https://arxiv.org/abs/2202.03169) · [Code](https://github.com/phlippe/CITRIS)<br>
  Phillip Lippe et al. · University of Amsterdam; MIT-IBM Watson AI Lab; Qualcomm AI Research
- <a id="weakly-supervised-crl"></a>**Weakly supervised causal representation learning** · *[NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/fa567e2b2c870f8f09a87b6e73370869-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2203.16437) · [Code](https://github.com/Qualcomm-AI-research/weakly-supervised-causal-representation-learning)<br>
  Johann Brehmer, Pim de Haan, Phillip Lippe, Taco Cohen · Qualcomm AI Research; University of Amsterdam

### 2021

- <a id="dibs"></a>**DiBS: Differentiable Bayesian Structure Learning** · *[NeurIPS 2021](https://proceedings.neurips.cc/paper_files/paper/2021/hash/ca6ab34959489659f8c3776aaf1f8efd-Abstract.html)* · [Paper](https://arxiv.org/abs/2105.11839) · [Code](https://github.com/larslorch/dibs)<br>
  Lars Lorch, Jonas Rothfuss, Bernhard Schölkopf, Andreas Krause · ETH Zurich; Max Planck Institute for Intelligent Systems
- <a id="c09"></a>**Towards Causal Representation Learning** · *[Proceedings of the IEEE 2021](https://ieeexplore.ieee.org/document/9363924/)* · [Paper](https://arxiv.org/abs/2102.11107)<br>
  Bernhard Schölkopf et al. · Max Planck Institute for Intelligent Systems; ETH Zurich; Mila / Université de Montréal; +2 institutions

### 2020

- <a id="c14"></a>**Joint Causal Inference from Multiple Contexts** · *[JMLR 2020](https://jmlr.org/papers/v21/17-123.html)* · [Paper](https://jmlr.org/papers/v21/17-123.html) · [Code](https://github.com/caus-am/jci)<br>
  Joris M. Mooij, Sara Magliacane, Tom Claassen · University of Amsterdam; MIT-IBM Watson AI Lab / IBM Research; Radboud University

### 2018

- <a id="c06"></a>**DAGs with NO TEARS: Continuous Optimization for Structure Learning** · *[NeurIPS 2018](https://proceedings.neurips.cc/paper_files/paper/2018/hash/e347c51419ffb23ca3fd5050202f9c3d-Abstract.html)* · [Paper](https://arxiv.org/abs/1803.01422) · [Code](https://github.com/xunzheng/notears)<br>
  Xun Zheng, Bryon Aragam, Pradeep Ravikumar, Eric P. Xing · Carnegie Mellon University

### 2016

- <a id="c08"></a>**Causal inference using invariant prediction: identification and confidence intervals** · *[JRSS Series B 2016](https://academic.oup.com/jrsssb/article/78/5/947/7040653)* · [Paper](https://arxiv.org/abs/1501.01332) · [Code (R)](https://cran.r-project.org/package=InvariantCausalPrediction)<br>
  Jonas Peters, Peter Bühlmann, Nicolai Meinshausen · Max Planck Institute for Intelligent Systems; ETH Zurich

### 2014

- <a id="c07"></a>**Causal Discovery with Continuous Additive Noise Models** · *[JMLR 2014](https://jmlr.org/papers/v15/peters14a.html)* · [Paper](https://jmlr.org/papers/v15/peters14a.html)<br>
  Jonas Peters, Joris M. Mooij, Dominik Janzing, Bernhard Schölkopf · ETH Zurich; University of Amsterdam; Radboud University; +1 institutions

[↑ Contents](#contents)

<a id="sci_methods"></a>

## 🔬 Discovery Reasoning

*How should agents formulate and test hypotheses?*

### 2026

- <a id="paper-b536c63303d686a3"></a>**A Foundation Model to Measure and Predict Human Behaviour** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24830)* · [Paper](https://arxiv.org/abs/2611.24830) · [Code](https://github.com/ValueByte-AI/chiron) · [HF Model](https://huggingface.co/chiron-group/chiron) · [Dataset](https://huggingface.co/datasets/chiron-group/chiron-data)<br>
  Haoran Ye et al. · State Key Laboratory of General Artificial Intelligence, School of Intelligence Science and Technology, Peking University; Yuanpei College, Peking University; School of Psychological and Cognitive Sciences, Peking University
- <a id="paper-d842314cb11fda29"></a>**A Reinforcement Learning Method to Navigate SMEFT Operator Space** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21439)* · [Paper](https://arxiv.org/abs/2611.21439) · [Code](https://github.com/ReinforcePhysics/ReinforceSMEFT)<br>
  Jacky Kumar · Université de Montréal
- <a id="paper-b5f818fb59f79ea9"></a>**A Scale-Normalized Riemannian Descriptor Metric for Potential Energy Surface Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33914)* · [Paper](https://arxiv.org/abs/2612.33914) · [Code](https://github.com/HaoZeke/rgdesc_neb_repro) · [Code](https://github.com/OmniPotentRPC/rgdesc) · [Code](https://github.com/OmniPotentRPC/rgmin) · [Code](https://github.com/OmniPotentRPC/rgsaddle) · [Dataset](https://huggingface.co/datasets/rgoswami/rgdesc-neb-repro)<br>
  Rohit Goswami · TurtleTech ehf., Reykjavik, Iceland; Science Institute, University of Iceland, VR-III, 107 Reykjavik, Iceland; SURF B.V., Amsterdam, The Netherlands
- <a id="paper-a7e3230a06a349e0"></a>**A Utility-Based Framework for Multiple Testing: Validity, Optimality and Interpretability** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32077)* · [Paper](https://arxiv.org/abs/2612.32077)<br>
  Changlin He, Yuanhui Luo, Xinzhou Guo · The Hong Kong University of Science and Technology
- <a id="paper-c60e48589e8cacb5"></a>**ABRAgent: An Autonomous Battery Research Agent for Evidence-Grounded Design and Physics-Guided Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05305)* · [Paper](https://arxiv.org/abs/2612.05305)<br>
  Yingying Wu et al. · School of Artificial Intelligence, Jilin University
- <a id="paper-e679c240dd221310"></a>**Accept, Repair, or Restart: Step-Level Risk-Aware SLM-LLM Collaboration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07094)* · [Paper](https://arxiv.org/abs/2612.07094)<br>
  Hongyi Yang et al. · College of Electronic and Information Engineering, Shenzhen University, Shenzhen, China; Singapore Management University, Singapore
- <a id="paper-d1a2a20411bc27bf"></a>**Adaptive Experimental Design for Efficient Treatment Effect Estimation with Automatic Neyman Error Minimization and Covariate Balancing via Riesz Regression** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.50778)* · [Paper](https://arxiv.org/abs/2612.50778)<br>
  Masahiro Kato · The University of Tokyo
- <a id="paper-1de0f067801779be"></a>**Adaptive experiments with observational data: Efficient experimental design and asymptotic time-uniform inference for long-term treatment effects** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30595)* · [Paper](https://arxiv.org/abs/2611.30595)<br>
  Kentaro Kawato · Graduate School of Economics, The University of Tokyo
- <a id="paper-a8a9537f28fc425c"></a>**Agent-Agnostic Inference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30056)* · [Paper](https://arxiv.org/abs/2612.30056)<br>
  Luyuan Wang, Zhiqi Huang, Zijian Guo, Siyu Heng · New York University; Imperial College London; Zhejiang University
- <a id="paper-c4e824cf8ebe18c6"></a>**Agent-as-a-Verifier: From Scores to Evidence for General Verification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34132)* · [Paper](https://arxiv.org/abs/2611.34132) · [Code](https://github.com/sunyxedu/General-Verifier) · [Project](https://hemlix.me/General-Verifier/)<br>
  Yuxuan Sun et al. · Imperial College London; Microsoft Research
- <a id="paper-18414f3b751eaa6a"></a>**Agentic exploration of topological quantum matter** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.49146)* · [Paper](https://arxiv.org/abs/2612.49146) · [Code](https://github.com/TanTsiChen/autoTQFT)<br>
  Qicheng Tang et al. · Georgia Institute of Technology; Hunan University; National University of Singapore; +2 institutions
- <a id="paper-65e353b37a9ac406"></a>**Agentic Geometric Perception** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06322)* · [Paper](https://arxiv.org/abs/2612.06322)<br>
  Seokju Cho et al. · NVIDIA; University of Michigan, Ann Arbor; Purdue University; +1 institutions
- <a id="paper-dc6f0c55ed5292e7"></a>**Agentic High-Dimensional Bayesian Optimization with Hypothesis- and Evidence-Guided Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34281)* · [Paper](https://arxiv.org/abs/2609.34281)<br>
  Zhixuan Gao et al. · State Key Laboratory of Novel Software Technology, Nanjing University; School of Artificial Intelligence, Nanjing University
- <a id="paper-03e9239efd134393"></a>**Agentic Systems for Calibrating Cosmological Simulations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40685)* · [Paper](https://arxiv.org/abs/2610.40685) · [Code](https://github.com/chaipattira/SimulationCalibrator)<br>
  Chaipat Tirapongprasert, Matthew Ho · Columbia University; Institute for Advanced Study
- <a id="paper-ae8cc801eb6d9ebf"></a>**AI Scientist Discovered Robust Quantum Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21765)* · [Paper](https://arxiv.org/abs/2611.21765)<br>
  Jiahao Yan et al. · Washington University
- <a id="paper-b34e9d0c4929185b"></a>**AI-Driven Reproducibility and Analytical Robustness in Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23845)* · [Paper](https://arxiv.org/abs/2610.23845)<br>
  Shicheng Liu et al. · Stanford University; Databricks AI Research; University of Massachusetts Amherst
- <a id="paper-ac04a63abd9d451e"></a>**AirViewCars: Aerial Views for Active Fine-Grained Vehicle Recognition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05439)* · [Paper](https://arxiv.org/abs/2612.05439)<br>
  Lan Luo et al. · East China Normal University; University of California, Los Angeles; Fudan University; +1 institutions
- <a id="paper-e998d3a5dbcbbbaa"></a>**ALDER: Discovering the Laws of a World by Acting in It** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33728)* · [Paper](https://arxiv.org/abs/2609.33728)<br>
  Teng Cao, Yu Deng, Quentin Delfosse, Kristian Kersting · Technische Universität Darmstadt; Intrinsic; German Research Center for AI; +1 institutions
- <a id="paper-189881133115f4b9"></a>**Allocate, Don't Just Rank: Reducing Redundancy in Test-Time Search for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21499)* · [Paper](https://arxiv.org/abs/2612.21499)<br>
  Chunli Peng et al. · Texas A&M University
- <a id="paper-3adbe83b166358d8"></a>**Amortized Bayesian Experimental Design with In-Context Knowledge Conditioning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11512)* · [Paper](https://arxiv.org/abs/2611.11512) · [Code](https://github.com/DralnMatthew/IMBUE)<br>
  Zhanghu Zhao, Daolang Huang, Xinyi Wen, Samuel Kaski · ELLIS Institute Finland; Aalto University; University of Helsinki; +1 institutions
- <a id="paper-73fbbeb4dcd71be6"></a>**An AI scientist for autonomous quantum microscopy of magnetic minerals** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36672)* · [Paper](https://arxiv.org/abs/2611.36672)<br>
  Changyu Yao et al. · Washington University in St. Louis
- <a id="paper-07a412525b1ed019"></a>**Argument Strength at Scale: Bayesian Relevance vs. Conditional Probability in Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12407)* · [Paper](https://arxiv.org/abs/2612.12407) · [Code](https://github.com/carlomarxdk/argument-strength-at-scale)<br>
  Germans Savcisens, Branden Fitelson, Tina Eliassi-Rad · Khoury College of Computer Sciences, Northeastern University; Network Science Institute, Northeastern University; Department of Philosophy & Religion, Northeastern University; +1 institutions
- <a id="paper-871686981e0a00df"></a>**Ask, Don't Equip: Question-Driven Coding Agents for Deep Kernel Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03517)* · [Paper](https://arxiv.org/abs/2611.03517)<br>
  Gabriele Oliaro et al. · Snowflake AI Research; Carnegie Mellon University
- <a id="paper-626e43afa6718b12"></a>**Auditing Rank-Based Evaluation with Finite Reference Banks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21959)* · [Paper](https://arxiv.org/abs/2612.21959) · [Code](https://github.com/xiaofengShi/finiterank) · [Project](https://xiaofengshi.github.io/finiterank/)<br>
  Xiaofeng Shi, Qian Kou, Hua Zhou · Beijing Academy of Artificial Intelligence (BAAI)
- <a id="paper-20b4d715f7820d59"></a>**Auto-Research Agent on MSA Organization to Improve Protein-Protein Complex Structure Prediction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03183)* · [Paper](https://arxiv.org/abs/2611.03183) · [Project](https://sjtusaicaar.github.io/msa-pairing-agent/)<br>
  Zilu Zhang et al. · Beijing University of Posts and Telecommunications; School of Artificial Intelligence, Shanghai Jiao Tong University; Research Institute of Intelligent Complex Systems, Fudan University; +1 institutions
- <a id="paper-6bd00ac488d392a0"></a>**Bayesian Goal-Oriented Optimal Experimental Design for Reducing Uncertainty in Model Validation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47021)* · [Paper](https://arxiv.org/abs/2612.47021) · [Code](https://github.com/cfkawa/GO_OED_MV)<br>
  Codie Fiedler Kawaguchi, Caleb Dahlke, Eric Johnsen, Xun Huan · University of Michigan
- <a id="paper-2f8e74206b421afa"></a>**Bayesian Optimal Experimental Design for Time-zero determination** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03137)* · [Paper](https://arxiv.org/abs/2612.03137)<br>
  Samuel Klein et al. · SLAC National Accelerator Laboratory; Thomas Jefferson National Accelerator Facility; Old Dominion University
- <a id="paper-d66c8d011ed14fbb"></a>**Beyond Natural Language: An Agent-Native Language for Autonomous Science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.25421)* · [Paper](https://arxiv.org/abs/2609.25421) · [Code](https://github.com/ARA-Labs/Lara)<br>
  Yifeng He, Jiachen Liu · ARA Lab
- <a id="paper-37d9226a58897086"></a>**Beyond Terminal Objectives: Bayesian Experimental Design with Multistep Actions & Losses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11654)* · [Paper](https://arxiv.org/abs/2612.11654)<br>
  Tom Rossa, Sahel Iqbal, Tom Rainforth · University of Oxford
- <a id="paper-352122f0ee48718a"></a>**Blind Variation, Selective Retention: Improving Creative Idea Generation in AI Scientists** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12184)* · [Paper](https://arxiv.org/abs/2611.12184) · [Project](https://zou-group.github.io/BVSR/) · [Code](https://github.com/zou-group/BVSR)<br>
  Guowei Xu et al. · Stanford University
- <a id="paper-6ff4226eb72ddd9f"></a>**Brilliance: toward autonomous computational research in particle accelerator physics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15615)* · [Paper](https://arxiv.org/abs/2610.15615) · [Code](https://github.com/Jinyu95/Brilliance)<br>
  Jinyu Wan et al. · Institute of High Energy Physics, Chinese Academy of Sciences; University of Chinese Academy of Sciences; China Spallation Neutron Source
- <a id="paper-65223dd5a16509d1"></a>**CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17119)* · [Paper](https://arxiv.org/abs/2612.17119) · [Code](https://github.com/jiujiubuhejiu/CAFE)<br>
  Jiaojiao Han et al. · UC San Diego; Zhejiang University; University of Michigan; +2 institutions
- <a id="paper-123bf311553335a9"></a>**Calphad model optimization, uncertainty quantification, and experimental design from analytical Jansson derivatives** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.49566)* · [Paper](https://arxiv.org/abs/2612.49566)<br>
  Brandon Bocklund · Lawrence Livermore National Laboratory
- <a id="paper-db908200bbeb38c1"></a>**Can an Agent Trust Its Own Zoom? Cross-Magnification Provenance Verification for Whole-Slide Images** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29150)* · [Paper](https://arxiv.org/abs/2611.29150) · [Code](https://github.com/Yan2266336/PyraFault)<br>
  Yan Wang et al. · Yale University; University of Minnesota – Twin Cities; Monash University
- <a id="paper-2b64bd04e771fec8"></a>**Can We Stop the Backtest Yet? Anytime-Valid Promotion Tests for Adaptive Financial Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03384)* · [Paper](https://arxiv.org/abs/2611.03384)<br>
  Eric Benhamou et al. · Ai For Alpha; LAMSADE, Université Paris Dauphine–PSL
- <a id="paper-6f8e551328bc554b"></a>**ChemVD: Constructing Open-world Reaction Variable Spaces via Hierarchical Contrastive Alignment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12286)* · [Paper](https://arxiv.org/abs/2612.12286) · [Dataset](https://huggingface.co/datasets/AI4Chem/ChemVD-Train-Eval) · [HF Model](https://huggingface.co/AI4Chem/ChemVD-8B-Full)<br>
  Pengxiang Cai et al. · Shanghai Artificial Intelligence Laboratory; The Hong Kong University of Science and Technology (Guangzhou); Fudan University; +2 institutions
- <a id="paper-17432d7ed323d139"></a>**Code2World2Action: Code-Guided World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42338)* · [Paper](https://arxiv.org/abs/2612.42338) · [Project](https://bwr-hhh.github.io/Coding-WAM/) · [Code](https://github.com/BWR-hhh/Coding-WAM) · [HF Model](https://huggingface.co/ruirui4/Coding-WAM) · [Dataset](https://huggingface.co/datasets/ruirui4/Coding-WAM)<br>
  Wenrui Bao et al. · University of Central Florida; EPFL; Dream Labs
- <a id="paper-b25acff5a3837548"></a>**Compressing Lean Proofs into Faithful and Concise Human Mathematical Language: A Case Study on the Riemann Hypothesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13303)* · [Paper](https://arxiv.org/abs/2612.13303) · [Project](https://josephzz.github.io/Understanding-the-Riemann-Hypothesis-Proof/) · [Code](https://github.com/JosephZZ/Understanding-the-Riemann-Hypothesis-Proof)<br>
  Zhou Ziheng, Demetri Terzopoulos, Ying Nian Wu · University of California, Los Angeles
- <a id="paper-2e42f8ba46366a06"></a>**Concession Aversion: Why Skeptical Language Model Personas Reject True Claims** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25095)* · [Paper](https://arxiv.org/abs/2612.25095) · [Code](https://github.com/the-hugin/persona-truth-masking-bench)<br>
  Petr Shipitsin · Cohærence Research
- <a id="paper-6bd06ad754911e3f"></a>**Conditional Value-at-Risk Information Gain for Risk-Aware Bayesian Optimal Experimental Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.51162)* · [Paper](https://arxiv.org/abs/2612.51162) · [Project](https://github.com/ellenmeyer/CVaR_risk_aware_BOED)<br>
  Ellen Meyer, Caleb Dahlke, Xun Huan · University of Michigan
- <a id="paper-684cb6641ea22913"></a>**ConflictGuide: AutoResearch Improves When Competing Behaviors Are Made Visible** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39933)* · [Paper](https://arxiv.org/abs/2609.39933)<br>
  Binqian Xu, Qiran Zou, Xiangbo Shu, Dianbo Liu · National University of Singapore; Nanjing University of Science and Technology
- <a id="paper-cdf1eb5d440ecee1"></a>**Conformal Uncertainty Calibration for 3D Gaussian Splatting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15426)* · [Paper](https://arxiv.org/abs/2612.15426) · [Code](https://github.com/basakmelisocal/conformal-3dgs)<br>
  Melis Öcal et al. · UvA-Bosch Delta Lab; University of Amsterdam; Johns Hopkins University
- <a id="paper-de38c056aac37986"></a>**CONGA: Compiling Gaussian Fiber Geometry for Structured Bayesian Inference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20995)* · [Paper](https://arxiv.org/abs/2611.20995) · [Code](https://github.com/vicgalle/conga)<br>
  Víctor Gallego · Komorebi AI Technologies
- <a id="paper-ce1931d0c82b17af"></a>**Constrained Decoding: Harmful or Beneficial? Revisiting Its Impact on LLM Performance** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35328)* · [Paper](https://arxiv.org/abs/2610.35328)<br>
  Ngoc Trinh Hung Nguyen, Alonso Silva, Armen Aghasaryan, Mehwish Alam · T´el´ecom Paris, Institut Polytechnique de Paris; Nokia Bell Labs
- <a id="paper-d0f8ebef91a045e3"></a>**Contextualization of Third-Party Cloud Security Findings** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.08895)* · [Paper](https://arxiv.org/abs/2610.08895)<br>
  Leon Goldberg, Gal Engelberg · Sola Security
- <a id="paper-cea0e366d9e046c3"></a>**Contrastive Discovery: Open-Ended Scientific Discovery over Competing Explanations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14514)* · [Paper](https://arxiv.org/abs/2611.14514) · [Project](https://www.biojameskim.me/contrastive-discovery/)<br>
  Ziang Liu, James J. Kim, Yijia Dai, Jennifer J. Sun · Cornell University
- <a id="paper-6e79f649bc70f21f"></a>**CoRAgent: Evidence-Driven Transition-State Search and Mechanistic Inference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01886)* · [Paper](https://arxiv.org/abs/2612.01886) · [Code](https://github.com/iawnix/coragent)<br>
  Jihang Zhai et al. · East China Normal University; Anqing Normal University; New York University Shanghai
- <a id="paper-70aa2010d2df0136"></a>**Counterexample-driven autonomous research with application to excess radiated energy in a Z-pinch** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03721)* · [Paper](https://arxiv.org/abs/2611.03721) · [Code](https://github.com/tomzhu0225/simjecture) · [HF Model](https://huggingface.co/tomzhu0225/Conjecture-1-4B)<br>
  Bowen Zhu, Jian Wu · Xi’an Jiaotong University
- <a id="paper-e8558e860f15ac05"></a>**DAGLoop: Aligning Method Design with Experimental Feedback in Automated AI Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25089)* · [Paper](https://arxiv.org/abs/2610.25089) · [Code](https://github.com/deng34567/DAGLoop)<br>
  Dengyuxing Wang et al. · The Hong Kong University of Science and Technology; Hong Kong Baptist University; Hong Kong Generative AI Research & Development Center; +1 institutions
- <a id="paper-231b8791a78e3af1"></a>**DeepQuest: From Knowledge Gaps to Scientific Discovery in Alzheimer's Disease** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26343)* · [Paper](https://arxiv.org/abs/2611.26343) · [Code](https://anonymous.4open.science/r/DeepQuest-3066/)<br>
  Chunbo Jiang et al. · Hangzhou Dianzi University; Tsinghua University; Central South University
- <a id="paper-9cbad149856e8b48"></a>**Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Laboratory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27063)* · [Paper](https://arxiv.org/abs/2612.27063)<br>
  Jiajie Mei · Institute of Physics, University of Amsterdam
- <a id="paper-c8b4c6ec0a0c2f8e"></a>**Diffusion Language Models Change Speed Across Tasks and Languages** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25835)* · [Paper](https://arxiv.org/abs/2610.25835)<br>
  Mohsen Fayyaz et al. · University of California, Los Angeles; CIS, LMU Munich; Munich Center for Machine Learning
- <a id="paper-4b84570caa5c84fd"></a>**Discovering Efficient Formulas from Code World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47064)* · [Paper](https://arxiv.org/abs/2612.47064) · [Code](https://github.com/x66ccff/code-world-formulas)<br>
  Kai Ruan, Hao Sun · Renmin University of China
- <a id="paper-3545268c96046966"></a>**Distill, Debate, Discover: Grounding Multi-Agent Research Ideation in Graph-Distilled Insights** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33366)* · [Paper](https://arxiv.org/abs/2610.33366) · [Code](https://github.com/MichelleMa8/InsightAgents)<br>
  Qianran Ma et al. · University of Pennsylvania
- <a id="paper-bb783546324d00f2"></a>**EGAL: Evidence-Grounded Multi-Agent Adversarial Learning at Inference Time for Research Ideation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03867)* · [Paper](https://arxiv.org/abs/2612.03867) · [Project](https://alvi-uiu.github.io/EGAL/) · [Code](https://github.com/alvi-uiu/EGAL) · [Dataset](https://huggingface.co/datasets/alvi77/EGAL-Benchmark-1000)<br>
  Riasad Alvi, Md. Ahashan Habib, Md. Faiyaz Abdullah Sayeedi · United International University; BRAC University
- <a id="paper-1781d28c12338cb7"></a>**Energy-Based Reasoners: Your Recurrent Reasoner Should Be an Energy-Based Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08977)* · [Paper](https://arxiv.org/abs/2611.08977) · [Code](https://github.com/wwillchen/ebr) · [Project](https://energy-based-reasoners.github.io)<br>
  William Xingxu Chen et al. · Duke University; UIUC; Harvard University
- <a id="paper-65e1b24b684787e4"></a>**EPOCH: Reliable Discovery through Evidence-Governed Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.06986)* · [Paper](https://arxiv.org/abs/2610.06986)<br>
  Binjie Guo, Aisheng Mo, Ruitong Li, Xinle Deng · Zhejiang University; The University of Hong Kong
- <a id="paper-d940c8c31187f5bf"></a>**Evidence-First Agentic Verification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17724)* · [Paper](https://arxiv.org/abs/2610.17724) · [Code](https://github.com/rsanayei/Sauron)<br>
  Reza Sanayei et al. · Scale AI; University of Arizona
- <a id="paper-0296b119a9373b37"></a>**Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06456)* · [Paper](https://arxiv.org/abs/2612.06456)<br>
  Afshin Sadeghi, Sebastian Schmidt, Sujan Sai Gannamaneni, Michael Mock · AI Assurance and Assessments (AAA), Fraunhofer IAIS; University of Bonn
- <a id="paper-f82dd4e2910e02e6"></a>**EVis+: Literature-Grounded Visual Analytics for Hypothesis-Driven Geoscientific Data Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29231)* · [Paper](https://arxiv.org/abs/2611.29231)<br>
  Zhaocong Yang et al. · University of North Carolina at Charlotte; Kent State University; The Open University of Israel; +1 institutions
- <a id="paper-464513b217ca4814"></a>**Exact Evaluation and Optimization of the G-Criterion for Categorical Experimental Design: An Integer Programming Approach** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02634)* · [Paper](https://arxiv.org/abs/2612.02634)<br>
  Pouya Ahadi, Kamran Paynabar · H. Milton Stewart School of Industrial and Systems Engineering, Georgia Institute of Technology
- <a id="paper-4be86010ca166aa2"></a>**Experimental Experience Modeling for Autonomous Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39392)* · [Paper](https://arxiv.org/abs/2609.39392)<br>
  Wenda Wei et al. · State Key Laboratory of AI Safety; Institute of Computing Technology, Chinese Academy of Sciences; University of Chinese Academy of Sciences; +1 institutions
- <a id="paper-b491323f08b86575"></a>**Failure Recovery via Belief Updates and World Modeling for Long-Horizon Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18082)* · [Paper](https://arxiv.org/abs/2610.18082)<br>
  Xiyang Wu et al. · University of Maryland; Google; MBZUAI
- <a id="paper-52ab65ff753ba8af"></a>**FIDE: Fiber-Informed Differentiable Experimental Design for Reference-Relative Law Dynamics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40009)* · [Paper](https://arxiv.org/abs/2610.40009)<br>
  Pietro Zanotta, J´an Drgoˇna · Johns Hopkins University
- <a id="paper-8e12046e289b65b0"></a>**Finding scientific opportunities for artificial intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.23625)* · [Paper](https://arxiv.org/abs/2612.23625) · [Code](https://github.com/Jeryi-Sun/ai-science-navigator)<br>
  Zhongxiang Sun et al. · Renmin University of China; Nanyang Technological University; Stanford University; +2 institutions
- <a id="paper-18c55b7cddce3ed1"></a>**First-to-Repeat Sampling (F2R): Adaptive Majority Voting at a Fraction of the Cost** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08857)* · [Paper](https://arxiv.org/abs/2612.08857) · [Code](https://github.com/Bar-A-94/F2R)<br>
  Bar Alon, Din Alon, Lior Wolf · Blavatnik School of Computer Science, Tel Aviv University; Department of Electrical and Computer Engineering, Technion
- <a id="paper-e8075f330b7fbeea"></a>**Force-guided flow matching unlocks transition-state kinetics for heterogeneous catalyst discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.48191)* · [Paper](https://arxiv.org/abs/2612.48191) · [Code](https://github.com/littlepeachs/CatPass) · [Dataset](https://huggingface.co/littlepeachs/CatPass)<br>
  Wentao Li et al. · Beijing Key Laboratory of Artificial Intelligence for Advanced Chemical Engineering Materials, State Key Laboratory of Chemical Engineering and Low-Carbon Technology, Department of Chemical Engineering, Tsinghua University
- <a id="paper-ad572de19852fcfc"></a>**ForenEvolve: Hypothesis-Driven Program Evolution for AI-Generated Image Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47029)* · [Paper](https://arxiv.org/abs/2612.47029) · [Project](https://joeleelyf.github.io/ForenEvolve/)<br>
  Yifei Li et al. · Tsinghua University; Beijing Tsinghua Institute for Frontier Interdisciplinary Innovation
- <a id="paper-50dc4089b84b69c1"></a>**Formally Verified Autoresearch for Analyzing the Expressivity of Multi-Head Attention** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25341)* · [Paper](https://arxiv.org/abs/2610.25341) · [Code](https://github.com/VerifiedMechanisms/automlr)<br>
  Karthik Viswanathan, Plamen Dimitrov, Stefano Rocca, Sarayu Sirikonda · Verified Mechanisms; MATS Research; University of California, Berkeley
- <a id="paper-1d8d07f5fb45591e"></a>**From Tool State to Scientific Action: Auditing Decision Provenance in Biomedical Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01527)* · [Paper](https://arxiv.org/abs/2611.01527)<br>
  Xingyu Yi, Xinya Zhang, Yunshen Zhou, Haoyu Bao · INTOSYN AI Labs; Columbia University; Microsoft
- <a id="paper-90ebbe3f552ddd4a"></a>**Generative Verification of Evolving Code States for Early Feedback and RL Rewards** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29253)* · [Paper](https://arxiv.org/abs/2612.29253) · [Code](https://github.com/mazihan880/CodeVerifier) · [HF Model](https://huggingface.co/mazihan880/CodeVerifier)<br>
  Zihan Ma et al. · Xi’an Jiaotong University; Nanyang Technolog-
ical University; University of Macau; +1 institutions
- <a id="paper-d7a198189fa87832"></a>**Glyph: An Interpretability Engine for AI-Driven Scientific Discovery in Clinical Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08922)* · [Paper](https://arxiv.org/abs/2611.08922) · [Code](https://github.com/StanfordMIMI/Glyph) · [Code](https://github.com/StanfordMIMI/Glyph-research) · [Project](https://stanfordmimi.github.io/Glyph-research/) · [Dataset](https://huggingface.co/datasets/RobbieHolland/Glyph-research) · [HF Model](https://huggingface.co/RobbieHolland/Glyph-research)<br>
  Robbie Holland et al. · Stanford Center for Artiﬁcial Intelligence in Medicine and Imaging, Stanford University, CA, USA; Department of Radiology, Stanford University, Stanford, CA, USA; Department of Radiology, Mayo Clinic, Phoenix, Arizona, USA; +6 institutions
- <a id="paper-db66212138124791"></a>**Ground, Iterate, Trace: Decomposing AI Research Ideation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24887)* · [Paper](https://arxiv.org/abs/2611.24887)<br>
  Samson Yu et al. · National University of Singapore; Meta Superintelligence Labs
- <a id="paper-b03bec1e1c93d10e"></a>**Guiding ML Research Agents through Effect Prediction and Observation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30312)* · [Paper](https://arxiv.org/abs/2612.30312)<br>
  Han Guo, Peijia Qin, Ruiyi Zhang, Pengtao Xie · UC San Diego
- <a id="paper-74d382cf780e1dfd"></a>**How AI Agents Discover Scientific Equations: From Hydrotope Rediscovery to New Water-Wave Amplitudes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.00435)* · [Paper](https://arxiv.org/abs/2610.00435) · [Code](https://github.com/ZihanZhou26/hydrotope_benchmark)<br>
  Zihan Zhou, Digvijay Wadekar, Matias Zaldarriaga · Princeton University; University of Texas at Austin; Institute for Advanced Study
- <a id="paper-926e3cb85fc9f6c7"></a>**How Does Generative AI Improve Scientific Research Design? Mechanisms of Human-AI Collaboration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.23752)* · [Paper](https://arxiv.org/abs/2612.23752)<br>
  Lijie Zhou et al. · Nanjing University
- <a id="paper-454e9ae4843b4701"></a>**In Situ Training of Optical Neural Networks by Coding Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23875)* · [Paper](https://arxiv.org/abs/2611.23875) · [Project](https://ioguz.github.io/optics-as-code/)<br>
  Ilker Oguz et al. · Stanford University; Ecole polytechnique fédérale de Lausanne
- <a id="paper-1f223adc2e100034"></a>**Insights from Autoresearch for Solar Panel Segmentation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.10491)* · [Paper](https://arxiv.org/abs/2610.10491) · [Code](https://github.com/VU-AIML/automl4eo-autoresearch-segmentation)<br>
  Justinas Lekavičius, Kürşat Kömürcü, Valentas Gružauskas, Linas Petkevičius · Vilnius University, Institute of Computer Science, Artificial Intelligence Methods Lab; IRISA, Université Bretagne Sud; European Commission Joint Research Centre
- <a id="paper-72f02c1955899e4b"></a>**Is AI Interpretability Out of Control? Mapping and Auditing Methodological Risks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10031)* · [Paper](https://arxiv.org/abs/2612.10031) · [Code](https://github.com/darpanaswal/ControlFreak) · [Project](https://darpanaswal.github.io/projects/controlfreak/)<br>
  Darpan Aswal et al. · Université Grenoble Alpes; CNRS; Grenoble INP; +2 institutions
- <a id="paper-892f3051f980319f"></a>**Knowledge Manifold Optimization for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25662)* · [Paper](https://arxiv.org/abs/2610.25662)<br>
  Shigeru Obayashi, Yoshiaki Kawagoe, Kazuhiko Komatsu, Tomonaga Okabe · Institute of Fluid Science, Tohoku University; Department of Aerospace Engineering, Tohoku University; Research Center for Green X-Tech, Tohoku University; +1 institutions
- <a id="paper-4a6516dfb228bcec"></a>**Language to Co-Design (L2D): Towards Self Evolving Robots** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06259)* · [Paper](https://arxiv.org/abs/2612.06259) · [Project](https://an-axolotl.github.io/Language-Co-Design/)<br>
  Kehlani Fay, Michael Tolley, Sha Yi, Xiaolong Wang · University of California, San Diego
- <a id="paper-40d75c41f1dbab00"></a>**LEAP: Lean as Policy for Verifiable Robot Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36564)* · [Paper](https://arxiv.org/abs/2611.36564) · [Project](https://lean-as-policy.github.io/) · [Code](https://github.com/WeichenFan/LEAP)<br>
  Weichen Fan et al. · S-Lab, Nanyang Technological University
- <a id="paper-5087ef5a50838a79"></a>**Learning Decomposed Visibility for Efficient Active Exploration of Cluttered Scenes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36923)* · [Paper](https://arxiv.org/abs/2611.36923) · [Project](https://lee-su-yun.github.io/DiVE/)<br>
  Suyun Lee et al. · Seoul National University
- <a id="paper-2206bc5b78aca3f2"></a>**Linking Dynamical Time Scales and Experimental Design to Parameter Identifiability from Time-Series Observations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23526)* · [Paper](https://arxiv.org/abs/2611.23526) · [Code](https://github.com/Sshamekh/posterior-from-trajectories)<br>
  Sara Shamekh, Viviana Acquaviva · Courant Institute School of Mathematics, Computing, and Data Science, New York University; CUNY New York City College of Technology; Lamont-Doherty Earth Observatory, Columbia University
- <a id="paper-bf706b858234e243"></a>**LLM sequential decision making under uncertainty in biochemical domains** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33061)* · [Paper](https://arxiv.org/abs/2609.33061)<br>
  Mattias Akke et al. · Lund University; Stanford; MIT
- <a id="paper-ce6ca28e99a1250e"></a>**LLM-IDEA: Identifiability-Driven Experimental Agent for Autonomous Discovery of Mechanistic World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11253)* · [Paper](https://arxiv.org/abs/2610.11253) · [Code](https://github.com/Suraskey/llm-idea)<br>
  Surya Shetty, Ulisses Braga-Neto · Texas A&M University; Polara Labs Inc.
- <a id="paper-dd39f6104750943c"></a>**LLM2Cert: LLM Synthesis of Certificates with SMT/Lean Verification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30524)* · [Paper](https://arxiv.org/abs/2610.30524) · [Code](https://github.com/FormalCert-AI/llm2cert) · [Project](https://formalcert-ai.github.io/llm2cert/) · [Dataset](https://github.com/FormalCert-AI/llm2cert/tree/main/data)<br>
  Zhipeng Cao et al. · Institute of Software, Chinese Academy of Sciences (CAS); School of Advanced Interdisciplinary Sciences, University of Chinese Academy of Sciences; Language Technologies Institute, School of Computer Science, Carnegie Mellon University; +5 institutions
- <a id="paper-0a600555510da710"></a>**Looping Can Improve LLM Self-Assessment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36998)* · [Paper](https://arxiv.org/abs/2612.36998) · [Code](https://github.com/ShiyuNee/LoopConf)<br>
  Shiyu Ni et al. · State Key Laboratory of AI Safety; Institute of Computing Technology, Chinese Academy of Sciences; University of Chinese Academy of Sciences
- <a id="paper-47c80c1f28c77d82"></a>**LUCID: Statistically Grounded Self-Correction for LLM Reasoning Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31595)* · [Paper](https://arxiv.org/abs/2611.31595)<br>
  Satiyabooshan Murugaboopathy, Adel Daoud, Connor T. Jerzak · AI and Global Development Lab; Institute for Analytical Sociology, Linköping University, Linköping, Sweden; NLP@DSAI, Chalmers University of Technology, Gothenburg, Sweden; +1 institutions
- <a id="paper-bde39b2683db37c8"></a>**MD-BED: Coordinating Multiple Designers in Bayesian Experimental Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37272)* · [Paper](https://arxiv.org/abs/2611.37272)<br>
  Marcel Hedman · University of Oxford
- <a id="paper-a69e794da1fcd20e"></a>**Measuring Mechanistic Uncertainty in Large Language Models via Causal Robustness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22636)* · [Paper](https://arxiv.org/abs/2610.22636)<br>
  Aneesh Komanduri, Majid Afshar, Timothy A. Miller, Yanjun Gao · University of Colorado Anschutz Medical Campus; University of Wisconsin-Madison; Harvard Medical School; +1 institutions
- <a id="paper-8ab14b477ef27d46"></a>**Mechanistic Critics for Sample-Efficient NPU Design-Space Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24733)* · [Paper](https://arxiv.org/abs/2611.24733) · [Code](https://github.com/bruno686/CriticNPU)<br>
  Yicheng He et al. · University of Illinois Urbana-Champaign
- <a id="paper-28313e64017c36f0"></a>**MERID: Multimodal Exploration via Recursive Self-Improvement Agents for Major Depression Analysis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36235)* · [Paper](https://arxiv.org/abs/2609.36235) · [Code](https://github.com/DiscoAILab/MERID)<br>
  Lei Liu et al. · Yale University; Zhejiang University; Northwestern University; +3 institutions
- <a id="paper-7a00bac28446327b"></a>**MESH: Co-Evolving Beliefs and Solutions for Recursively Self-Improving Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00733)* · [Paper](https://arxiv.org/abs/2612.00733)<br>
  Sizhe Tang, Tian Lan · George Washington University
- <a id="paper-38b0b95969fe82f6"></a>**Mixed Signals: Weight-Space Programming for EEG and ECG** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13758)* · [Paper](https://arxiv.org/abs/2611.13758) · [Project](https://daravaram.github.io/BioWSP)<br>
  Dara Varam, Taraneh Aminosharieh Najafi, David Atienza · Embedded Systems Laboratory (ESL), École Polytechnique Fédérale de Lausanne (EPFL), Switzerland
- <a id="paper-81a2e2184fd534d5"></a>**MolLean: A Process-Verifiable Language for Chemical Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20459)* · [Paper](https://arxiv.org/abs/2610.20459) · [Project](https://github.com/phenixace/Open-MolLean)<br>
  Jiatong Li, Yatao Bian · National University of Singapore
- <a id="paper-0b0ccb120eb20f9a"></a>**Multi-Agent AI Design of a Nanowatt Biomedical Low-Pass Filter from Topology to Layout** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28677)* · [Paper](https://arxiv.org/abs/2610.28677) · [Code](https://github.com/MacAnalog/spicexplorer-release)<br>
  Danial Noori Zadeh, Devanshu Prasad, Mohamed B. Elamien · Department of Electrical and Computer Engineering, McMaster University
- <a id="paper-c70675c50ebe2aee"></a>**MultiEcho: An Experimental Science of Learned Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33347)* · [Paper](https://arxiv.org/abs/2609.33347)<br>
  Meng Zhu, Airui Zhang · SHIHAO XINRUI Group
- <a id="paper-456c7c8f7dcbfa06"></a>**Null Controls Are Necessary but Not Sufficient: Evaluating Acceptance Guards for Scientific Discovery and Interpretability** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22445)* · [Paper](https://arxiv.org/abs/2610.22445) · [Project](https://real-project-aether.github.io/project-aether/)<br>
  Tianyu Wu · Project Aether
- <a id="paper-0cdad1a84973d516"></a>**Open-Ended Autonomous Model Research for Recommendation Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16576)* · [Paper](https://arxiv.org/abs/2612.16576)<br>
  Ziqi Chen, Mohamed Hammad · Google
- <a id="paper-c0e89760c2e30631"></a>**Open-ended Scientific Discovery with Possibilistic Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11289)* · [Paper](https://arxiv.org/abs/2610.11289)<br>
  Anita Yang et al. · Lattice Lab, Toyota Motor Corporation, Japan; Department of Computer Science, University of Tokyo, Japan; EPIC Lab, College of Computing & Data Science, Nanyang Technological University, Singapore; +2 institutions
- <a id="paper-92ab2c7e9d9bec0a"></a>**Operator Language Model: a world model of PDEs with the precision of numerical solvers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22806)* · [Paper](https://arxiv.org/abs/2612.22806)<br>
  Juan Diego Toscano, Qile Jiang, George Em Karniadakis · Division of Applied Mathematics, Brown University
- <a id="paper-f1deaae764e7cd43"></a>**Optimal experimental design of a sensor path through a graph** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38063)* · [Paper](https://arxiv.org/abs/2612.38063)<br>
  Marco Mangano et al. · Argonne National Laboratory; The Ohio State University; TU Dortmund
- <a id="paper-1be99c75669dc696"></a>**PACE: Research Proving Agent for Adaptive Conjecture Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33690)* · [Paper](https://arxiv.org/abs/2610.33690)<br>
  Shu Miao et al. · Peking University; Nankai University; Fudan University
- <a id="paper-6fbabe1c5fcb0a42"></a>**Physics-Guided Crystal Structure Elucidation from Powder X-Ray Diffraction with Universal Machine-Learning Interatomic Potentials** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23760)* · [Paper](https://arxiv.org/abs/2611.23760) · [Code](https://github.com/yslim1/XCAPE)<br>
  Yunsung Lim, Seungwoo Hwang, Seungwu Han · Seoul National University; Korea Institute of Advanced Study
- <a id="paper-eed98dadcc46766f"></a>**Policy-Constrained Causal Repair for Tool-Using Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00565)* · [Paper](https://arxiv.org/abs/2612.00565) · [Code](https://github.com/vicky157/causal-repair)<br>
  Vikash Singh et al. · Case Western Reserve University; Amazon Web Services
- <a id="paper-e943a5c4fbfc9794"></a>**Pre-registered tests of solid-state-physics-inspired LLM compression: a cluster-level negative result at small-language-model scale** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34292)* · [Paper](https://arxiv.org/abs/2609.34292)<br>
  Jun-qiang Lu · Department of Physics, University of Puerto Rico
- <a id="paper-20a3bacb4d339fde"></a>**PremiseCheck: Efficient Fact-Checking of Human and AI Peer Reviews** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21046)* · [Paper](https://arxiv.org/abs/2610.21046) · [Code](https://github.com/OpenLAIR/PremiseCheck) · [Dataset](https://huggingface.co/datasets/songdj/ReviewFact) · [Project](https://openlair.github.io/premisecheck/)<br>
  Dingjie Song et al. · Lehigh University; University of British Columbia; Vector Institute
- <a id="paper-d8ca89c0a96c3e80"></a>**Principia: Test-Time Hypotheses to Principle Construction for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32195)* · [Paper](https://arxiv.org/abs/2610.32195) · [Code](https://github.com/DongkiKim95/Principia)<br>
  Dongki Kim et al. · KAIST; DeepAuto.ai
- <a id="paper-0874437a4db276cc"></a>**Proof or Hack? Hacks are Contagious, Intelligence is Less So** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15466)* · [Paper](https://arxiv.org/abs/2612.15466)<br>
  Hongzhou Lin, Mikhail Belkin · Amazon; UC San Diego
- <a id="paper-e11cec3947261ce7"></a>**ProTEUS: A mutation-resolved world model for closed-loop protein evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13348)* · [Paper](https://arxiv.org/abs/2611.13348) · [Code](https://github.com/yikunpku/ProTEUS) · [HF Model](https://huggingface.co/yikuuun/proteus)<br>
  Yikun Zhang et al. · Foundry Bioscience Inc.; Massachusetts Institute of Technology; Stanford University School of Medicine; +4 institutions
- <a id="paper-54ef79725ec63eec"></a>**QEDCheck: Dual Z3 and Lean 4 Cross-Artifact Verification for Autonomous AI Science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38572)* · [Paper](https://arxiv.org/abs/2612.38572) · [Code](https://github.com/qedcheck/qedcheck)<br>
  Yifeng Qin · SignalPass
- <a id="paper-cb3de07e53819ff7"></a>**Quantum Negativity Is Monogamous** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40361)* · [Paper](https://arxiv.org/abs/2611.40361)<br>
  Liuke Lyu · Department of Physics, University of Toronto
- <a id="paper-5c98d998a73f75cf"></a>**Reading and Writing: Testing Natural Language as a Causal Channel for Refusal** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08720)* · [Paper](https://arxiv.org/abs/2612.08720)<br>
  Ruqiya Bin Safi · Independent Researcher
- <a id="paper-8ef5ee39c439c4d3"></a>**Recursively Self-Improving LLM Agents with Causality-Driven Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39123)* · [Paper](https://arxiv.org/abs/2611.39123)<br>
  Langzhou He et al. · University of Illinois Chicago; Broad Institute of MIT and Harvard; University of Southern California; +1 institutions
- <a id="paper-a301d46655a4185a"></a>**Regret, Regularization, and Inference: A Three-Dimensional Trade-off in Online Experimental Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14199)* · [Paper](https://arxiv.org/abs/2612.14199)<br>
  Zichen Wang, Zhiheng Zhang · University of Illinois Urbana-Champaign; Shanghai University of Finance and Economics
- <a id="paper-8d803aef97d09d93"></a>**Rethinking Active Perception with Passive VLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03306)* · [Paper](https://arxiv.org/abs/2612.03306) · [Project](https://leesangoh.github.io/rethinking-active-perception/) · [Code](https://github.com/Leesangoh/rethinking-active-perception-code)<br>
  Sangoh Lee, Sangwoo Mo, Wook-Shin Han · POSTECH, GSAI; POSTECH, IME
- <a id="paper-3f5ff0f0f2d712fe"></a>**Reward Engine: Reward-Centric Self-Evolution for Open-Ended Tool Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22915)* · [Paper](https://arxiv.org/abs/2610.22915)<br>
  Litong Feng et al. · Huawei openJiuwen Team; Department of Statistics and Data Science, The Chinese University of Hong Kong (CUHK)
- <a id="paper-fa6c10ecd06c3bd1"></a>**RHOPE: LLM-Augmented Adaptive Experimental Design with Complex Contextual Information** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33767)* · [Paper](https://arxiv.org/abs/2611.33767)<br>
  Bowen Shi, Bo Li · Tsinghua University
- <a id="paper-26a9b6ac8de2e2f0"></a>**RoboRecast: Intent-Preserving Demonstration Augmentation via Diagnosis-Driven Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32622)* · [Paper](https://arxiv.org/abs/2611.32622) · [Project](https://zju3dv.github.io/RoboRecast/) · [Code](https://github.com/zju3dv/RoboRecast)<br>
  Yushi Long et al. · Zhejiang University; Shenzhen University; China Telecom
- <a id="paper-ebd0e5afd93c83c4"></a>**Robust Experimental Design Should Target Actions, Not Uncertainty** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11038)* · [Paper](https://arxiv.org/abs/2612.11038)<br>
  Gavin Kerrigan, Zhuoyue Huang, Tom Rainforth · University of Oxford
- <a id="paper-0b7f8ce49e86db5b"></a>**Robust Explanatory Analysis for Structured Optimization Networks (REASON) in Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19378)* · [Paper](https://arxiv.org/abs/2610.19378)<br>
  Vahid Jebraeeli, Hamid Krim, Keisuke Fujii · North Carolina State University; Nagoya University
- <a id="paper-aba53195d3f95f0d"></a>**Robust Monitoring of Changes in Sequential Bayesian Experimental Design with E-Values** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14449)* · [Paper](https://arxiv.org/abs/2612.14449)<br>
  Nicola Branchini, Sara Pérez-Vieites · University of Warwick; University of Helsinki
- <a id="paper-0deb0ab403be3bb5"></a>**Scientific Discovery under Validation Congestion via Multi-Fidelity Pairwise Rankings** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.01827)* · [Paper](https://arxiv.org/abs/2610.01827)<br>
  Kevin Tirta Wijaya et al. · University of Bonn; Fraunhofer SCAI; Massachusetts Institute of Technology
- <a id="paper-882d27b0c2e4710a"></a>**SCOUT: Task-Driven Robotic Ultrasound Scanning for Anatomical Target Localization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25719)* · [Paper](https://arxiv.org/abs/2612.25719) · [Code](https://github.com/AIGeeksGroup/SurgKit) · [Project](https://aigeeksgroup.github.io/SurgKit/SCOUT/index.html)<br>
  Guohao Huo, Zeyu Zhang, Jia Li, Hao Tang · HKUST(GZ); School of Computer Science, Peking University; Xuanwu Hospital of Capital Medical University
- <a id="multiple-hypotheses"></a>**Searching for What Matters: Open-Ended Discovery of Multiple Hypotheses with Agentic Data Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17874)* · [Paper](https://arxiv.org/abs/2610.17874)<br>
  Sanchit Kabra et al. · Virginia Tech; Amazon
- <a id="paper-77162fa88f5f74b1"></a>**Seeing Right, Writing Wrong: Where Short Chain-of-Thought Breaks Spatial VQA** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28665)* · [Paper](https://arxiv.org/abs/2611.28665) · [Project](https://ming-zch.github.io/seeing-right-writing-wrong/) · [Code](https://github.com/MING-ZCH/seeing-right-writing-wrong)<br>
  Chenhao Zhang · Huazhong University of Science and Technology
- <a id="paper-c89da1a6cfaf5632"></a>**Self-Evolving Multi-Agent Symbolic Discovery for Financial Fundamental Analysis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.32746)* · [Paper](https://arxiv.org/abs/2609.32746)<br>
  Kelvin J.L. Koa et al. · National University of Singapore; Asian Institute of Digital Finance; KTH Royal Institute of Technology; +1 institutions
- <a id="paper-d4600f6480347153"></a>**Self-verifiable LLM-driven science and why it needs human researchers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26754)* · [Paper](https://arxiv.org/abs/2611.26754) · [Code](https://github.com/TheorChemGroup/Self-verifiable_CyberScientist) · [Project](https://theorchemgroup.github.io/Self-verifiable_CyberScientist/traces/)<br>
  Michael G. Medvedev, Nikolai V. Krivoshchapov, Stepan N. Ostarkov · N.D. Zelinsky Institute of Organic Chemistry of Russian Academy of Sciences
- <a id="paper-5d57bed29d25be73"></a>**Sequential Admission and Predictive Participation of Symbolic Rules in Self-Evolving Agents under Delayed Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26143)* · [Paper](https://arxiv.org/abs/2612.26143)<br>
  Weiran Zhao, Ting Gao · Center for Mathematical Sciences, Huazhong University of Science and Technology
- <a id="paper-6348ed96b2460c7b"></a>**Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03471)* · [Paper](https://arxiv.org/abs/2612.03471)<br>
  Xin Li et al. · Nanyang Technological University; National University of Singapore
- <a id="paper-afdbb707d7a14074"></a>**Small but Mighty: Test Suites as Improvement Signals for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15964)* · [Paper](https://arxiv.org/abs/2610.15964) · [Code](https://github.com/ccsnow127/TeSearch)<br>
  Yutong Cheng et al. · Virginia Tech; NEC Laboratories America
- <a id="paper-b1166aa2ab08e7c3"></a>**So Many Ways to Multiply 3times3 Matrices: A Large Dataset of Rank-23 Schemes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31155)* · [Paper](https://arxiv.org/abs/2611.31155) · [Dataset](https://github.com/dronperminov/rank23_3x3_dataset) · [Code](https://github.com/dronperminov/FastMatrixMultiplication) · [Code](https://github.com/dronperminov/ternary_flip_graph) · [Code](https://github.com/dronperminov/numerical-fast-matmul)<br>
  Andrew Perminov · Research Center for TAI; Institute for System Programming
- <a id="paper-2a21b1adc97b62ab"></a>**Stable but Hidden: Identifiability and Experimental Design under Missing Compositional Support** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30070)* · [Paper](https://arxiv.org/abs/2611.30070)<br>
  Harry Sevi, Joonatan E. M. Laulainen · Altrove
- <a id="paper-d76f183a671bea4f"></a>**Steering Automated Scientific Discovery via Audited Epistemic Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25214)* · [Paper](https://arxiv.org/abs/2611.25214)<br>
  Fangxu Yu et al. · University of Maryland, College Park; University of Illi-
nois at Urbana–Champaign; Mohamed bin Zayed University of Artificial Intelligence
- <a id="paper-d5a1b1084ce1c261"></a>**TagBO: LLM-Driven Task-Aware Graph Bayesian Optimization for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14626)* · [Paper](https://arxiv.org/abs/2610.14626)<br>
  Xinzhe Yuan et al. · Shanghai Artificial Intelligence Laboratory; Harbin Institute of Technology; Fudan University; +4 institutions
- <a id="paper-a6aaa775dd61af10"></a>**Test-Time Scaling for Diffusion Language Models with Frequency-Aware Remasking** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10486)* · [Paper](https://arxiv.org/abs/2611.10486)<br>
  Bowen Zuo, Yue Yu, Dongruo Zhou, Yinglun Zhu · University of California, Riverside; Indiana University
- <a id="paper-a8243d03ddfe5423"></a>**TestBED: An Open-Source Toolkit for Bayesian Experimental Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06633)* · [Paper](https://arxiv.org/abs/2611.06633) · [Code](https://github.com/testbed-benchmark/testbed)<br>
  Gavin Kerrigan, Marcel Hedman, Sahel Iqbal, Tom Rainforth · Department of Statistics, University of Oxford
- <a id="paper-d755ea6fca2b2aa7"></a>**Thanks for Failing: Better Test-Time Search from Wrong Attempts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21487)* · [Paper](https://arxiv.org/abs/2612.21487) · [Code](https://github.com/facebookresearch/FLEx) · [Project](https://zwcolin.github.io/flex)<br>
  Zirui Wang et al. · Meta Superintelligence Labs; UC Berkeley; UCLA; +2 institutions
- <a id="paper-517c2be4d3190220"></a>**The Athlete as a Scientist of One: Agentic Bayesian Experimental Design for Individualized Physiology from Consumer Wearables** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40370)* · [Paper](https://arxiv.org/abs/2610.40370) · [Code](https://github.com/Bmoradi93/epicoach-agent)<br>
  Behnam Moradi · Software Department, KavAI
- <a id="paper-0cdf91d6632d3bed"></a>**The Between-Round Decision in Autonomous Research: An LLM Controller That Reads the Whole Trajectory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22661)* · [Paper](https://arxiv.org/abs/2611.22661) · [Code](https://github.com/learninginvision/BRED)<br>
  Caoxin Wang, Shengkai Gan, Xiang Hu, Lili Pan · University of Electronic Science and Technology of China; Zhejiang University
- <a id="paper-c511d07ac0e539b9"></a>**The Economic and Financial Foundational Ontology: From Economic Claims to Warranted Conclusions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39004)* · [Paper](https://arxiv.org/abs/2612.39004) · [Code](https://github.com/hichamelkaissi/effo/releases/tag/v1.1.0)<br>
  HICHAM EL KAISSI · University of Kent
- <a id="paper-2856c085c7b8b8d0"></a>**The novelty exposed: ablation, reproducibility and transparency in 40 technical reports of open-weight large language models (LLMs)** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20003)* · [Paper](https://arxiv.org/abs/2611.20003)<br>
  Bahaeddin Türkoğlu · Ankara University
- <a id="paper-fc561366fae26654"></a>**The Return of Classical Operators: Medical Image Segmentation in the LLM Era** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.50249)* · [Paper](https://arxiv.org/abs/2612.50249)<br>
  Qing Xu, Zhen Chen · The Hong Kong Polytechnic University
- <a id="paper-4732ecddb52a6461"></a>**Thinking Like a Mathematician: Counterexample-Guided Bidirectional Reasoning for Mathematical Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37608)* · [Paper](https://arxiv.org/abs/2611.37608)<br>
  Weitao Huang, Renzhen Wang, Yichen Wu, Deyu Meng · Xi’an Jiaotong University; Harvard University
- <a id="paper-f1ed6530207c60ff"></a>**Thinking-in-Bets at Test Time Reduces Sycophantic Revisions in LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34654)* · [Paper](https://arxiv.org/abs/2610.34654) · [Project](https://thinking-in-bets.github.io/)<br>
  Nghi D. Q. Bui · Google
- <a id="paper-0bbcaa03afe04c49"></a>**Towards Agentic Scientific Discovery in Distributed Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20031)* · [Paper](https://arxiv.org/abs/2611.20031)<br>
  Rashmita Soni, Abhirup Ghosh, Soumya Banerjee · Indian Institute of Technology Delhi; University of Birmingham; University of Cambridge
- <a id="paper-d2834b820204e5e5"></a>**Tracing the Evidence: Faithful Token Attribution Through Vision-Language Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.37656)* · [Paper](https://arxiv.org/abs/2609.37656) · [Project](https://vtrace-attribution.github.io/) · [Code](https://github.com/KeViNYuAn0314/VTRACE) · [Project](https://huggingface.co/spaces/DannyW618/vtrace-demo)<br>
  Bowen Yuan et al. · The University of Queensland
- <a id="paper-23c6a2ad99862186"></a>**Traveling Light: A Bayesian Optimization Layer for Parallel Experimental Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18909)* · [Paper](https://arxiv.org/abs/2612.18909)<br>
  Shengbo Wang, Ke Li · University of Electronic Science and Technology of China; Earlham Institute; University of East Anglia; +1 institutions
- <a id="paper-966010cf5b5a964c"></a>**Triage-PiEvo: Evidence Admission for Principle-Evolving Scientific Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14683)* · [Paper](https://arxiv.org/abs/2610.14683)<br>
  Peize Li et al. · Westlake University; Kuaishou Technology; Dalian University of Technology; +2 institutions
- <a id="paper-904cc40212a84deb"></a>**Understanding Active Perception in MLLM-Based Robot Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20083)* · [Paper](https://arxiv.org/abs/2612.20083) · [Project](https://cownowan.github.io/mllm-active-perception/)<br>
  Sohyun An, Tong Xie, Cho-Jui Hsieh · University of California, Los Angeles; Arena
- <a id="paper-0d672c9c2f3c192e"></a>**VeriSpoof: Beyond Real or Fake with One Audio LLM** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04634)* · [Paper](https://arxiv.org/abs/2611.04634) · [Code](https://github.com/swagshaw/verispoof) · [Project](https://swagshaw.github.io/verispoof/) · [Dataset](https://huggingface.co/datasets/AustinXiao/VeriSpoof-Bench) · [HF Model](https://huggingface.co/AustinXiao/VeriSpoof-Base) · [HF Model](https://huggingface.co/AustinXiao/VeriSpoof-Plus)<br>
  Yang Xiao, Ting Dang · The University of Melbourne
- <a id="paper-8707890498f5f5e3"></a>**Virtual life from first principles and recursive self-improvement: eight virtual organs as case studies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29735)* · [Paper](https://arxiv.org/abs/2612.29735) · [Code](https://github.com/ww20hust/virtual-organ-atlas) · [Project](https://ww20hust.github.io/virtual-organ-atlas/)<br>
  Wei Wu · Peking University
- <a id="paper-0476a40991c9db1e"></a>**What Output-Only Review Cannot Verify: Study Contracts for Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11754)* · [Paper](https://arxiv.org/abs/2610.11754)<br>
  Eitan Waks, Ben Glocker · Department of Computing, Imperial College London
- <a id="paper-1a7c58d5e92ffdaa"></a>**When Does Feedback Help? Auditing Learned Voltage-Clamp Experimental Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27632)* · [Paper](https://arxiv.org/abs/2610.27632)<br>
  Rayan Nyaupane, Abhiram Bhupatiraju · The University of Texas at Austin
- <a id="paper-6fe61c8667b28dbe"></a>**ZYMA: falsification-driven self-evolving modeling across multi-scale biocatalysis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44748)* · [Paper](https://arxiv.org/abs/2612.44748)<br>
  Yu Wang et al. · Peking University; The Chinese University of Hong Kong

### 2025

- <a id="llm-sr"></a>**LLM-SR: Scientific Equation Discovery via Programming with Large Language Models** · *[ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/28df8e730c054c5331855fd4d5403ba9-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2404.18400) · [Code](https://github.com/deep-symbolic-mathematics/LLM-SR)<br>
  Parshin Shojaee et al. · Virginia Tech; Carnegie Mellon University; Allen Institute for AI

### 2024

- <a id="llm-causal-frontier"></a>**Causal Reasoning and Large Language Models: Opening a New Frontier for Causality** · *[TMLR 2024](https://openreview.net/forum?id=RkaqxxAOfN)* · [Paper](https://arxiv.org/abs/2305.00050) · [Code](https://github.com/py-why/pywhy-llm)<br>
  Emre Kıcıman, Robert Ness, Amit Sharma, Chenhao Tan · Microsoft Research; University of Chicago
- <a id="funsearch"></a>**Mathematical discoveries from program search with large language models** · *[Nature 2024](https://www.nature.com/articles/s41586-023-06924-6)* · [Paper](https://www.nature.com/articles/s41586-023-06924-6) · [Code](https://github.com/google-deepmind/funsearch)<br>
  Bernardino Romera-Paredes et al. · Google DeepMind; University of Wisconsin-Madison; University of Lyon

### 2023

- <a id="c05"></a>**Active Causal Structure Learning with Advice** · *[ICML 2023](https://proceedings.mlr.press/v202/choo23a.html)* · [Paper](https://proceedings.mlr.press/v202/choo23a.html) · [Code](https://github.com/cxjdavin/active-causal-structure-learning-with-advice)<br>
  Davin Choo, Themistoklis Gouleakis, Arnab Bhattacharyya · National University of Singapore
- <a id="alphadev"></a>**Faster sorting algorithms discovered using deep reinforcement learning** · *[Nature 2023](https://www.nature.com/articles/s41586-023-06004-9)* · [Paper](https://www.nature.com/articles/s41586-023-06004-9) · [Code](https://github.com/google-deepmind/alphadev)<br>
  Daniel J. Mankowitz et al. · DeepMind; Google
- <a id="pysr"></a>**Interpretable Machine Learning for Science with PySR and SymbolicRegression.jl** · *[arXiv 2023 (preprint)](https://arxiv.org/abs/2305.01582)* · [Paper](https://arxiv.org/abs/2305.01582) · [Code](https://github.com/MilesCranmer/PySR) · [Code (Julia)](https://github.com/MilesCranmer/SymbolicRegression.jl)<br>
  Miles Cranmer · Princeton University; Flatiron Institute
- <a id="react"></a>**ReAct: Synergizing Reasoning and Acting in Language Models** · *[ICLR 2023](https://arxiv.org/abs/2210.03629)* · [Paper](https://arxiv.org/abs/2210.03629) · [Project](https://react-lm.github.io/) · [Code](https://github.com/ysymyth/ReAct)<br>
  Shunyu Yao et al. · Princeton University; Google Research
- <a id="gnome"></a>**Scaling deep learning for materials discovery** · *[Nature 2023](https://www.nature.com/articles/s41586-023-06735-9)* · [Paper](https://www.nature.com/articles/s41586-023-06735-9) · [Code & Data](https://github.com/google-deepmind/materials_discovery)<br>
  Amil Merchant et al. · Google DeepMind; Google Research

### 2022

- <a id="udsr"></a>**A Unified Framework for Deep Symbolic Regression** · *[NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/dbca58f35bddc6e4003b2dd80e42f838-Abstract-Conference.html)* · [Paper](https://proceedings.neurips.cc/paper_files/paper/2022/hash/dbca58f35bddc6e4003b2dd80e42f838-Abstract-Conference.html) · [Code](https://github.com/brendenpetersen/deep-symbolic-regression)<br>
  Mikel Landajuela et al. · Lawrence Livermore National Laboratory
- <a id="alphatensor"></a>**Discovering faster matrix multiplication algorithms with reinforcement learning** · *[Nature 2022](https://www.nature.com/articles/s41586-022-05172-4)* · [Paper](https://www.nature.com/articles/s41586-022-05172-4) · [Code](https://github.com/google-deepmind/alphatensor)<br>
  Alhussein Fawzi et al. · DeepMind
- <a id="b05"></a>**How to Stay Curious while Avoiding Noisy TVs using Aleatoric Uncertainty Estimation** · *[ICML 2022](https://proceedings.mlr.press/v162/mavor-parker22a.html)* · [Paper](https://proceedings.mlr.press/v162/mavor-parker22a.html) · [Code](https://github.com/self-supervisor/Escaping-Stochastic-Traps-With-Aleatoric-Mapping-Agents)<br>
  Augustine Mavor-Parker, Kimberly Young, Caswell Barry, Lewis Griffin · University College London; Boston University
- <a id="c04"></a>**Interventions, Where and How? Experimental Design for Causal Models at Scale** · *[NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/98a5c0470e57d518ade4e56c6ee0b363-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2203.02016) · [Code](https://github.com/yannadani/cbed)<br>
  Panagiotis Tigas et al. · University of Oxford; KTH Royal Institute of Technology; Max Planck Institute for Intelligent Systems; +1 institutions

### 2021

- <a id="deep-symbolic-regression"></a>**Deep symbolic regression: Recovering mathematical expressions from data via risk-seeking policy gradients** · *[ICLR 2021](https://openreview.net/forum?id=m5Qsh0kBQG)* · [Paper](https://arxiv.org/abs/1912.04871) · [Code](https://github.com/brendenpetersen/deep-symbolic-regression)<br>
  Brenden K. Petersen et al. · Lawrence Livermore National Laboratory
- <a id="neural-gp"></a>**Symbolic Regression via Deep Reinforcement Learning Enhanced Genetic Programming Seeding** · *[NeurIPS 2021](https://proceedings.neurips.cc/paper/2021/hash/d073bb8d0c47f317dd39de9c9f004e9d-Abstract.html)* · [Paper](https://proceedings.neurips.cc/paper/2021/hash/d073bb8d0c47f317dd39de9c9f004e9d-Abstract.html) · [Code](https://github.com/brendenpetersen/deep-symbolic-regression)<br>
  T. Nathan Mundhenk et al. · Lawrence Livermore National Laboratory

### 2016

- <a id="f03"></a>**VIME: Variational Information Maximizing Exploration** · *[NeurIPS 2016](https://proceedings.neurips.cc/paper_files/paper/2016/hash/abd815286ba1007abfbb8415b83ae2cf-Abstract.html)* · [Paper](https://arxiv.org/abs/1605.09674) · [Code](https://github.com/openai/vime)<br>
  Rein Houthooft et al. · UC Berkeley; Ghent University / imec; OpenAI

[↑ Contents](#contents)

<a id="learning"></a>

## 🧠 Discovery Training

*How can we train agents to discover?*

### 2026

- <a id="paper-1da7e8359a29c605"></a>**A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28238)* · [Paper](https://arxiv.org/abs/2612.28238) · [Code](https://github.com/ModalityDance/Depth-MOPD)<br>
  Runyang You et al. · The Hong Kong Polytechnic University; Sichuan University; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-cd21ae9e0c225afc"></a>**A transductive framework for boosting zero-shot out-of-distribution detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02323)* · [Paper](https://arxiv.org/abs/2612.02323) · [Code](https://github.com/mvtodescato/TACO)<br>
  Matheus V. Todescato, Galadrielle Humblot-Renaux, Thomas B. Moeslund, Joel L. Carbonera · Federal University of Rio Grande do Sul; Aalborg University; Pioneer Centre for AI
- <a id="paper-3ce81f7807cf709e"></a>**Action Decision Models for Computer Use** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11711)* · [Paper](https://arxiv.org/abs/2612.11711) · [Code](https://github.com/RAIVNLab/action-decision-models) · [Project](https://raivnlab.github.io/action-decision-models)<br>
  Zixian Ma et al. · University of Washington; Boston University; University of Southern California; +3 institutions
- <a id="paper-1a520292bada4e3f"></a>**Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17167)* · [Paper](https://arxiv.org/abs/2611.17167) · [Code](https://github.com/ZJU-REAL/decision-agents)<br>
  Haochen Liu et al. · Zhejiang University; Baidu Inc.
- <a id="paper-eb4450c95d15fec4"></a>**AdProducer: Towards Agentic Advertising Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31466)* · [Paper](https://arxiv.org/abs/2611.31466) · [Code](https://github.com/lky-ang/AdProducer) · [Project](https://lky-ang.github.io/AdProducer-page/)<br>
  Kunyang Li, Chaoyang Wang, Mubarak Shah, Yuzhang Shang · Institute of Artificial Intelligence, University of Central Florida
- <a id="paper-280329a006670ca2"></a>**Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07018)* · [Paper](https://arxiv.org/abs/2612.07018) · [Project](https://github.com/OBI-Future/OBI-GCoT)<br>
  Zijian Chen et al. · Shanghai Jiao Tong University; Shanghai Artificial Intelligence Laboratory; Georgetown University
- <a id="paper-70d2c47ee1f38ba4"></a>**Adversarial Speculative Reasoning Improves Long Horizon Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05345)* · [Paper](https://arxiv.org/abs/2611.05345)<br>
  Hongyin Luo et al. · Subconscious Systems Technologies, Inc.; Massachusetts Institute of Technology; Princeton University; +1 institutions
- <a id="paper-a4026bea93447d03"></a>**Agent World Model in the Wild: Computer-Use Agent Environment Synthesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26828)* · [Paper](https://arxiv.org/abs/2610.26828) · [Project](https://msr-orchard.github.io/WildAWM/) · [Code](https://github.com/MSR-Orchard/WildAWM) · [Dataset](https://huggingface.co/datasets/ChilleD/WildAWM) · [HF Model](https://huggingface.co/ChilleD/WildAWM-35B-A3B) · [HF Model](https://huggingface.co/ChilleD/WildAWM-4B)<br>
  Zhaoyang Wang et al. · UNC-Chapel Hill; Microsoft Research; Georgia Tech; +2 institutions
- <a id="paper-89a3ce42e65a3b95"></a>**Agent-R^2: Scaling Agents for Realistic Productivity Work via Real-Source Data Synthesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08219)* · [Paper](https://arxiv.org/abs/2611.08219) · [Code](https://github.com/ZJU-REAL/Agent-R2)<br>
  Teng Pan et al. · Zhejiang University; Baidu Inc.
- <a id="paper-d38583a002c6c209"></a>**Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39625)* · [Paper](https://arxiv.org/abs/2612.39625) · [Code](https://github.com/inclusionAI/Agent-Venus) · [HF Model](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B) · [HF Model](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B)<br>
  Venus Team · Ant Group
- <a id="r09"></a>**AgentGym-RL: Training LLM Agents for Long-Horizon Decision Making through Multi-Turn Reinforcement Learning** · *[ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1571ce1ff735be4551db50887043726e-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2509.08755) · [Code](https://github.com/woooodyy/AgentGym-RL) · [Project](https://AgentGym-RL.github.io) · [HF Dataset](https://huggingface.co/datasets/AgentGym/AgentGym-RL-Data-ID)<br>
  Zhiheng Xi et al. · Fudan University; ByteDance Seed; Shanghai Innovation Institute
- <a id="paper-b260c3879e1751db"></a>**Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06252)* · [Paper](https://arxiv.org/abs/2612.06252) · [Project](https://xinyuezhu.com/agentic-data-curation/) · [Code](https://github.com/XinyueZhuXY/agentic-data-curation)<br>
  Xinyue Zhu et al. · UC Berkeley; NVIDIA
- <a id="paper-78d06087c01e5791"></a>**Agentic On-Policy Distillation Implicitly Reshapes LLMs' ReAct Patterns** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19244)* · [Paper](https://arxiv.org/abs/2611.19244)<br>
  Deyang Kong et al. · Peking University; University of Science and Technology of China; Tsinghua University; +1 institutions
- <a id="paper-c916585f0ec11b72"></a>**AgenticRoboRL: Bringing Coding-Agent Post-Training to Agentic Robotics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28589)* · [Paper](https://arxiv.org/abs/2610.28589) · [Code](https://github.com/xinxinliu-ai/AgenticRoboRL) · [Project](https://l-codingspace.github.io/AgenticRoboRL/) · [HF Model](https://huggingface.co/ciciciciliu/AgenticRoboRL-Qwen3.5-9B/tree/main/rl-v006)<br>
  Xinxin Liu et al. · University of Central Florida; University of Southern California; Michigan State University
- <a id="paper-3469db9e679c604e"></a>**ALIVE: Making Streaming Video Models Interactive** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21366)* · [Paper](https://arxiv.org/abs/2611.21366) · [Code](https://github.com/lijinzhao30/ALIVE) · [Project](https://lijinzhao30.github.io/ALIVE/)<br>
  Jinzhao Li et al. · Tsinghua University; Peking University; ByteDance; +2 institutions
- <a id="paper-684b05c65090965c"></a>**AlphaBet: Reinforcement Learning for LLM Event Forecasting Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22684)* · [Paper](https://arxiv.org/abs/2610.22684) · [Code](https://github.com/AlphaBet-Agent/AlphaBet) · [Project](https://alphabet-agent.github.io/) · [HF Model](https://huggingface.co/liqinye/AlphaBet_memory-free) · [HF Model](https://huggingface.co/liqinye/AlphaBet_memory-on) · [Dataset](https://huggingface.co/datasets/liqinye/Forecast-Dojo)<br>
  Liqin Ye et al. · Georgia Institute of Technology; Amazon
- <a id="paper-552b5951a6b715ab"></a>**AlphaDiverse: Post-Training Local Quantitative Research Agents for Diverse Exploration in Alpha Factor Mining** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.29014)* · [Paper](https://arxiv.org/abs/2609.29014)<br>
  Qingzhuo Wang, Zikun Wei, Zhihua Wei, Wen Shen · Tongji University; Shanghai Non-convex Intelligent Technology
- <a id="paper-381c08cf57748156"></a>**Amortizing Sequential Experimental Design in Reasoning LLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20832)* · [Paper](https://arxiv.org/abs/2610.20832)<br>
  Anita Kriz, Antonin Berthon, Nicolás Astorga, Mihaela van der Schaar · University of Cambridge
- <a id="paper-87aaa99ba6e2da36"></a>**ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32148)* · [Paper](https://arxiv.org/abs/2612.32148) · [Code](https://github.com/FKarl/anchor)<br>
  Fabian Karl, Florian Matthes · Technical University of Munich, Department of Computer Science, Germany
- <a id="paper-69efbb40d3f0fcb1"></a>**AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05524)* · [Paper](https://arxiv.org/abs/2612.05524) · [Project](https://nvlabs.github.io/AnyFlow/2.0/) · [Code](https://github.com/NVlabs/AnyFlow)<br>
  Yuchao Gu et al. · NVIDIA
- <a id="paper-f448257abfc0ab2d"></a>**AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12533)* · [Paper](https://arxiv.org/abs/2612.12533) · [Code](https://github.com/Siaaaaaa1/anytool-agent) · [Project](https://siaaaaaa1.github.io/anytool-agent/)<br>
  Haowen Gao et al. · Institute of Computing Technology, CAS; University of Chinese Academy of Sciences; Alibaba Token Foundry
- <a id="paper-3261b31de3ed31d5"></a>**ApexID: Hierarchical Learning for Multi-Species Animal Re-Identification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29723)* · [Paper](https://arxiv.org/abs/2611.29723) · [Code](https://github.com/MIA-AI-Team/ApexID-Hierarchical-Learning-for-Multi-Species-Animal-Re-Identification-Official-Repo) · [Project](https://mia-ai-team.github.io/ApexID-Hierarchical-Learning-for-Multi-Species-Animal-Re-Identification-Official-Repo/) · [Dataset](https://huggingface.co/datasets/Made-In-Alexandria-AI/ApexID-Dataset) · [HF Model](https://huggingface.co/Made-In-Alexandria-AI/ApexID_ConvNext_Backbone)<br>
  Seifeldin Elkerdany et al. · Made In Alexandria AI Team (M.I.A Robotics); Alamein International University; Alexandria University; +3 institutions
- <a id="paper-74275d97fac3bcd7"></a>**Apriel Agent Preview: Efficient Post-Training for Enterprise Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25636)* · [Paper](https://arxiv.org/abs/2612.25636) · [HF Model](https://huggingface.co/ServiceNow-AI/Apriel-Agent-26B-A4B-Preview) · [Project](https://huggingface.co/spaces/ServiceNow-AI/apriel-agent-preview)<br>
  Shruthan Radhakrishna et al. · ServiceNow CoreAI
- <a id="paper-39048da9be23ced1"></a>**ArcheOne-3D: Grounding Any 3D Object in the Wild** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19038)* · [Paper](https://arxiv.org/abs/2612.19038) · [Code](https://github.com/ArcheOne-AI/ArcheOne-3D) · [Project](https://ArcheOne-AI.github.io/ArcheOne-3D) · [HF Model](https://huggingface.co/ArcheOne-AI/ArcheOne-3D) · [Dataset](https://huggingface.co/datasets/ArcheOne-AI/ArcheOne-3D-Bench)<br>
  Dingkang Liang et al. · Huazhong University of Science and Technology; ArcheOne AI
- <a id="paper-511a84f55bad4b22"></a>**Ask to Distill: Learning to Synthesize Data for On-Policy Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27450)* · [Paper](https://arxiv.org/abs/2610.27450) · [Code](https://github.com/GasolSun36/Ask_to_Distill) · [Dataset](https://huggingface.co/datasets/gasolsun/Ask_to_Distill-eval)<br>
  Jiashuo Sun et al. · University of Illinois Urbana-Champaign; The Hong Kong University of Science and Technology; Texas A&M University
- <a id="paper-6ed05805c40d1357"></a>**Attention at Absolute Zero** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11937)* · [Paper](https://arxiv.org/abs/2611.11937) · [Code](https://github.com/NeoVand/cold-attention) · [Project](https://neovand.github.io/cold-attention) · [HF Model](https://huggingface.co/mohsenvand/cold-attention-clrs30) · [HF Model](https://huggingface.co/mohsenvand/cold-attention-clrs30-shared) · [HF Model](https://huggingface.co/mohsenvand/cold-attention-csp) · [HF Model](https://huggingface.co/mohsenvand/cold-attention-organ) · [HF Model](https://huggingface.co/mohsenvand/cold-attention-clutrr)<br>
  Mostafa ‘Neo’ Mohsenvand · MIT Media Lab
- <a id="paper-d4d06a7530923901"></a>**AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31345)* · [Paper](https://arxiv.org/abs/2612.31345) · [Project](https://auro-rua.github.io/) · [Code](https://github.com/ruili3/auro-rua)<br>
  Rui Li et al. · S-Lab, Nanyang Technological University; ACE Robotics
- <a id="paper-6c69b4c3f576a1c5"></a>**AutoMaster: Autonomous Post-Training by Making the Same Model a Better Teacher** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26510)* · [Paper](https://arxiv.org/abs/2611.26510) · [Code](https://github.com/RUCAIBox/AutoMaster) · [Project](https://aweai-team.github.io/AutoMaster/)<br>
  Guoxin Chen et al. · Gaoling School of Artificial Intelligence, Renmin University of China
- <a id="paper-421bb54c857d5ad9"></a>**AuXSpec: Learning to Autoformalize Program Specifications via Executable Postconditions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21421)* · [Paper](https://arxiv.org/abs/2611.21421)<br>
  Haocheng Wang et al. · Department of Computer Science, ETH Zurich; HKUST(GZ); HKUST; +2 institutions
- <a id="paper-ce39b0291ea18825"></a>**AVTR: Adaptive Multimodal Reasoning with Visual Imagination** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24161)* · [Paper](https://arxiv.org/abs/2611.24161) · [Project](https://xiaoqian-shen.github.io/AVTR/)<br>
  Xiaoqian Shen et al. · Meta AI; King Abdullah University of Science and Technology (KAUST); Princeton University
- <a id="paper-dff7af28b08d7a75"></a>**Axiomatic World Modeling for Physics Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24519)* · [Paper](https://arxiv.org/abs/2610.24519) · [Project](https://lei-nlp-lab.github.io/physics_reasoning_neurips_2026/) · [Code](https://github.com/lei-nlp-lab/physics_reasoning_neurips_2026)<br>
  Xinye Yang, Zhenyang Liu, Yuxuan Wang, Yuanyuan Lei · Northwestern University; University of Florida
- <a id="paper-4841cbfc0576617f"></a>**Axion 1.0: Open Agent Foundation Models, Simplified** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03233)* · [Paper](https://arxiv.org/abs/2611.03233) · [Code](https://github.com/bytedance/axion1_0) · [Project](https://axion1-0.github.io/)<br>
  Yuqi Jia et al. · Duke University; ByteDance; University of Maryland, College Park; +1 institutions
- <a id="paper-d29a782cd23a405a"></a>**Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37545)* · [Paper](https://arxiv.org/abs/2612.37545) · [Code](https://github.com/Rhine-AI-Lab/basil) · [HF Model](https://huggingface.co/Rhine-AI/basil-1b) · [HF Model](https://huggingface.co/Rhine-AI/basil-1b-tsd)<br>
  Andrea Miele et al. · Rhine AI Lab; University of Basel
- <a id="paper-abfcd83b98657f14"></a>**Bathys: Advancing Deep Search Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32660)* · [Paper](https://arxiv.org/abs/2611.32660) · [HF Model](https://huggingface.co/Bathys/Bathys-9B) · [HF Model](https://huggingface.co/Bathys/Bathys-27B) · [Dataset](https://huggingface.co/datasets/Bathys/Bathys-SFT) · [Dataset](https://huggingface.co/datasets/Bathys/Bathys-KTO)<br>
  Zixuan Chen et al. · The University of Hong Kong; Shanghai Jiao Tong University; Harbin Institute of Technology; +6 institutions
- <a id="paper-50a3bf2dcda6ba17"></a>**Beyond Generator-Specific Shortcuts: Open-World AI-Generated Video Detection via Adversarial Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23906)* · [Paper](https://arxiv.org/abs/2610.23906)<br>
  Qi Zhou et al. · Faculty of Electronic and Information Engineering, Xi’an Jiaotong University
- <a id="paper-3e5760c1ccaa656d"></a>**Beyond Known-Class Prompts: Sparse Factor Objectness for Open-World Object Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42671)* · [Paper](https://arxiv.org/abs/2612.42671)<br>
  Wu Chongyang, Ying Wei · Northeastern University
- <a id="paper-7caf18cebc3db33b"></a>**Beyond Local Positives: LLM-Verified Diverse Positive Mining for Generalized Category Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38681)* · [Paper](https://arxiv.org/abs/2612.38681) · [Code](https://github.com/fhzzz/DiPo)<br>
  Hongfan Zhao et al. · Shandong University; Inspur Genersoft Co. Ltd.; Inspur Group Co. Ltd.; +5 institutions
- <a id="paper-82958feef6034a85"></a>**Bind-and-Reconstruct Post-Training for VLA In-Context Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14355)* · [Paper](https://arxiv.org/abs/2612.14355) · [Project](https://twkang43.github.io/projects/bridge/)<br>
  Taewook Kang, Minjae Lee, Minjae Lee, Jonghyun Choi · Seoul National University; Georgia Institute of Technology
- <a id="paper-b8a04f8e386ca07d"></a>**Bowerbird: Evolving and Internalizing Behavioral Strategies for Long-Horizon Visual Coding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37943)* · [Paper](https://arxiv.org/abs/2611.37943) · [Project](https://bowerbird-2026.github.io/)<br>
  Hai-Long Sun, Chenglei Wang, Jingdong Chen, Han Peng · Ant Group
- <a id="paper-5abf8c8643b1a01d"></a>**Breaking Diffusion: Parallel Reasoning with Draft Refinement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26542)* · [Paper](https://arxiv.org/abs/2610.26542)<br>
  Jaesang Yu et al. · KAIST; Microsoft Research Asia; SkillBench
- <a id="paper-99e6c99aaec144c3"></a>**Bridged Self-Distillation for On-Policy Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26397)* · [Paper](https://arxiv.org/abs/2610.26397) · [Code](https://github.com/TUMLegalTech/Bridged-Self-Distillation)<br>
  Runsheng Chen et al. · Technical University of Munich; LMU Munich; Munich Center for Machine Learning (MCML)
- <a id="paper-93cc8665b2e2fcc4"></a>**Calpha: Toward Native Biomolecular Intelligence in a General-Purpose Language Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20986)* · [Paper](https://arxiv.org/abs/2611.20986) · [Code](https://github.com/yliust/Calpha) · [HF Model](https://huggingface.co/liuyong9975/Calpha) · [Project](https://calpha-ai.com)<br>
  Yong Liu et al. · Shanghai Jiao Tong University; Lingang Laboratory; Fudan University; +3 institutions
- <a id="paper-c3fd4139f7f2c827"></a>**Can Visual Generation Expand What Unified Multimodal Models Know?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21459)* · [Paper](https://arxiv.org/abs/2610.21459) · [Project](https://kevinlllee.github.io/Knowledge-Transfer-Probing/) · [Code](https://github.com/kevinlllee/Knowledge-Transfer-Probing)<br>
  Wenkai Li, Wenyi Hong, Zhuoyi Yang, Jie Tang · Tsinghua University; Z.AI
- <a id="paper-f61298c53520ab30"></a>**CaPtain: A Pipeline for Post-Training Code-as-Policy Robot Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40799)* · [Paper](https://arxiv.org/abs/2610.40799) · [Project](https://waltstephen.github.io/captain/) · [Code](https://github.com/waltstephen/CaPtain) · [HF Model](https://huggingface.co/YijiaFan/CaPtain-4B) · [Dataset](https://huggingface.co/datasets/YijiaFan/CaPtain-SFT-Data)<br>
  Yijia Fan et al. · The Chinese University of Hong Kong; NovaXBot
- <a id="paper-c1f68a2b62604b17"></a>**Cardea: Learning How Much Robot Policies Should Rely on Imagination** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27229)* · [Paper](https://arxiv.org/abs/2612.27229) · [Project](https://orangesodahub.github.io/Cardea/)<br>
  Xiuyu Yang et al. · University of Massachusetts Amherst
- <a id="paper-25d7e5512fd72d27"></a>**CARE-3D: Reinforcement Learning for Evidence Grounded Agentic Reasoning in Situated 3D Scenes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29969)* · [Paper](https://arxiv.org/abs/2611.29969) · [Code](https://github.com/xiaoqian-UQ/CARE-3D)<br>
  Xiaoqian Hu, Ruihong Qiu, Yanran Tang, Sen Wang · The University of Queensland
- <a id="paper-8da2d8946f0cbab1"></a>**Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27215)* · [Paper](https://arxiv.org/abs/2612.27215)<br>
  Chao Liu et al. · NVIDIA; University of Illinois at Urbana-Champaign; University of Toronto; +1 institutions
- <a id="paper-e1a347e9df1ad979"></a>**Causality-Guided Proactive Research Agents for Personalized Medication Recommendation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32030)* · [Paper](https://arxiv.org/abs/2612.32030) · [Code](https://github.com/lixiang-222/MedDR)<br>
  Xiaoyan Zhao et al. · National University of Singapore; Peking University; Renmin University of China
- <a id="paper-dfd013df99cc2b35"></a>**Chain-of-Multimodal-Thought: Interleaved Textual and Latent Visual Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04778)* · [Paper](https://arxiv.org/abs/2612.04778) · [Code](https://github.com/David-BominWei/CoMT) · [HF Model](https://huggingface.co/Deiweiwei/CoMT-4B) · [Dataset](https://huggingface.co/datasets/Deiweiwei/CoMT-training-data)<br>
  Bomin Wei et al. · University of California, Los Angeles; University of California, Berkeley; Duke University; +1 institutions
- <a id="h04"></a>**CHART: A Harness-Rotation Curriculum for Harness-Robust Search Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.22247)* · [Paper](https://arxiv.org/abs/2609.22247)<br>
  Xinlu Zhang et al. · Amazon
- <a id="paper-22597e1e3381338d"></a>**ChronoReplay: One Answer Interface Is Not Enough for Streaming Spatial Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34283)* · [Paper](https://arxiv.org/abs/2610.34283) · [Code](https://github.com/yihaohu0118/ChronoReplay) · [Project](https://yihaohu0118.github.io/ChronoReplay/)<br>
  Yihao Hu et al. · Westlake University; ZJU; USTC; +4 institutions
- <a id="paper-d6cd165a760dc06f"></a>**CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36549)* · [Paper](https://arxiv.org/abs/2612.36549) · [Code](https://github.com/aweers/cips)<br>
  Alexander Weers, Daniel Rueckert, Martin J. Menten · Technical University of Munich, Germany; Munich Center for Machine Learning, Germany; Imperial College London, UK
- <a id="paper-010b4bc4431b3211"></a>**Circumventing Magnitude Collapse via Modular Two-Stage Open-Set Recognition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03421)* · [Paper](https://arxiv.org/abs/2611.03421) · [Code](https://github.com/TwoDigitsOneNumber/Two-Stage-OSR)<br>
  Laurin van den Bergh et al. · University of Zurich; University of Michigan-Flint
- <a id="paper-081d2afb18f35c00"></a>**Co-adaptive Rule Routing and Constraining for Structured Knowledge Retrieval** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14465)* · [Paper](https://arxiv.org/abs/2610.14465) · [Code](https://github.com/charlieqi02/Co-Adaptive-Rule-Routing-and-Constraining-Retrieval-)<br>
  Zhisheng Qi et al. · University of Georgia; Michigan State University; Georgia Institute of Technology; +4 institutions
- <a id="paper-127deb898376f43f"></a>**Co-Evolving Acting and Forecasting for Language Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20597)* · [Paper](https://arxiv.org/abs/2610.20597) · [Code](https://github.com/ulab-uiuc/CoPE)<br>
  Haofei Yu et al. · University of Illinois Urbana-Champaign; University of California San Diego; Meta AI
- <a id="paper-0ebcf3d25b7061c8"></a>**Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45136)* · [Paper](https://arxiv.org/abs/2612.45136) · [Project](https://tyxiong23.github.io/code2pref)<br>
  Tianyi Xiong et al. · Meta Superintelligence Labs; University of Maryland, College Park; Rice University; +1 institutions
- <a id="paper-ca7eb611f4a262ff"></a>**CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44518)* · [Paper](https://arxiv.org/abs/2612.44518) · [Code](https://github.com/HKBU-KnowComp/CodeWM-RL) · [Dataset](https://huggingface.co/datasets/HKBU-KnowComp/CodeWM-RL) · [HF Model](https://huggingface.co/HKBU-KnowComp/CodeWM-RL)<br>
  Jiaxin Bai et al. · Hong Kong Baptist University; The Hong Kong University of Science and Technology; Tsinghua University; +2 institutions
- <a id="paper-2980a4caee32353f"></a>**CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40817)* · [Paper](https://arxiv.org/abs/2611.40817) · [Project](https://skywalker-yqz.github.io/CodingDINO/) · [Code](https://github.com/Skywalker-yqz/CodingDINO) · [HF Model](https://huggingface.co/Skywalker0410/CodingDINO)<br>
  Qize Yu et al. · XPeng Inc.; Peking University; The University of Hong Kong; +4 institutions
- <a id="paper-548da90a5e9c3395"></a>**COEVO: Co-Evolving Context and Parameters for Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33398)* · [Paper](https://arxiv.org/abs/2609.33398)<br>
  Siwei Chen et al. · Peking University; Emotional Machine
- <a id="paper-b816e31da1d030df"></a>**CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02452)* · [Paper](https://arxiv.org/abs/2612.02452) · [Project](https://archernsy.github.io/CohereWorld/)<br>
  Junyuan Xiao et al. · Tsinghua University; University of Science and Technology of China; Meituan; +2 institutions
- <a id="paper-e6e5f098e61efd93"></a>**Collect for Coverage, Replay with Evidence: Adaptive and Efficient On-Policy Distillation for Long-Horizon Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34756)* · [Paper](https://arxiv.org/abs/2611.34756)<br>
  Haowen Hou et al. · Shanghai Jiao Tong University; Shanghai Innovation Institute; JD.com
- <a id="paper-227f7c9d67520df7"></a>**Comparing Classification and Feature Learning by Analyzing Their Loss Functions in Normalized Spaces with Different Scale Factors** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.07741)* · [Paper](https://arxiv.org/abs/2611.07741)<br>
  Qiufu Li et al. · Shenzhen University; University of Oxford; North Minzu University
- <a id="compute-aligned"></a>**Compute Aligned Training: Optimizing for Test Time Inference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2604.24957)* · [Paper](https://arxiv.org/abs/2604.24957) · [Code](https://github.com/adamoosya/compute-aligned-training)<br>
  Adam Ousherovitch, Ambuj Tewari · University of Michigan
- <a id="paper-5d1dae11019422ad"></a>**Context-Grounded Skill Internalization for Vision-Language Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30075)* · [Paper](https://arxiv.org/abs/2611.30075) · [Project](https://jinlinll.github.io/cgsi-project/)<br>
  Jinlin Liu et al. · Ant Group; The University of Hong Kong; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-2808460a451a0799"></a>**Correct Labels Are Not Enough: Reliable Metadata Can Silently Control Model Behavior** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04395)* · [Paper](https://arxiv.org/abs/2611.04395)<br>
  Renee Jia, Jinzhou Wu · R2M AI; Cornell University
- <a id="paper-c957f6adc2b71fca"></a>**Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.23913)* · [Paper](https://arxiv.org/abs/2612.23913) · [Project](https://zyshan0929.github.io/Cosmos-Latent-Policy/)<br>
  Ziyu Shan et al. · NVIDIA; Nanyang Technological University; Peking University
- <a id="paper-1546a033e2498fa9"></a>**CoT-Proxy: Cross-Format Transfer for Distilling Long-Horizon Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33148)* · [Paper](https://arxiv.org/abs/2611.33148)<br>
  Dawid J. Kopiczko, Tijmen Blankevoort, Yuki M. Asano · University of Technology Nuremberg; NVIDIA
- <a id="paper-b196169a792411e0"></a>**CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18226)* · [Paper](https://arxiv.org/abs/2612.18226) · [Code](https://github.com/HKUST-KnowComp/CoWISE) · [HF Model](https://huggingface.co/zongqing0068/CoWISE-ALFWorld-Qwen2.5-7B) · [HF Model](https://huggingface.co/zongqing0068/CoWISE-WebShop-Qwen3.5-9B) · [Dataset](https://huggingface.co/datasets/zongqing0068/CoWISE-SFT)<br>
  Qing Zong et al. · Hong Kong University of Science and Technology; LIGHTSPEED; The University of Hong Kong; +1 institutions
- <a id="paper-09c58b5352e897c3"></a>**CoworkEnv: Synthesizing Training Environments for Long-Horizon Cowork Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24960)* · [Paper](https://arxiv.org/abs/2610.24960) · [Code](https://github.com/HKUST-KnowComp/CoworkEnv) · [Project](https://github.com/zhongweixie/CoworkEnv-Lessons) · [HF Model](https://huggingface.co/zhongweixie/PocketWorker-8B-ClawEval-SFT)<br>
  Zhongwei XIE et al. · The Hong Kong University of Science and Technology; The Chinese University of Hong Kong; Hong Kong Baptist University; +1 institutions
- <a id="paper-c11f0ce99f8e7bc5"></a>**CreaThink: Teaching LLMs How to Think Creatively for Scientific Ideation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45905)* · [Paper](https://arxiv.org/abs/2612.45905)<br>
  Keyu Zhao et al. · Tsinghua University; Renmin University of China; Z.ai
- <a id="paper-d346855276b0ce83"></a>**Creative Priming: Decoupling Process from Product to Escape the Creative Paradox** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11740)* · [Paper](https://arxiv.org/abs/2611.11740) · [Dataset](https://huggingface.co/datasets/LilaSciences/infinite-chats-scored) · [Dataset](https://huggingface.co/datasets/LilaSciences/novelty-bench-llm-judge)<br>
  Alon Albalak et al. · Lila Sciences
- <a id="paper-0b814b1f03c2835d"></a>**CURIO: Curiosity-Driven Test-Time Learning for Open-Ended Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04851)* · [Paper](https://arxiv.org/abs/2610.04851) · [Project](https://ft2023.github.io/CURIO/) · [Code](https://github.com/ft2023/CURIO)<br>
  Tao Feng et al. · University of Illinois Urbana-Champaign; University of Maryland, College Park; Stanford University
- <a id="paper-7957c094c331ec33"></a>**daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29038)* · [Paper](https://arxiv.org/abs/2612.29038) · [Code](https://github.com/GAIR-NLP/daVinci-Searcher)<br>
  Yikun Wang et al. · Fudan University; Shanghai Jiao Tong University; Zhejiang University; +2 institutions
- <a id="paper-11293d62af0856a6"></a>**Decision Assistants** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37771)* · [Paper](https://arxiv.org/abs/2612.37771) · [Code](https://github.com/shash42/decision-assistants) · [Project](https://decision-assistants.com/) · [Dataset](https://huggingface.co/datasets/shash42/decision-assistants) · [HF Model](https://huggingface.co/shash42/decision-assistant-35b)<br>
  Shashwat Goel et al. · ELLIS Institute T¨ubingen; Max Planck Institute for Intelligent Systems; Carnegie Mellon University; +2 institutions
- <a id="paper-008b443e8ade0e00"></a>**Deep Fusion Memory: A Chunk-Level Parametric Memory for Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25100)* · [Paper](https://arxiv.org/abs/2610.25100)<br>
  Rubin Wei et al. · LUMIA Lab, School of Artificial Intelligence, Shanghai Jiao Tong University; Shanghai Artificial Intelligence Laboratory
- <a id="paper-5fc86e0f1760f581"></a>**DeLoop: Repeated Actions as Self-Supervision for Long-Horizon Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19376)* · [Paper](https://arxiv.org/abs/2610.19376) · [Project](https://github.com/cskyl/deloop)<br>
  Tianle Chen et al. · Google; Boston University; University of Washington; +2 institutions
- <a id="paper-ea7f37f079e3c07d"></a>**Demystifying Thinking With Images** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12272)* · [Paper](https://arxiv.org/abs/2612.12272) · [Project](https://irisicy4.github.io/DemistifyTWI/)<br>
  Bingyang Wang et al. · Georgia Institute of Technology; University of Southern California; Independent Researcher; +2 institutions
- <a id="paper-6128bdefbf14f178"></a>**DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39741)* · [Paper](https://arxiv.org/abs/2612.39741) · [Code](https://github.com/bjzhb666/DESA) · [HF Model](https://huggingface.co/z-hb/DESA-7B) · [Dataset](https://huggingface.co/datasets/z-hb/DESA-Eval)<br>
  Hongbo Zhao et al. · Institute of Automation, Chinese Academy of Sciences; University of Chinese Academy of Sciences; Imperial College London; +2 institutions
- <a id="paper-fbc297b42e444ceb"></a>**Did the Model Use That? Counterfactual Training Boosts Self-Attribution in Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35295)* · [Paper](https://arxiv.org/abs/2610.35295) · [Code](https://github.com/stanford-oval/CREDIT)<br>
  Zikai Zhou et al. · Stanford University; Duke University; Emory University; +1 institutions
- <a id="paper-0e9154958b34b909"></a>**Direct Self-Evolving Optimization: Evolving LLMs without Challenger Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34279)* · [Paper](https://arxiv.org/abs/2609.34279)<br>
  Yuyang Deng, Yu Wang, Jiayun Wang · Accenture, Center for Advanced AI; Georgia Institute of Technology
- <a id="paper-3ec8fb151cd77aab"></a>**DiscoDemo: Discovering Efficient and Diverse Robot Demonstrations for Imitation Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32093)* · [Paper](https://arxiv.org/abs/2610.32093) · [Project](https://davian-robotics.github.io/DiscoDemo/) · [Code](https://github.com/DAVIAN-Robotics/DiscoDemo) · [Dataset](https://huggingface.co/datasets/DAVIAN-Robotics/DiscoDemo-Stage2_GenData-PnP_Banana) · [HF Model](https://huggingface.co/DAVIAN-Robotics/DiscoDemo-Stage3_SFT-PnP_Banana)<br>
  Minho Park et al. · KAIST; Holiday Robotics
- <a id="paper-e788af612dc5f79c"></a>**Distill the Correction, Not the Rewrite: Hindsight Twins for Self-Improving Text-to-Image Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31048)* · [Paper](https://arxiv.org/abs/2611.31048)<br>
  Jiaze Li et al. · KlingAI Research; Fudan University; South China Normal University; +1 institutions
- <a id="paper-b8635fcc1aa399d3"></a>**Distilling Visual Agents from Limited Interaction Experience** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28618)* · [Paper](https://arxiv.org/abs/2611.28618) · [Code](https://github.com/elated-sawyer/visual-agent-distillation)<br>
  Siyu Zhou, Jing Jiang, Chengqi Zhang, Guodong Long · University of Technology Sydney; Hong Kong Polytechnic University
- <a id="paper-98c6269e3dfb0ba6"></a>**Does Learning Protein Folding Generalize to Broader Reasoning?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38879)* · [Paper](https://arxiv.org/abs/2609.38879) · [Code](https://github.com/GENTEL-lab/Fold2Reason) · [Dataset](https://huggingface.co/datasets/GENTEL-Lab/FoldingCorpus) · [Dataset](https://huggingface.co/datasets/GENTEL-Lab/FTB-Core-v1) · [HF Model](https://huggingface.co/GENTEL-Lab/Fold2Reason-Qwen3.5-9B)<br>
  Yong Liu et al. · Shanghai Jiao Tong University; Fudan University; Shanghai Innovation Institute; +1 institutions
- <a id="paper-44ee51dbcc6078a9"></a>**Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45939)* · [Paper](https://arxiv.org/abs/2612.45939)<br>
  Xiaoyang Chen et al. · University of Science and Tech- nology of China; Shanghai Artificial Intelligence Laboratory; Shanghai Jiao Tong University; +2 institutions
- <a id="paper-bf5993ce53f183f6"></a>**Don't Restart the Loop: Carrying State in Looped Diffusion Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24815)* · [Paper](https://arxiv.org/abs/2612.24815)<br>
  Emmanouil Angelis et al. · Helmholtz AI; Technical University of Munich; Munich Center for Machine Learn-
ing
- <a id="paper-798e035651ffc05f"></a>**DR Tulu 2: Scaling Simulated Environments for Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02821)* · [Paper](https://arxiv.org/abs/2612.02821) · [Code](https://github.com/allenai/dr-tulu2) · [HF Model](https://huggingface.co/allenai/DR-Tulu2-4B) · [Dataset](https://huggingface.co/collections/allenai/dr-tulu-2)<br>
  Zijian Chen et al. · Allen Institute for AI; University of Waterloo; University of Washington; +1 institutions
- <a id="paper-438dade489ddfb5b"></a>**Dr. Free: You Don't Need Difficulty Rewards for Self-Evolving Search Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33565)* · [Paper](https://arxiv.org/abs/2609.33565)<br>
  Zhipeng Qian et al. · VCIP, School of Computer Science, Nankai University; Kuaishou Technology; Xiamen University
- <a id="paper-143aed72b0f35ce5"></a>**Dr. Scout: Teaching Self-Evolving Search Agents Where to Search Next** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42089)* · [Paper](https://arxiv.org/abs/2612.42089)<br>
  Zhongan Wang et al. · Zhejiang University; Nanyang Tech-
nological University; United Arab Emirates University
- <a id="paper-8e34a7493e3c3928"></a>**Dr.Credit: Rubric-Grounded Process Credit Assignment for Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34296)* · [Paper](https://arxiv.org/abs/2609.34296)<br>
  Yingjian Zhu et al. · School of Artificial Intelligence, University of Chinese Academy of Sciences; State Key Laboratory of Multimodal Artificial Intelligence Systems (MAIS), Institute of Automation, Chinese Academy of Sciences; Alibaba Token Hub, Alibaba Group; +1 institutions
- <a id="paper-176d8f12bd0c536f"></a>**DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39173)* · [Paper](https://arxiv.org/abs/2612.39173) · [Code](https://github.com/robbyant-research/DreamTamer) · [Project](https://robbyant-research.github.io/DreamTamer-projpage/) · [HF Model](https://huggingface.co/Robbyant-Research/DreamTamer)<br>
  Haobo Li et al. · SJTU; Ant Group; NJU; +3 institutions
- <a id="paper-1abed09ed38fabd3"></a>**Drift-WAM: Tailoring Video and Action Objectives for One-Step World-Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29867)* · [Paper](https://arxiv.org/abs/2612.29867) · [Project](https://63days.github.io/drift-wam/)<br>
  Juil Koo et al. · Meta; KAIST; Meta FAIR
- <a id="paper-b2e64e5ad5aee13b"></a>**DTCA: Denoising Token Credit Assignment for Reinforcement Learning in Diffusion Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35201)* · [Paper](https://arxiv.org/abs/2610.35201) · [Project](https://zju-omniai.github.io/DTCA/) · [Code](https://github.com/ZJU-OmniAI/DTCA)<br>
  Hongze Chen et al. · Zhejiang University; National University of Singapore; SAP
- <a id="paper-424fdb621545a108"></a>**DynaFlow: Learning Free-Form Multi-Agent Orchestration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34467)* · [Paper](https://arxiv.org/abs/2610.34467) · [Code](https://github.com/amiya-special/Dynaflow) · [Project](https://amiya-special.github.io/DynaFlow-website)<br>
  Ruhao Liu, Qi Li, Shizun Wang, Xinchao Wang · National University of Singapore
- <a id="paper-16d88ed9f940ed86"></a>**E-GenRM: Generative Reward Modeling for Open-Ended E-Commerce Shopping Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03008)* · [Paper](https://arxiv.org/abs/2611.03008)<br>
  Ying Sun et al. · Taobao & Tmall Group of Alibaba; Technische Universität Wien
- <a id="paper-f403a911c87fbaff"></a>**Eat Your Precision: Precision Objective Mitigates Reward Hacking in Rubric-based RL** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33512)* · [Paper](https://arxiv.org/abs/2610.33512) · [Code](https://github.com/JHKim631/FORK)<br>
  Hyun Ryu et al. · KAIST AI; Carnegie Mellon University Language Technologies Institute
- <a id="paper-fd98d0ad6f9d37a7"></a>**ECHO: Efficient Causal Self-Recursion Beyond Auxiliary Multi-Token Prediction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24766)* · [Paper](https://arxiv.org/abs/2610.24766) · [Code](https://github.com/ernie-research/ECHO)<br>
  Yuxuan Zhou et al. · ERNIE Team, Baidu; Independent Researcher
- <a id="paper-616477e7923827bb"></a>**ECOS: Exploration-Calibrated On-Policy Self-Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09310)* · [Paper](https://arxiv.org/abs/2612.09310) · [Code](https://github.com/AMAP-ML/ECOS)<br>
  Chengxiang Huang et al. · Amap Alibaba; University of New South Wales; CSIRO
- <a id="paper-b6a1caaa5b05f7c1"></a>**Effects of Structural Reward Shaping on Biophysical Properties in RL-Trained Plasmid Generators** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36185)* · [Paper](https://arxiv.org/abs/2611.36185) · [Code](https://github.com/UCL-CSSB/PlasmidRL) · [HF Model](https://huggingface.co/UCL-CSSB/PlasmidGPT-GRPO) · [Dataset](https://huggingface.co/datasets/UCL-CSSB/PlasmidRL-ICML)<br>
  McClain Thiel, Angus G. Cunningham, Chris P. Barnes · Department of Cell and Developmental Biology, University College London
- <a id="paper-8ae3e05111aef32c"></a>**Ego Guidance: Enhancing Robot Policy Learning with Action-Free Human Egocentric Videos** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13685)* · [Paper](https://arxiv.org/abs/2611.13685) · [Project](https://llong-cs.github.io/EgoGuidance)<br>
  Lin Long et al. · Zhejiang University; University of Chinese Academy of Sciences; Nanyang Technology University; +2 institutions
- <a id="paper-eb7d817012e6cca4"></a>**EgoX: Egocentric Cross-Embodiment Manipulation with Embodiment Dreaming** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16728)* · [Paper](https://arxiv.org/abs/2611.16728) · [Project](https://egox-dream.github.io)<br>
  Yaru Niu et al. · Carnegie Mellon University; Bosch Center for Artificial Intelligence; The University of Texas at Arlington; +2 institutions
- <a id="paper-c779d5cf3d0fa882"></a>**Emergent Biological Capabilities in a Foundation Model for Molecular Interactions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14504)* · [Paper](https://arxiv.org/abs/2611.14504)<br>
  Adi Mashiach · Output Labs
- <a id="paper-8e35f8c8542e2d35"></a>**Entangle: Scaling Human-Video In-Context World-Action Models across Unseen Tasks and Contexts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28732)* · [Paper](https://arxiv.org/abs/2611.28732) · [Project](https://entangle-robotics.github.io/)<br>
  Chendong Xiang et al. · Tsinghua University; GensPI Technology; Motubrain
- <a id="paper-d3da834b254c9317"></a>**EnvLunch: The Environment as a Free Lunch for Learning to Interact** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33817)* · [Paper](https://arxiv.org/abs/2610.33817) · [Code](https://github.com/thinkwee/EnvLunch)<br>
  Wei Liu, Min Gao, Yali Du, Yulan He · King’s College London; Chongqing University; The Alan Turing Institute
- <a id="paper-b94cdf1ef715908d"></a>**EVAThink: Evidence Sufficiency-Guided Training for Adaptive Thinking in Video Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13907)* · [Paper](https://arxiv.org/abs/2611.13907) · [Code](https://github.com/ChangtiWu/EVAThink)<br>
  Changti Wu et al. · East China Normal University; Zhongguancun Academy; Huawei Technologies Co., Ltd
- <a id="paper-62c87da6c730bf4f"></a>**Every Token Needs Its Own Teacher: Multi-teacher Adaptive On-policy Self-distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40574)* · [Paper](https://arxiv.org/abs/2610.40574) · [Code](https://github.com/xingzhejun/MTA-OPSD)<br>
  Yifu Luo et al. · TU M¨unchen; Munich Center for Machine Learning (MCML); relAI – Konrad Zuse School of Excellence in Reliable AI; +4 institutions
- <a id="paper-042c74e7b6715132"></a>**Evidence-Based Credit Assignment for Search-Augmented Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23824)* · [Paper](https://arxiv.org/abs/2611.23824)<br>
  Wen Wang et al. · University of the Chinese Academy of Sciences; Tencent; Harbin Institute of Technology; +3 institutions
- <a id="paper-0936a971ec3760a5"></a>**EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24603)* · [Paper](https://arxiv.org/abs/2612.24603)<br>
  Junyi Bian et al. · HiThink Research; Beijing Jiaotong University
- <a id="paper-6c921d13d0b14a4e"></a>**Evolve on Graph: Self-Evolving Knowledge Graph Reasoning without Question Annotations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35598)* · [Paper](https://arxiv.org/abs/2610.35598) · [Project](https://szy5.github.io/EoG/) · [Code](https://github.com/Szy5/EoG) · [HF Model](https://huggingface.co/Bobzong/EoG)<br>
  Zongyuan Sun et al. · Beijing University of Posts and Telecommunications; University of Helsinki; University of Amsterdam; +1 institutions
- <a id="paper-d0a1aad7216e9e1d"></a>**Evolving in Thought Space: Training a Small Model at Test Time Unlocks Better Discoveries** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.06269)* · [Paper](https://arxiv.org/abs/2610.06269) · [Code](https://github.com/Human-Agent-Society/reef/tree/main/recipes/tttd/examples/guidance_ttt) · [Project](https://www.reefinfra.ai/docs/user-guide/recipes/guidance-ttt/)<br>
  Chonghe Jiang et al. · Massachusetts Institute of Technology; Hong Kong Polytechnic University; ByteDance Inc.; +6 institutions
- <a id="paper-de3179708b648cd0"></a>**EvoSearch: Self-Evolving Active Perception for Wide-Area Geospatial Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32214)* · [Paper](https://arxiv.org/abs/2611.32214)<br>
  Zhenghao Xie et al. · Wuhan University; Xidian University
- <a id="paper-5e2a4f63a427d2f6"></a>**EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29131)* · [Paper](https://arxiv.org/abs/2612.29131) · [Code](https://github.com/justLittleWhite/EvoSynth)<br>
  Yifan Zhou et al. · Shanghai Jiao Tong University; Zhejiang University; Tsinghua University; +1 institutions
- <a id="paper-1eea5402dc0791d9"></a>**Experience-Handoff Reinforcement Learning for Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16409)* · [Paper](https://arxiv.org/abs/2611.16409)<br>
  Doyoung Kim, Byeongguk Jeon, Kailin Zhang, Sherry Yang · New York University; KAIST AI
- <a id="r05"></a>**Explore More, Drift Less: Outcome-Only Reinforcement Learning Can Suffice for Long-Horizon Interactive Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/html/2609.01245v1)* · [Paper](https://arxiv.org/html/2609.01245v1)<br>
  Liming Pu et al.
- <a id="paper-687abc7b122b3288"></a>**False Frontiers: Diagnosing and Mitigating Co-Cheating in Self-Evolving Search Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39102)* · [Paper](https://arxiv.org/abs/2609.39102)<br>
  Meijia Chen et al. · Rutgers University; Independent Researcher; University of California, San Diego; +3 institutions
- <a id="paper-795331a5c91b086f"></a>**FC-SWE: Failure-Conditioned RL for Long-Horizon Software Engineering Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.07898)* · [Paper](https://arxiv.org/abs/2610.07898)<br>
  Jia Liufu et al. · NVIDIA; Tsinghua University
- <a id="paper-0438672b8928dd55"></a>**Fingerprints Run in the Family: Open-World Lineage Attribution of Generative Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36977)* · [Paper](https://arxiv.org/abs/2611.36977)<br>
  Tianle Chen et al. · Boston University; University of Southern California; University of Toronto; +1 institutions
- <a id="paper-7ceb2c220a1fd0c5"></a>**Flow Model Post-Training as Representation Distribution Matching** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16508)* · [Paper](https://arxiv.org/abs/2612.16508) · [Project](https://alan-lanfeng.github.io/FlowRDM-website/) · [Code](https://github.com/vita-epfl/FlowRDM) · [HF Model](https://huggingface.co/epfl-vita/flowrdm-weights)<br>
  Lan Feng et al. · EPFL; NVIDIA; KE:SAI; +1 institutions
- <a id="paper-2efc0e9b1e34ee65"></a>**Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37570)* · [Paper](https://arxiv.org/abs/2612.37570) · [Code](https://github.com/microsoft/FocalRL)<br>
  Shengda Fan et al. · Renmin University of China; Microsoft; Zhejiang University; +1 institutions
- <a id="paper-aff31c4fee36adb6"></a>**Follow the Gradient: Tracing Safety Degradation Back to Training Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37481)* · [Paper](https://arxiv.org/abs/2610.37481) · [Dataset](https://huggingface.co/datasets/DatologyAI/SafeTulu) · [Project](https://huggingface.co/spaces/DatologyAI/SafeTulu-Space)<br>
  Saket Reddy et al. · DatologyAI; University of Illinois Urbana-Champaign (UIUC)
- <a id="paper-20901685f24d7286"></a>**From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17179)* · [Paper](https://arxiv.org/abs/2612.17179) · [HF Model](https://huggingface.co/AI-Institute-BSC/CheckmateRTL-27B) · [HF Model](https://huggingface.co/AI-Institute-BSC/CheckmateRTL-9B) · [Dataset](https://huggingface.co/datasets/AI-Institute-BSC/SystemVerilog-Distill-86k) · [Dataset](https://huggingface.co/datasets/AI-Institute-BSC/SystemVerilog-RL-12k) · [Dataset](https://huggingface.co/datasets/AI-Institute-BSC/oss-cvdp-design-verification)<br>
  Cristian Gutierrez-Gomez et al. · Barcelona Supercomputing Center (BSC); Universitat Polit`ecnica de Catalunya (UPC)
- <a id="paper-eb9a1167c8c843ba"></a>**From Knowing to Judging Temporal Relations in Video LLM-as-a-Judge via Self-Generated Comparisons** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41711)* · [Paper](https://arxiv.org/abs/2611.41711) · [Code](https://github.com/kaist-cvml/temporal-judge)<br>
  Jiho Choi et al. · Graduate School of AI, KAIST, Republic of Korea
- <a id="paper-1f49cb35bcd03401"></a>**From Repositories to Training Environments: Scaling Long-Horizon Coding Agents with Environment Evolution Loop** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21152)* · [Paper](https://arxiv.org/abs/2611.21152) · [Project](https://github.com/IQuestLab/RepoFactory) · [Dataset](https://huggingface.co/datasets/IQuestLab/RepoFactory)<br>
  Yang Tian et al. · Beihang University; School of AI, Shanghai Jiao Tong University; IQuest Research
- <a id="paper-c0ad5817f1e56580"></a>**From Rewarding What Models Say to How They Think: Attention Process Reward Model for LLM Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30627)* · [Paper](https://arxiv.org/abs/2611.30627) · [Code](https://anonymous.4open.science/r/From-Rewarding-What-Models-Say-to-How-They-Think-6B27)<br>
  Kairong Han et al. · Zhejiang University; Noah’s Ark Lab, Huawei Technologies
- <a id="paper-339e82eef6e4a8b6"></a>**From Valid to Useful: Post-Verification Acquisition for Recursive Self-Improving Recommendation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04302)* · [Paper](https://arxiv.org/abs/2610.04302)<br>
  Tonmoy Hasan et al. · Nubank
- <a id="paper-8a78461123ac3465"></a>**From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05163)* · [Paper](https://arxiv.org/abs/2612.05163) · [Project](https://xpeng-robotics.github.io/EviPilot)<br>
  Zhe Hu et al. · The Hong Kong Polytechnic University; XPENG Robotics
- <a id="paper-98824c70837642db"></a>**Function-Space Temporal Self-Distillation for Policy Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19687)* · [Paper](https://arxiv.org/abs/2610.19687)<br>
  Aryan Das, Arnab Bhattacharya, Vinay Kumar Verma · Indian Institute of Technology Kanpur, India
- <a id="paper-9e7ca7a4acd54204"></a>**Game2Player: Scaling Gameplay Experience for Visual Agents through Environment-Player Co-Development** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24154)* · [Paper](https://arxiv.org/abs/2611.24154) · [Project](https://game2player.github.io) · [Code](https://github.com/game2player/Game2Player) · [HF Model](https://huggingface.co/game2player/Game2Player-4B) · [HF Model](https://huggingface.co/game2player/Game2Player-9B)<br>
  Xirui Jiang et al. · UIUC; UC Santa Barbara; Georgia Tech; +2 institutions
- <a id="paper-2cbbb03e450dcedc"></a>**Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35460)* · [Paper](https://arxiv.org/abs/2611.35460)<br>
  Jing Wang, Modi Jin, Shichao Chen · Nankai University; Institute of Automation, Chinese Academy of Sciences
- <a id="paper-c582e00c3cbd7fff"></a>**Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18397)* · [Paper](https://arxiv.org/abs/2611.18397) · [Project](https://mihoyo-gamer.github.io/) · [Code](https://github.com/RainBowLuoCS/Gamer)<br>
  Run Luo et al. · miHoYo Honkai AI R&D Team; National University of Singapore; Tsinghua University; +3 institutions
- <a id="paper-1d8725a644ef1a23"></a>**GameVerse: A Minute-Scale Gameplay Dataset for Long-Horizon Interactive World Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37257)* · [Paper](https://arxiv.org/abs/2610.37257) · [Project](https://kangverse.github.io/GameVerse/) · [Code](https://github.com/kangverse/GameVerse) · [Dataset](https://huggingface.co/datasets/Kangverse/GameVerse)<br>
  Kang He et al. · Alaya Lab; Shanghai Innovation Institute; School of Cyber Science and Engineering, Wuhan University; +1 institutions
- <a id="paper-08cd062f2af13d86"></a>**General progress substitutes for specific training data in language models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24844)* · [Paper](https://arxiv.org/abs/2611.24844) · [Code](https://github.com/Mapika/progress-substitutes-data)<br>
  Mark Marosi, Peter Antal · Budapest University of Technology and Economics (BME)
- <a id="paper-3c61df041ccddbc2"></a>**Generalized CycleGRPO for Fine-Grained Multimodal Understanding and Grounding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29552)* · [Paper](https://arxiv.org/abs/2610.29552) · [Project](https://devinxzhang.github.io/Generalized-CycleGRPO-Page/)<br>
  CycleGRPO Team · NUS; UCAS; NTU
- <a id="paper-095c522054e3f2f6"></a>**Geometric Decomposition of Reasoning Logic in Latent Spaces** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28819)* · [Paper](https://arxiv.org/abs/2612.28819) · [Code](https://github.com/Newiz430/Geometric-Decomposition)<br>
  Ziwen Zhao, Haowei He, Shuangyong Song, Menglin Yang · The Hong Kong University of Science and Technology (Guangzhou); Xingchen AGI Lab, China Telecom
- <a id="paper-958d0afce465805e"></a>**GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40739)* · [Paper](https://arxiv.org/abs/2611.40739) · [Project](https://open-gigaai.github.io/giga-world-policy/) · [Code](https://github.com/open-gigaai/giga-world-policy)<br>
  Angyuan Ma et al. · GigaAI; Tsinghua University
- <a id="paper-0e26d713cddeeaa8"></a>**GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44628)* · [Paper](https://arxiv.org/abs/2612.44628)<br>
  Jianlei Chang, Weiyu Guo, Xiangyu Xu · Xi’an Jiaotong University; AI2 Robotics; The Chinese University of Hong Kong
- <a id="paper-0b82946374e2d1ff"></a>**GRADS: Graph-Regulated Agentic Data Synthesis with Controllable Difficulty** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21167)* · [Paper](https://arxiv.org/abs/2610.21167)<br>
  Gaocheng Yang et al. · Johns Hopkins University; Nanjing University; Amazon
- <a id="paper-7745cc04cac1d0fe"></a>**Grounded Policy Learning for Computer Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04357)* · [Paper](https://arxiv.org/abs/2612.04357) · [Project](https://yanghyeonseo.github.io/grounded-policy-learning) · [Code](https://github.com/yanghyeonseo/GPL) · [Dataset](https://huggingface.co/datasets/yanghs1018/CUASense) · [Dataset](https://huggingface.co/datasets/yanghs1018/GPL-Data)<br>
  Hyunseo Yang, Byungwoo Jeon, Jinheon Baek, Jinwoo Shin · KAIST; Seoul National University
- <a id="paper-c4a481fb0af0b157"></a>**Group-Marginalized Self-Rewarding RL Drives Zero-Label Self-Evolving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36750)* · [Paper](https://arxiv.org/abs/2609.36750)<br>
  Yiming Wang et al. · Shanghai Jiao Tong University; Tencent
- <a id="paper-8a866e68afd32a18"></a>**Guarding with Judgment: Learning to Intervene for Multimodal Safety** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28849)* · [Paper](https://arxiv.org/abs/2611.28849) · [Code](https://github.com/UPwith-me/Judiact) · [Dataset](https://huggingface.co/datasets/Devin6666/JudiAct-Data) · [Dataset](https://huggingface.co/datasets/Devin6666/JudiBench)<br>
  Jipei He et al. · Renmin University of China
- <a id="paper-843cdbc0b49a3683"></a>**Harness Scaling for Generalizable Agentic Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29458)* · [Paper](https://arxiv.org/abs/2610.29458)<br>
  Fei Bai et al. · Gaoling School of Artificial Intelligence, Renmin University of China; IQuest Research; Beihang University
- <a id="paper-5f5acf0d296cb848"></a>**Harness-S: Learning from Sibling Harnesses for Generalizable Agent Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04277)* · [Paper](https://arxiv.org/abs/2611.04277) · [Code](https://github.com/DeepExperience/Harness-S)<br>
  Kangning Zhang et al. · Shanghai Jiao Tong University; Xiaohongshu Inc.; Zhongguancun Institute of Artificial Intelligence; +2 institutions
- <a id="paper-0182cce120aad869"></a>**HarnessRL: Co-Evolving Policies with a Just-in-Time Training Harness for Open-Ended RL** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26426)* · [Paper](https://arxiv.org/abs/2610.26426) · [Code](https://github.com/Tongyi-ConvAI/Qwen-Character/tree/main/HarnessRL)<br>
  Xiaoqiang Wang et al. · Alibaba Token Hub, Alibaba Group; Université de Montréal; Mila - Quebec AI Institute
- <a id="paper-9fc5b967c0ab4db3"></a>**HiBlock: Learning Hierarchical Block-Size Policy for Cross-Domain Generalisation in Diffusion Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47860)* · [Paper](https://arxiv.org/abs/2612.47860) · [Code](https://github.com/YanJiangJerry/Block-R1)<br>
  Yan Jiang, Yanran Tang, Ruihong Qiu, Zi Huang · The University of Queensland, Australia
- <a id="paper-990a9823b1d96f35"></a>**Hindsight Structured Advice Distillation: Steering Executor Agents with Advisors Trained on Their Failures and Task Characteristics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.13000)* · [Paper](https://arxiv.org/abs/2610.13000) · [Project](https://samaya.ai/blog/hindsight-structured-advice-distillation)<br>
  O. Ozan Koyluoglu · Samaya AI
- <a id="paper-9374f0f56752c820"></a>**HINT-WAM: Hindsight-Informed Training for World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24789)* · [Paper](https://arxiv.org/abs/2611.24789) · [Project](https://tuandattt.github.io/hintwam/)<br>
  Phuong Tuan Dat, Qi Li, Xinchao Wang · National University of Singapore
- <a id="paper-c4bbca0170796127"></a>**How Complete Must an Environment Be to Train a Capable GUI Agent?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23946)* · [Paper](https://arxiv.org/abs/2611.23946) · [Code](https://github.com/Hydr0pon1c/Mobilegym-lite)<br>
  Jingxing Wang et al. · Shanghai Jiao Tong University; OPPO Research Institute; Shanghai Innovation Institute
- <a id="paper-cfda014906c6609a"></a>**How Far Can Untrained Neural Networks Go in Anomaly Detection? From Tables to Pixels** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08136)* · [Paper](https://arxiv.org/abs/2611.08136) · [Code](https://github.com/ideal-lab-sejong/PRISM_T) · [Code](https://github.com/ideal-lab-sejong/PRISM_V)<br>
  Hyojun Yi, Geunyoung Kim, Hogeon Seo, Seunghyoung Ryu · Sejong University; Korea Atomic Energy Research Institute
- <a id="paper-a0d49b24cd3e2ace"></a>**How Much Does the Hint Matter? Scope Conditions for Hindsight Self-Distillation in Financial Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36082)* · [Paper](https://arxiv.org/abs/2610.36082) · [Code](https://github.com/johnnyhyu/fin-sd) · [Dataset](https://github.com/johnnyhyu/fin-sd/tree/main/data)<br>
  Johnny Yu, Cyril Gorlla · University of California, Berkeley; CTGT
- <a id="paper-aca7b2a32baad4d5"></a>**How Much Training-Inference Mismatch Can On-Policy Distillation Tolerate?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11450)* · [Paper](https://arxiv.org/abs/2611.11450) · [Code](https://github.com/benyucong/train-inference-mismatch-opd)<br>
  Cong Yu et al. · Aalto University; Nanyang Technological University; Independent; +3 institutions
- <a id="paper-256719986b6112ed"></a>**Human-Centered Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.43363)* · [Paper](https://arxiv.org/abs/2612.43363) · [Code](https://github.com/cuizhuyefei/LICORICE) · [Code](https://github.com/minerllabs/basalt-benchmark) · [Dataset](https://zenodo.org/records/8021960) · [Dataset](https://github.com/microsoft/NTT)<br>
  Stephanie Milani · Carnegie Mellon University
- <a id="paper-48d5ab7e8e8c0f56"></a>**HybridResearcher: Bridging the Structured-Unstructured Boundary for Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24899)* · [Paper](https://arxiv.org/abs/2610.24899)<br>
  Soyoung Yoon et al. · Seoul National University; University of California, Los Angeles; University of North Carolina at Chapel Hill; +2 institutions
- <a id="paper-1a53cbf9a09d98d5"></a>**I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21000)* · [Paper](https://arxiv.org/abs/2612.21000) · [Project](https://primorlee.github.io/I-WAM/) · [Code](https://github.com/primorLee/I-WAM) · [HF Model](https://huggingface.co/wenqqqq/I-WAM) · [Dataset](https://huggingface.co/datasets/wenqqqq/I-WAM)<br>
  Wenzhen Li et al. · University of Macau; The University of Hong Kong; The Hong Kong University of Science and Technology (GZ); +6 institutions
- <a id="paper-7078c1dd225e09e9"></a>**Ichnia: From General to Medical Deep Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34550)* · [Paper](https://arxiv.org/abs/2612.34550)<br>
  Changkai Ji et al. · Ant Group; Shenzhen University; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-b62cde245db5c0cf"></a>**IdeaScientist: Orchestrating Agents for Grounded Scientific Ideation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04074)* · [Paper](https://arxiv.org/abs/2610.04074) · [Code](https://github.com/jiarui-liu/IdeaScientist) · [Dataset](https://huggingface.co/datasets/Jerry999/SvalbardIdeaVault)<br>
  Jiarui Liu et al. · Carnegie Mellon University; Meta Reality Labs; FAIR at Meta; +5 institutions
- <a id="paper-cef96992efb6f737"></a>**Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11691)* · [Paper](https://arxiv.org/abs/2612.11691) · [Code](https://github.com/liyu2195/imitation-and-selection) · [Dataset](https://huggingface.co/datasets/liyu2195/imitation-and-selection)<br>
  Liang Yue et al. · University of Colorado Boulder
- <a id="paper-046b16e2c22fa7eb"></a>**Incentivizing Self-Learning in Large Language Models via Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39671)* · [Paper](https://arxiv.org/abs/2610.39671)<br>
  Lingkai Kong et al. · Shanghai AI Laboratory; Shanghai Jiao Tong University; MMLab, The Chinese University of Hong Kong; +2 institutions
- <a id="paper-c474fbc2967f22ed"></a>**Inherited, Not Invented: Tracing the Provenance of Wait in Reasoning Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30882)* · [Paper](https://arxiv.org/abs/2610.30882)<br>
  Zhizhuo Kou et al. · The Hong Kong University of Science and Technology; Peking University; Huawei Noah’s Ark Lab
- <a id="paper-56b7f8fbeac319da"></a>**InnovatorVL-v2: A Multimodal Large Language Model for Scientific Discovery and Industry** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21257)* · [Paper](https://arxiv.org/abs/2612.21257) · [Project](https://turturturturtur.github.io/innovatorVLv2/) · [Code](https://github.com/turturturturtur/InnovatorVL-v2-eval-harness) · [HF Model](https://huggingface.co/InnovatorLab/InnovatorVL-v2)<br>
  Tianle Niu et al. · School of Artificial Intelligence, Shanghai Jiao Tong University; DP Technology
- <a id="paper-52a7d4e980648d27"></a>**InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04415)* · [Paper](https://arxiv.org/abs/2612.04415) · [Project](https://insync-robotics.github.io/) · [Code](https://github.com/InSync-robotics/InSync)<br>
  Junwei Yu et al. · UC Berkeley; UCSF; Duke University
- <a id="paper-ac8626d0b39c368e"></a>**Interlock: From Local Correctness to Task Completion in Long-Horizon Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19686)* · [Paper](https://arxiv.org/abs/2610.19686)<br>
  Linji Hao et al. · Peking University; The Hong Kong University of Science and Technology (Guangzhou); Tsinghua University; +1 institutions
- <a id="paper-cc72c30d9bcb6da3"></a>**IQuest-Q1: Advancing Foundation Capabilities for Agentic CLI Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30949)* · [Paper](https://arxiv.org/abs/2610.30949) · [Code](https://github.com/IQuestLab/IQuest-Q1) · [HF Model](https://huggingface.co/IQuestLab/IQuest-Q1)<br>
  IQuest Research
- <a id="paper-57eed4a4a9dcbaa1"></a>**JEV-WAM: In-Context Learning from Human Ego Demonstrations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09104)* · [Paper](https://arxiv.org/abs/2612.09104) · [Project](https://primorlee.github.io/JEV-WAM/) · [Code](https://github.com/primorLee/JEV-WAM) · [HF Model](https://huggingface.co/wenqqqq/JEV-WAM) · [Dataset](https://huggingface.co/datasets/wenqqqq/JEV-WAM)<br>
  Wenzhen Li et al. · University of Macau; BYBOT Robotics; City University of Hong Kong; +13 institutions
- <a id="paper-a1207ffb5bc1d7f6"></a>**JevAgent: Bringing Decision Models into Agent Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26255)* · [Paper](https://arxiv.org/abs/2612.26255) · [Code](https://github.com/taoszhang/JevAgent) · [Dataset](https://huggingface.co/datasets/taoszhang/JevAgent-SFT) · [HF Model](https://huggingface.co/taoszhang/JevAgent-Base-27B) · [HF Model](https://huggingface.co/taoszhang/JevAgent-BALROG-Crafter-RL-27B)<br>
  Tao Zhang et al. · Institute of Automation, Chinese Academy of Sciences; University of the Chinese Academy of Sciences; Tencent; +1 institutions
- <a id="paper-8d7f564fd9f13e27"></a>**Judging the Justification: Decision Certificate Supervision for Generative Reward Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27528)* · [Paper](https://arxiv.org/abs/2610.27528) · [Code](https://github.com/UConn-DSIS/DeCert) · [HF Model](https://huggingface.co/gqbond/DeCert-Llama-3.1-8B)<br>
  Guiquan Sun, Bing Bai, Martin Renqiang Min, Dongjin Song · School of Computing, University of Connecticut; NEC Labs America
- <a id="paper-c5ab32674d99cad8"></a>**K2-Horizon: A Frontier Fleet of Open Source Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21003)* · [Paper](https://arxiv.org/abs/2611.21003) · [Project](https://ifm.ai/k2/) · [Code](https://github.com/ifm-ai/task-factory) · [HF Model](https://huggingface.co/IFM/K2-Horizon-375B-A23B) · [HF Model](https://huggingface.co/IFM/K2-Horizon-MoVA-36B-A4B) · [HF Model](https://huggingface.co/IFM/K2-Horizon-32B) · [HF Model](https://huggingface.co/IFM/K2-Horizon-7B) · [HF Model](https://huggingface.co/IFM/K2-Horizon-3.7B) · [HF Model](https://huggingface.co/IFM/K2-Horizon-0.9B)<br>
  K2 Team, Institute of Foundation Models · Institute of Foundation Models; Mohamed bin Zayed University of Artificial Intelligence
- <a id="paper-c329df7abcfe52a4"></a>**Knowing When to Teach: Learning from Teachable Prefixes in Multilingual Reasoning Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08179)* · [Paper](https://arxiv.org/abs/2611.08179)<br>
  Jaewon Cho et al. · KAIST; Korea University
- <a id="paper-b1b56960665af09f"></a>**Ladders of Thought: A Self-Evolving Curriculum of Progressively Simplified Reasoning Traces** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.25643)* · [Paper](https://arxiv.org/abs/2609.25643)<br>
  Minghui Liu et al. · University of Maryland, College Park; Capital One
- <a id="paper-ff790d2b9ae4b233"></a>**Language Models Learn to Improve Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23344)* · [Paper](https://arxiv.org/abs/2610.23344)<br>
  Minhua Lin et al. · The Pennsylvania State University; UC Santa Cruz; Emory University; +2 institutions
- <a id="paper-2f3d311456b5d7e6"></a>**Large Language Models as a Universal Searcher for Open-World Automated Machine Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12791)* · [Paper](https://arxiv.org/abs/2611.12791)<br>
  Yuxuan Hu et al. · Multimedia Laboratory (CUHK MMLab), The Chinese University of Hong Kong; Shenzhen Loop Area Institute
- <a id="gollum"></a>**Large language models as uncertainty-calibrated optimizers for experimental discovery** · *[Nature Machine Intelligence 2026](https://www.nature.com/articles/s42256-026-01283-z)* · [Paper](https://www.nature.com/articles/s42256-026-01283-z) · [Preprint](https://arxiv.org/abs/2504.06265) · [Code](https://github.com/schwallergroup/gollum)<br>
  Bojana Ranković, Ryan-Rhys Griffiths, Philippe Schwaller · École Polytechnique Fédérale de Lausanne (EPFL); NCCR Catalysis, EPFL; QuantumGreen
- <a id="paper-00073ad318ab8a97"></a>**Latent Feedback Is a Compute and Data Amplifier** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20404)* · [Paper](https://arxiv.org/abs/2611.20404) · [Code](https://github.com/ifm-ai/LoRM)<br>
  Benhao Huang et al. · Institute of Foundation Models; USC; CMU
- <a id="paper-6385c20038a2af2c"></a>**Latent Reasoning in Continuous Space for Unified Multimodal Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.42149)* · [Paper](https://arxiv.org/abs/2610.42149) · [Project](https://rootyjeon.github.io/larc-umm/) · [Code](https://github.com/rootyJeon/LARC)<br>
  Byungwoo Jeon et al. · KAIST; POSTECH; RLWRLD
- <a id="paper-9ebe9fdaf57b8348"></a>**Lazy Agents Answer Against Their Own Beliefs: Reinforcement Learning with Verifiable Beliefs Teaches Them to Act on What They Believe** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32884)* · [Paper](https://arxiv.org/abs/2611.32884) · [Code](https://github.com/declare-lab/RLVB)<br>
  Richmond Sin Jing Xuan, Peilin Feng, Wenbin Wang, Soujanya Poria · DeCLaRe Lab, Nanyang Technological University
- <a id="paper-a97c1f5a709e4de6"></a>**Lean4AgenticRL: Advancing Agentic RL with Verifiable Multi-level Process Rewards** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22448)* · [Paper](https://arxiv.org/abs/2610.22448) · [Code](https://github.com/RickySkywalker/Lean4AgenticRL) · [HF Model](https://huggingface.co/amazon/LAR-27B)<br>
  Ruida Wang, Gerald Friedland, Tong Zhang, Chris Kong · Amazon Web Services; University of Illinois Urbana-Champaign
- <a id="paper-44d308ca6f63a0d7"></a>**LeanPRM: Lean-Grounded Process Supervision for Natural Language Proof Verification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17697)* · [Paper](https://arxiv.org/abs/2610.17697) · [Project](https://rlafuente.com/lean-prm) · [Code](https://github.com/pavelslab-nyu/LeanPRM) · [Dataset](https://huggingface.co/datasets/pavelslab-nyu/LeanPRM/tree/main/data) · [Dataset](https://huggingface.co/datasets/pavelslab-nyu/LeanPRM/tree/main/benchmark)<br>
  Rodney Lafuente-Mercado et al. · University of Texas at Austin; University of California, Los Angeles; New York University
- <a id="paper-d4fe7765fbc0a061"></a>**LeanWAM: Lean Imagination for Efficient World Action Model Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02077)* · [Paper](https://arxiv.org/abs/2612.02077) · [Code](https://github.com/Lexie-YU/LeanWAM)<br>
  Ruonan Yu et al. · National University of Singapore; Peking University; School of Artificial Intelligence, Shanghai Jiao Tong University
- <a id="paper-56ebfe7910628572"></a>**Learning and Reasoning with Geometry: How Generation Helps Spatial Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36022)* · [Paper](https://arxiv.org/abs/2610.36022) · [Code](https://github.com/hku-sail/GeoUG)<br>
  Rui Yang et al. · The University of Hong Kong; Shanghai Jiao Tong University; ByteDance Seed
- <a id="paper-1538c271a7ea9004"></a>**Learning at the Frontier: Targeted Reinforcement Learning for Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39101)* · [Paper](https://arxiv.org/abs/2612.39101)<br>
  Can Wang et al. · Shandong Key Laboratory of Digital Service Computing Tech- nology and Systems; Alibaba Token Hub; National University of Singapore; +1 institutions
- <a id="paper-4315d7613d2afdcd"></a>**Learning to Act with World Models by Valuing What Comes Next** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12200)* · [Paper](https://arxiv.org/abs/2611.12200)<br>
  Chenghao Gao et al. · Department of Statistics and Data Science, National University of Singapore; Department of Statistics and Data Science, University of California, Los Angeles; Department of Data Science, Fudan University
- <a id="paper-ffeee0b60854b8b7"></a>**Learning to Evolve: Skill-Policy Co-Evolution for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32082)* · [Paper](https://arxiv.org/abs/2612.32082)<br>
  Xingyuan Hua, Sheng Yue, Yuyao Wang, Ju Ren · Department of Computer Science and Technology, Tsinghua University; School of Cyber Science and Technology, Sun Yat-sen University; Institute of Medical Technology and National Biomedical Imaging Center, Peking University
- <a id="paper-b485290c1353d980"></a>**Learning to Persist in Visual Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36436)* · [Paper](https://arxiv.org/abs/2611.36436) · [Code](https://github.com/Gabesarch/persistent-exploration) · [Dataset](https://huggingface.co/datasets/gsarch/Persistent-Exploration-RL-Data) · [HF Model](https://huggingface.co/gsarch/Persistent-Exploration-Qwen3VLi) · [HF Model](https://huggingface.co/gsarch/Persistent-Exploration-Gemma4-E4B)<br>
  Gabriel Sarch et al. · Princeton University; Carnegie Mellon University
- <a id="paper-58da2f868708ecf1"></a>**Learning to Reason over Long-Horizon Personal Visual Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15482)* · [Paper](https://arxiv.org/abs/2612.15482) · [Project](https://thaoshibe.github.io/multimodal-personal-agent/) · [Dataset](https://huggingface.co/datasets/thaoshibe/YFCC100M-Albums)<br>
  Thao Nguyen et al. · University of Wisconsin–Madison; Johns Hopkins University; University of California, Berkeley; +1 institutions
- <a id="paper-bc757bb51b5cc488"></a>**Learning to Think and Explore in 3D World** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21783)* · [Paper](https://arxiv.org/abs/2610.21783) · [Project](https://williamium3000.github.io/act3d/)<br>
  Yijiang Li, Bingyang Wang, Nuno Vasconcelos · University of California San Diego; Georgia Institute of Technology
- <a id="paper-0cf18f180d63c3e4"></a>**Learning What to Investigate Next: Meta-Reasoning for Long-Horizon Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.02525)* · [Paper](https://arxiv.org/abs/2610.02525)<br>
  Ankur Samanta et al. · Meta AI; Columbia University; Tel Aviv University
- <a id="paper-737df8e979740f6f"></a>**LegoEnv: Self-Evolving Agentic Environments via Modular Recombination** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01834)* · [Paper](https://arxiv.org/abs/2611.01834) · [Code](https://github.com/JazyJiang/LegoEnv)<br>
  Zhuosong Jiang et al. · National University of Singapore; Peking University; University of California, Santa Cruz; +3 institutions
- <a id="paper-630f924866ad4ff0"></a>**LegoReview: Scaling Code Review Data with Verification from Pull Request Histories** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00862)* · [Paper](https://arxiv.org/abs/2612.00862) · [Code](https://github.com/LegoX/LegoReview)<br>
  Ruoyu Wang et al. · NTU; Huawei Technologies; HKU
- <a id="paper-dce9a5430d0aaa03"></a>**LIFE-VLR: Revisiting Formation, Evolution, and Readout in Visual Latent Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39353)* · [Paper](https://arxiv.org/abs/2611.39353) · [Code](https://github.com/Sammy20207109/LIFE-VLR)<br>
  Hangui Lin et al. · Shadoweave; University of Trento; Shanghai Jiao Tong University; +2 institutions
- <a id="paper-e21cd52b8c146f1e"></a>**LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42984)* · [Paper](https://arxiv.org/abs/2612.42984)<br>
  Hejian Sang, Yuanda Xu, Zhengze Zhou, Zhichen Zeng · RadixArk; Princeton University; Cornell University
- <a id="paper-4233bb8964c2ec5a"></a>**LLMs Memorize Their Own Hallucinations During Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26863)* · [Paper](https://arxiv.org/abs/2611.26863)<br>
  Anirudh Atmakuru, Tanya Goyal · Cornell University
- <a id="paper-42372dd06f6faea0"></a>**LOGOS v1.5: Integrating Scientific and Natural Languages in a Unified Foundation Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37338)* · [Paper](https://arxiv.org/abs/2612.37338) · [HF Model](https://huggingface.co/LOGOS-Hub/LOGOSv1.5)<br>
  Yurou Liu et al. · Alibaba Token Hub, Alibaba Group; Gaoling School of Artificial Intelligence, Renmin University of China; Token Foundry
- <a id="paper-b0dc784b9dabbfb0"></a>**LogT: Logically Think with Images for Visual Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19200)* · [Paper](https://arxiv.org/abs/2611.19200)<br>
  Yanjun Fu et al. · Meta Superintelligence Labs (MSL); University of Maryland
- <a id="paper-fcce4784f34771ef"></a>**Long-MDR: Long-Context Reinforcement Learning for Multimodal Deep-Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.05195)* · [Paper](https://arxiv.org/abs/2610.05195)<br>
  Tang On Tai, Huanyao Zhang, Jiepeng Zhou, Wentao Zhang · The Hong Kong University of Science and Technology (HKUST); Peking University; The Hong Kong University of Science and Technology (Guangzhou)
- <a id="paper-5bbe00180687e642"></a>**LongZero: Enhancing Long-Context Reasoning in LLMs from Zero Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30132)* · [Paper](https://arxiv.org/abs/2610.30132) · [Code](https://github.com/zhennan1/LongZero) · [Dataset](https://huggingface.co/datasets/zhennan1/LongZero)<br>
  Zhennan Wan, Jianfei Chen · Dept. of Comp. Sci. and Tech.; Institute for AI; BNRist Center; +3 institutions
- <a id="paper-f90412399208cb09"></a>**Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15943)* · [Paper](https://arxiv.org/abs/2612.15943) · [Project](https://amirabaskohi.github.io/PLAR/) · [Code](https://github.com/AmirAbaskohi/PLAR) · [HF Model](https://huggingface.co/AmirhosseinAbaskohi/PLAR-Qwen3-VL-4B-Thinking)<br>
  Amirhossein Abaskohi et al. · The University of British Columbia; Microsoft Research
- <a id="paper-0f4c9ad3f82cdbc1"></a>**LossSlice: Decoupling Context Access from Token Updates in Shared-KV Transformers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46746)* · [Paper](https://arxiv.org/abs/2612.46746) · [Code](https://github.com/ACEEE-1222/LossSlice) · [Project](https://aceee-1222.github.io/LossSlice/)<br>
  Zhiyi Hong et al. · Soochow University; Meta-Stone (Pinghu) Co., Ltd.
- <a id="paper-7d56b4e1e24a988f"></a>**Loupe: Reinforcing Knowledge-Intensive Video Generation Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31895)* · [Paper](https://arxiv.org/abs/2611.31895) · [Project](https://zengkaiya.github.io/Loupe/)<br>
  Kai Zeng et al. · DP Technology; PKU; USTC; +4 institutions
- <a id="paper-f7d2b5c018e42411"></a>**M3OPD-Reasoner: An Open Recipe for Post-Training Multimodal Reasoning with Multi-Teacher On-Policy Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23034)* · [Paper](https://arxiv.org/abs/2611.23034) · [Project](https://ngquangtrung57.github.io/m3opd-reasoner-page/) · [Code](https://github.com/ngquangtrung57/M3OPD-Reasoner) · [Dataset](https://huggingface.co/datasets/ngqtrung/M3OPD-SFT-1.35M) · [Dataset](https://huggingface.co/datasets/ngqtrung/M3OPD-RL-193K) · [HF Model](https://huggingface.co/ngqtrung/M3OPD-Reasoner-9B)<br>
  Nguyen Quang Trung et al. · A*STAR; VinUniversity
- <a id="paper-80a6c186c3bfe07b"></a>**Making Self-Play Generalize for LLM Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09570)* · [Paper](https://arxiv.org/abs/2612.09570)<br>
  Xiaoxian Duan · Institute of Automation, Chinese Academy of Sciences; Zhongguancun Academy
- <a id="paper-46dc52af581ae1f5"></a>**Manifold Pretraining Engineering: Right Geometry, Right Time, Right Place** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38504)* · [Paper](https://arxiv.org/abs/2611.38504) · [Code](https://github.com/yihuaihong/manifolds) · [HF Model](https://huggingface.co/YihuaiHong/manifold-pretraining-engineering) · [Project](https://yihuaihong.github.io/manifolds/)<br>
  Yihuai Hong, Hanxi Ma, Chen Zhao · New York University; NYU Shanghai; Peking University
- <a id="paper-3076f0f03bafcc20"></a>**ManyUp: Multi-View Any Feature Upsampling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10935)* · [Paper](https://arxiv.org/abs/2612.10935) · [Project](https://cvlab-kaist.github.io/ManyUp)<br>
  Hyeonseo Yu et al. · KAIST AI
- <a id="paper-6493f0b04ba0c171"></a>**MatVerse: A Foundation Model for Materials Science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25651)* · [Paper](https://arxiv.org/abs/2611.25651)<br>
  Xuanyu Zhu et al. · Suzhou Laboratory; Shanghai Artificial Intelligence Laboratory; Shanghai Jiao Tong University; +3 institutions
- <a id="paper-53ea89e24fc72d51"></a>**MedTrace: Step-Verifiable Data and Reinforcement Learning for Medical Image Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36561)* · [Paper](https://arxiv.org/abs/2612.36561) · [Project](https://csyifan.github.io/medtrace/) · [Code](https://github.com/csyifan/medtrace) · [HF Model](https://huggingface.co/lyfcan/MedTrace-9B)<br>
  Yifan Lu et al. · Mohamed bin Zayed University of Artificial Intelligence (MBZUAI)
- <a id="paper-07ae5adf14031356"></a>**MELD: Recursive Self-Improvement via Hierarchical Coordination for Multi-Agent Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24454)* · [Paper](https://arxiv.org/abs/2610.24454)<br>
  Sizhe Tang, Zuyuan Zhang, Zeyu Fang, Tian Lan · George Washington University
- <a id="paper-62743b7a0eb619b4"></a>**Memory Self-Play: Self-Evolving Memory Agents That Learn from Raw Conversations Alone** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.43997)* · [Paper](https://arxiv.org/abs/2612.43997) · [Code](https://github.com/ahmedehabb/memory-self-play)<br>
  Ahmed Bahloul et al. · Technical University of Munich; LMU Munich; Munich Cen-
ter for Machine Learning; +5 institutions
- <a id="paper-105fd766962fd0d7"></a>**MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16918)* · [Paper](https://arxiv.org/abs/2612.16918) · [Project](https://weiyu0726.github.io/midivla/)<br>
  Weiyu Zhao et al. · Harbin Institute of Technology; S-Lab, Nanyang Technological University; Shandong University; +2 institutions
- <a id="paper-293c65a408f3e5e2"></a>**MinCPSD: Distillation of a Black-Box Model into a Thinking Model with Minimal Contrastive On-Policy Self-Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17933)* · [Paper](https://arxiv.org/abs/2612.17933) · [Code](https://github.com/jimmylihui/MinCPSD) · [Dataset](https://huggingface.co/datasets/Jiahuili/MinCPSD)<br>
  Jiahui Li, Chenxu Zhang, Jin Lu, Fei Dou · University of Georgia; Imperial College London
- <a id="paper-62d75eaf1a9fd89d"></a>**Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07676)* · [Paper](https://arxiv.org/abs/2612.07676) · [Code](https://github.com/TheKingOfFPS/MinRSI) · [HF Model](https://huggingface.co/YuxiangLu/MinRSI-1.5B)<br>
  Yuxiang Lu et al. · Northeast Normal University; University of Macau; Southwestern University of Finance and Economics; +1 institutions
- <a id="paper-3f1c5327d78a153b"></a>**MiniMax-M4: Scaling Model Intelligence Under Compute Constraints** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11484)* · [Paper](https://arxiv.org/abs/2612.11484) · [Project](https://github.com/MiniMax-AI/MiniMax-M4) · [Code](https://github.com/MiniMax-AI/Research)<br>
  MiniMax
- <a id="paper-03627392f7accc23"></a>**MLExpert: Towards a Generalist Agentic Model for Autonomous Machine Learning Engineering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22344)* · [Paper](https://arxiv.org/abs/2610.22344) · [Code](https://github.com/InternScience/MLExpert) · [HF Model](https://huggingface.co/InternScience/MLExpert)<br>
  Shangheng Du et al. · East China Normal University; Shanghai Artificial Intelligence Laboratory
- <a id="paper-705299c2643367d8"></a>**MM-DataLoop: Closing the Data-Side Loop for Recursive Self-Improvement in MLLM Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29254)* · [Paper](https://arxiv.org/abs/2611.29254)<br>
  Likang Peng et al. · Alibaba Group
- <a id="paper-5930117b118efa8e"></a>**MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05121)* · [Paper](https://arxiv.org/abs/2612.05121)<br>
  Huawei Cloud Post-Training Team · Huawei Cloud
- <a id="paper-080ac6ed1ce6901d"></a>**MMVistaReason: Toward Open-Data and Post-Training Recipes for Multimodal Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.01352)* · [Paper](https://arxiv.org/abs/2610.01352) · [Code](https://github.com/JackieForest/MMVistaReason) · [Dataset](https://huggingface.co/datasets/JackieLin0123/MMVistaReason-SFT-528K) · [Dataset](https://huggingface.co/datasets/JackieLin0123/MMVistaReason-RL-63K)<br>
  Juekai Lin et al. · Zhejiang University; Ant Group, AFu Team; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-d1c42af38066e9fe"></a>**MobileLLM-R2: Advancing On-Device Language Models from Reasoning to Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39870)* · [Paper](https://arxiv.org/abs/2611.39870) · [Project](https://facebookresearch.github.io/MobileLLM/R2/) · [HF Model](https://huggingface.co/facebook/MobileLLM-R2-2.5B)<br>
  Changsheng Zhao et al. · Meta AI
- <a id="paper-1399841de872bd05"></a>**More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of Privileged On-Policy Distillation for Retrieval-Augmented Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36826)* · [Paper](https://arxiv.org/abs/2611.36826)<br>
  Shaoping Huang et al. · School of Advanced Interdisciplinary Sciences, University of Chinese Academy of Sciences; The Key Laboratory of Cognition and Decision Intelligence for Complex Systems, Institute of Automation, Chinese Academy of Sciences; School of Artificial Intelligence, University of Chinese Academy of Sciences
- <a id="paper-e2843f98db0b548f"></a>**More: Mode-Optimized Reasoning with Self-Adaptive Effort for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33684)* · [Paper](https://arxiv.org/abs/2610.33684)<br>
  Dianxing Shi, Dingjie Fu, Tianyu Lei, Wangjie Qiu · Beihang University; Huazhong University of Technology
- <a id="paper-8d74348812691b20"></a>**Multi-Token Prediction Done Right** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38331)* · [Paper](https://arxiv.org/abs/2610.38331) · [Code](https://github.com/JaydenTeoh/Soft-MTP)<br>
  Jayden Teoh · MIT
- <a id="paper-df707a31e6bb4d3b"></a>**Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.48151)* · [Paper](https://arxiv.org/abs/2612.48151)<br>
  Kishan Panaganti, Zixun Huang, Haitao Mi, Leowei Liang · Tencent Hunyuan; University of Pennsylvania
- <a id="paper-572a65a52169b4df"></a>**MultiAgent-OPD: End-to-End Training of Hierarchical Multi-Agent Systems with On-Policy Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23234)* · [Paper](https://arxiv.org/abs/2610.23234)<br>
  Yuhan Sun et al. · Alibaba Group; Zhejiang University
- <a id="paper-944d13815486272b"></a>**Multiscale Policy Optimization for Long-Horizon LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35013)* · [Paper](https://arxiv.org/abs/2610.35013)<br>
  Tao Ren et al. · Peking University; IQuest Research; Tsinghua University; +3 institutions
- <a id="paper-2d09cb91206e5f2c"></a>**Muse Glimmer 30B: An On-Device Agentic Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24628)* · [Paper](https://arxiv.org/abs/2610.24628) · [HF Model](https://huggingface.co/meta-models/Muse-Glimmer-30B)<br>
  Muse Glimmer team et al. · Meta Superintelligence Labs
- <a id="paper-f2d49208f39c3a48"></a>**My FAULT: Self-Diagnosis as Credit Assignment in Self-Evolving Agentic Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.01161)* · [Paper](https://arxiv.org/abs/2610.01161)<br>
  Yihua Zhu et al. · Alibaba Group; Kyoto University; NII LLMC; +6 institutions
- <a id="paper-b656290d4d840e03"></a>**MySAM: Inverting Any Object Identity into the Prompt Space of SAM3** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01964)* · [Paper](https://arxiv.org/abs/2612.01964) · [Project](https://vrg.fel.cvut.cz/MySAM/) · [Code](https://github.com/TilemahosAravanis/MySAM)<br>
  Tilemachos Aravanis, Bill Psomas, Giorgos Kordopatis-Zilos, Giorgos Tolias · Czech Technical University in Prague
- <a id="paper-d59563664f095253"></a>**Native-RUA: Learning to Use Robots Beyond Action Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28879)* · [Paper](https://arxiv.org/abs/2612.28879) · [Code](https://github.com/WZDTHU/NativeRUA) · [HF Model](https://huggingface.co/Good-Fellow/NativeRUA-9B-RoboDojo)<br>
  Zidong Wang et al. · Riemann Dynamics; CUHK; SJTU; +2 institutions
- <a id="paper-4293f880fbaead8b"></a>**NavBrain-VLN: A Self-Evolving and Collaborative System for Vision-Language Navigation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05398)* · [Paper](https://arxiv.org/abs/2612.05398)<br>
  Navbrain Team · XYZ Embodied AI
- <a id="paper-22b68e5eba1bc8d3"></a>**Negative-Only Policy Optimization for One-Sided Verifiable Rewards** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17287)* · [Paper](https://arxiv.org/abs/2611.17287)<br>
  Jiacheng Xu et al. · Nanyang Technological University, Singapore; Skywork AI
- <a id="paper-eb317d1c6ad31858"></a>**NEST: Uncovering and Nesting Unknown Objects in Open-World Object Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32981)* · [Paper](https://arxiv.org/abs/2611.32981) · [Code](https://github.com/TUM-AVS/NEST)<br>
  Yuchen Zhang, Yuan Gao, Sebastian Schmidt, Johannes Betz · Technical University of Munich, Germany
- <a id="paper-2a2a7739e5b8bc18"></a>**Nesterov Policy Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41057)* · [Paper](https://arxiv.org/abs/2612.41057) · [Code](https://github.com/callsys/NPO)<br>
  Yuzhong Zhao et al. · Microsoft Research
- <a id="paper-3cdcdbde0869dd34"></a>**Not All Teachers Are Reachable: A Statistical Manifold View of On-Policy Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11322)* · [Paper](https://arxiv.org/abs/2612.11322) · [Code](https://github.com/Jmh0527/Not-All-Teachers-Are-Reachable)<br>
  Mohan Jing et al. · ZTE Corporation
- <a id="paper-d88ff6dac694541c"></a>**O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06478)* · [Paper](https://arxiv.org/abs/2612.06478) · [Project](https://o-jat.github.io/) · [Code](https://github.com/o-jat/O-JAT)<br>
  Qi Long et al. · Carnegie Mellon University; University of Illinois Urbana-Champaign; Griffith University
- <a id="paper-c91ccfd7bf2ad24e"></a>**Off-Policy Hindsight Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08251)* · [Paper](https://arxiv.org/abs/2612.08251)<br>
  Sarthak Harne, Yash Pandya, Akshay Nambi · Microsoft Research
- <a id="paper-e217d1cf8856cc3b"></a>**On the Generalization Limitation of On-Policy Distillation for Post-RL Consolidation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05609)* · [Paper](https://arxiv.org/abs/2611.05609)<br>
  Yichen Wang et al. · University of Chicago; Duke University; UIUC; +2 institutions
- <a id="paper-96a9afe092f1b9ca"></a>**On-Policy Self-Distillation with Teacher Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38637)* · [Paper](https://arxiv.org/abs/2610.38637)<br>
  Shufan Shen et al. · State Key Lab. of AI Safety, Institute of Computing Technology, Chinese Academy of Sciences; University of Chinese Academy of Sciences; Meituan
- <a id="paper-15ebd2f0c38c3b18"></a>**OneSearch-VL: Unified Multimodal Deep Research Agent for Image and Video** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.12419)* · [Paper](https://arxiv.org/abs/2610.12419) · [Code](https://github.com/appletea233/OneSearch-VL) · [HF Model](https://huggingface.co/OneSearch-VL/OneSearch-VL-8B) · [Dataset](https://huggingface.co/datasets/OneSearch-VL/OneSearch-VL-SFT-110K) · [Dataset](https://huggingface.co/datasets/OneSearch-VL/OneSearch-VL-RL-10K) · [Dataset](https://huggingface.co/datasets/OneSearch-VL/OneSearch-MI-Bench) · [Dataset](https://huggingface.co/datasets/OneSearch-VL/OneSearch-Video-Bench)<br>
  Hongyu Li et al. · BUAA; CUHK; NTU; +2 institutions
- <a id="paper-397ec68d1b530d3c"></a>**Online Dense Reinforcement Learning with Planning-Grounding Agent for UI Navigation on Live IOS Apps** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39264)* · [Paper](https://arxiv.org/abs/2610.39264)<br>
  Peitong Duan et al. · Apple
- <a id="paper-c65d52fece44886a"></a>**Open-HumanScale: An Open Recipe for Scaling Human and Robot Experience for Embodied Foundation Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06817)* · [Paper](https://arxiv.org/abs/2611.06817) · [Project](https://dagroup-pku.github.io/open-humanwam/) · [Code](https://github.com/DAGroup-PKU/HumanNet/tree/Open-HumanWAM) · [Dataset](https://huggingface.co/datasets/DAGroup-PKU/Open-HumanWAM-50K)<br>
  Juncheng Ma et al. · PKU; NUS; MIT; +2 institutions
- <a id="paper-5cd21cf2f4972a8f"></a>**Open-OmniCoach: Evidence-Enhanced Trajectory Learning for Omni Video Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31891)* · [Paper](https://arxiv.org/abs/2611.31891) · [Project](https://open-omnicoach.github.io) · [Code](https://github.com/Open-OmniCoach/omnicoach) · [Dataset](https://huggingface.co/datasets/Open-OmniCoach/OmniCoach-240K) · [HF Model](https://huggingface.co/Open-OmniCoach/Open-OmniAgent-30B-A3B) · [HF Model](https://huggingface.co/Open-OmniCoach/Open-OmniAgent-7B)<br>
  Weisong Liu et al. · ByteDance; Institute of Automation, Chinese Academy of Sciences (CASIA)
- <a id="paper-270eaf07b93973c2"></a>**OpenESM: Energy-Steered Models Are Scalable Foundation Learners** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33005)* · [Paper](https://arxiv.org/abs/2610.33005) · [Code](https://github.com/datamllab/OpenEBFM) · [HF Model](https://huggingface.co/guan-wang/EBFM-DCLM-160M)<br>
  Yuan Pu et al. · Shanghai Artificial Intelligence Laboratory
- <a id="paper-902f6f227d01e7cf"></a>**Optio-Audio-Jev: An Open, Truly Unified Interface for Audio Decisions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04027)* · [Paper](https://arxiv.org/abs/2612.04027) · [Code](https://github.com/idiap/optio-audio-jev) · [HF Model](https://huggingface.co/idiap/Optio-Qwen2-Audio-7B) · [HF Model](https://huggingface.co/idiap/Optio-Qwen3-Omni-30B-A3B)<br>
  Sergio Burdisso et al. · Idiap Research Institute; EPFL; Centro de Investigación en Matemáticas (CIMAT); +1 institutions
- <a id="paper-56378c0ed7257623"></a>**Order-Only On-Policy Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02112)* · [Paper](https://arxiv.org/abs/2611.02112)<br>
  Guangzeng Han, Yu Wu, Xiaolei Huang · University of Memphis; University of Missouri
- <a id="paper-f4b9da5ce572e7fa"></a>**OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13675)* · [Paper](https://arxiv.org/abs/2612.13675) · [Project](https://zyy182.github.io/OSCP) · [Code](https://github.com/zyy182/OSCP) · [HF Model](https://huggingface.co/yaoyinZhang/OSCP-Qwen2.5-7B-Instruct-ALFWorld) · [HF Model](https://huggingface.co/yaoyinZhang/OSCP-Qwen2.5-7B-Instruct-WebShop)<br>
  Yaoyin Zhang et al. · StepFun; Fudan University; University of Hong Kong
- <a id="paper-ffac47df9ca0b820"></a>**PaperCritic: Training AI Reviewers to Assess the Soundness of Papers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17834)* · [Paper](https://arxiv.org/abs/2611.17834)<br>
  Hyun Ryu et al. · KAIST AI; Carnegie Mellon University Language Technologies Institute; LG AI Research
- <a id="paper-83274093168ecd62"></a>**PaperTrail: Learning to Conduct Scientific Inquiry through Evidence-Grounded Tool Use** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34765)* · [Paper](https://arxiv.org/abs/2612.34765)<br>
  Xuan Dong et al. · Harbin Institute of Technology, Harbin, China; Tongji University, Shanghai, China
- <a id="paper-75eeeb130b15e1f6"></a>**PAR: Progress-Aligned Recurrence for Length Generalization in State Tracking** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27628)* · [Paper](https://arxiv.org/abs/2610.27628)<br>
  Pan Wang et al. · Ant International; National University of Singapore
- <a id="paper-b489367d0862d8cb"></a>**ParaAgent: Reinforcing Parallel Acting in Open-World Tool Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33618)* · [Paper](https://arxiv.org/abs/2609.33618) · [Code](https://github.com/yueshengbin/paraagent) · [Dataset](https://huggingface.co/datasets/ShengbinYue/paraagent-sft) · [Dataset](https://huggingface.co/datasets/ShengbinYue/paraagent-rl) · [Dataset](https://huggingface.co/datasets/ShengbinYue/ToolEnv-sft) · [HF Model](https://huggingface.co/ShengbinYue/ToolEnv-14B)<br>
  Shengbin Yue et al. · Fudan University; Shanghai Innovation Institute; University of Edinburgh; +3 institutions
- <a id="paper-89ab355a3194969f"></a>**PAT: A Local Physical Agent That Teaches Its Own VLA** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04896)* · [Paper](https://arxiv.org/abs/2612.04896) · [Project](https://lukelin-web.github.io/pat-website/)<br>
  Juyi Lin et al. · Northeastern University; The Chinese University of Hong Kong; University of Georgia; +1 institutions
- <a id="paper-cf67f6814df5ecd8"></a>**PhysOPSD: Code as Privilege for Physically Plausible Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12411)* · [Paper](https://arxiv.org/abs/2611.12411) · [Project](https://haroldchen19.github.io/PhysOPSD-site) · [Code](https://github.com/aigc3d/PhysOPSD)<br>
  Harold Haodong Chen et al. · HKUST; Alibaba Token Hub, Alibaba Group
- <a id="paper-6ef8d8194ead901e"></a>**PIPETTE: Prompt Injection Purple-Teaming for Robust LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24362)* · [Paper](https://arxiv.org/abs/2611.24362)<br>
  Lipeng He, Yihan Wang, Jiawen Zhang, N. Asokan · University of Waterloo; Zhejiang University; KTH Royal Institute of Technology
- <a id="paper-eab11297c2244b9f"></a>**Plans, Not Positions: Discrete Step Codes as Compact, Editable Text Latents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34680)* · [Paper](https://arxiv.org/abs/2612.34680) · [Project](https://mhtjsh.github.io/plans-not-positions/)<br>
  Mohit Joshi, Soumyadeep Nag, Vasu Sharma, Amit Sheth · Indian AI Research Organisation; Bubbllabs; Indian Statistical Institute; +1 institutions
- <a id="paper-cd3e9c2692635184"></a>**Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.23707)* · [Paper](https://arxiv.org/abs/2612.23707) · [Code](https://github.com/facebookresearch/parry)<br>
  Mickel Liu et al. · FAIR at Meta; University of Washington
- <a id="paper-e6844996346f5f9c"></a>**PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37942)* · [Paper](https://arxiv.org/abs/2611.37942) · [Code](https://github.com/dualverse-ai/pocketrl) · [Project](https://dualverse-ai.github.io/pocketrl/) · [HF Model](https://huggingface.co/stephenchungmh/pocketrl/tree/main/PocketRL-7B)<br>
  Stephen Chung, Wenyu Du · DualverseAI
- <a id="paper-a5a3f68ee75f5e79"></a>**Polyphase Looped Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39608)* · [Paper](https://arxiv.org/abs/2612.39608) · [Project](https://github.com/ndrsn0208/Polyphase-Looped-Language-Models)<br>
  Zekun Wang et al. · Georgia Institute of Technology; Rutgers University; Case Western Reserve University; +1 institutions
- <a id="paper-42c099672148be7f"></a>**POSEIDON: Scaling Training Environments for Scientific Agents from Code Repositories** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32448)* · [Paper](https://arxiv.org/abs/2610.32448)<br>
  Qifan Zhang et al. · The Hong Kong University of Science and Technology (Guangzhou); Hunyuan Team, Tencent
- <a id="paper-7317f98d13de8d81"></a>**Predict the Product, Not the Observation: Product-Level World Models for Coding Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04946)* · [Paper](https://arxiv.org/abs/2612.04946) · [Code](https://github.com/SIMONLQY/PreVision) · [Dataset](https://huggingface.co/datasets/simonlqy/ProWM-Bench)<br>
  Qingyao Li et al. · Shanghai Jiao Tong University; Tencent Youtu Lab
- <a id="paper-1cf7caf1e3962092"></a>**Predicting Privileged Information Effectiveness for On-Policy Self-Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22512)* · [Paper](https://arxiv.org/abs/2610.22512) · [Code](https://github.com/zkjzou/PI-OPSD)<br>
  Kaijian Zou et al. · University of Michigan – Ann Arbor; Mila; Scale AI
- <a id="paper-6079bf14bf495809"></a>**PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37223)* · [Paper](https://arxiv.org/abs/2611.37223) · [Project](https://github.com/showlab/PRFT)<br>
  Binjie Zhang, Jiahao Tang, Alex Jinpeng Wang, Mike Zheng Shou · Show Lab, National University of Singapore; Central South University
- <a id="paper-9e9109d3b5e7c76b"></a>**Privileged Teachers Were Never About Teaching Knowledge:They Were Thinking Switches All Along** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38946)* · [Paper](https://arxiv.org/abs/2611.38946) · [Code](https://github.com/qiangqiang-he/thinking-switches)<br>
  Qiangqiang He, Jin Li, Mingxuan Du, Benfeng Xu · State Key Laboratory for Novel Software Technology, Nanjing University, Nanjing, China; College of Software Engineering, Southeast University, Nanjing, China; University of Science and Technology of China; +1 institutions
- <a id="paper-43d941c286c670db"></a>**ProAS: A Progress-Aware Advantage Shaping Framework for Multi-Turn Agentic Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18683)* · [Paper](https://arxiv.org/abs/2610.18683) · [Code](https://github.com/LINs-lab/ProAS)<br>
  Bowen Ding et al. · Zhejiang University; School of Engineering, Westlake University; Institute of Advanced Technology, Westlake Institute for Advanced Study; +1 institutions
- <a id="paper-b14d0b97e8ada63a"></a>**Probing Pretrained Image Generators for Universal Vision Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04585)* · [Paper](https://arxiv.org/abs/2612.04585) · [Project](https://tiangexiang.github.io/vgi/)<br>
  Tiange Xiang, Kristine Lu, Ehsan Adeli, Li Fei-Fei · Stanford; MIT
- <a id="paper-222fa5b3eebebf18"></a>**ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03336)* · [Paper](https://arxiv.org/abs/2612.03336) · [Code](https://github.com/LegoX/ProgramGen)<br>
  Conghao Xiong et al. · The Chinese University of Hong Kong; Huawei Technologies Ltd.; Nanyang Technological University; +2 institutions
- <a id="paper-06be42075e2fd31a"></a>**Progress-Aware Distillation for Mitigating Stagnation in Small Language Model Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19439)* · [Paper](https://arxiv.org/abs/2610.19439) · [Code](https://github.com/CaoYuanpu/ProD)<br>
  Yuanpu Cao et al. · The Pennsylvania State University; Microsoft CoreAI
- <a id="paper-35b7e30b759b58e0"></a>**Progress-Aware On-Policy Distillation for Multimodal Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40952)* · [Paper](https://arxiv.org/abs/2611.40952)<br>
  Meng Yang et al. · Alibaba Group
- <a id="paper-e0fde95b29c67622"></a>**Proximal Actor-Critic** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10857)* · [Paper](https://arxiv.org/abs/2612.10857)<br>
  Zikang Shan et al. · Peking University; Microsoft Research Asia; Shanghai Jiao Tong University
- <a id="paper-0e5d51fc8f87a430"></a>**PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17172)* · [Paper](https://arxiv.org/abs/2612.17172) · [Project](https://dagroup-pku.github.io/PyRUA-Lean/coder/) · [Code](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/Coder)<br>
  Ruiyang Si et al. · DAGroup, Peking University; NVIDIA; Magenta Labs, Impossible Inc.
- <a id="paper-d97b87254ff21f8d"></a>**Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11172)* · [Paper](https://arxiv.org/abs/2612.11172) · [Code](https://github.com/HenDav/qfd) · [Code](https://github.com/HenDav/value-steer)<br>
  Hen Davidov et al. · Department of Statistics, University of Oxford; OATML, Department of Computer Science, University of Oxford; Department of Electrical and Computer Engineering, Technion—IIT; +1 institutions
- <a id="paper-218ec7c7220cef74"></a>**Reading, Not Adapting: Unlocking Frozen Visual Knowledge for AI-Generated Image Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34719)* · [Paper](https://arxiv.org/abs/2611.34719) · [Code](https://github.com/yunncheng/ReMoT) · [HF Model](https://huggingface.co/Yunncheng/ReMoT)<br>
  Yuncheng Guo, Ying Dong, Xiaodong Gu · Department of Electronic Engineering, Fudan University
- <a id="paper-5da47dab00fb1f85"></a>**Real-Time Computer Use Agents with Asymmetric Self-Play** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41976)* · [Paper](https://arxiv.org/abs/2612.41976)<br>
  Rongjie Huang, Ao Qu, Kaichen Zhou, Paul Pu Liang · Massachusetts Institute of Technology
- <a id="paper-4602fb28c66bbcd8"></a>**ReAscent: Recursive Self-Improvement Beyond Reinforcement Learning Plateaus** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45062)* · [Paper](https://arxiv.org/abs/2612.45062)<br>
  Guanyu Wang, Xu Chu · Peking University
- <a id="paper-9d6f1aaa601bd596"></a>**Recursive Self-Improvement in Unified Multimodal Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.03002)* · [Paper](https://arxiv.org/abs/2610.03002)<br>
  Huijuan Wang et al. · University of Southern California; University of California San Diego; Carnegie Mellon University
- <a id="paper-20899a0b6ded457f"></a>**Recursive Self-Improvement via On-Policy Distillation for Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.30652)* · [Paper](https://arxiv.org/abs/2609.30652)<br>
  Shangjian Yin et al. · Meta AI; University of California, Riverside
- <a id="paper-78b209f8747f079e"></a>**ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44397)* · [Paper](https://arxiv.org/abs/2612.44397) · [Code](https://github.com/jet-ai-projects/ReDAPT)<br>
  Yecheng Wu, Song Han, Han Cai · Massachusetts Institute of Technology; NVIDIA
- <a id="paper-d5421430dd27277d"></a>**ReDefiNER: Rule-Defined Named Entity Recognition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14592)* · [Paper](https://arxiv.org/abs/2612.14592) · [Code](https://github.com/Jungroo-AI/redefiner) · [HF Model](https://huggingface.co/jungroo-ai/redefiner-0.8b) · [Project](https://jungroo.com/redefiner/)<br>
  Cibe Hariharan Kumaresan, Sethuraman T A · Jungroo AI Labs
- <a id="paper-323fc7a3c808725e"></a>**Reflection Anchors for Propagation-Aware Visual Retention in Long-Chain Multimodal Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2605.09614)* · [Paper](https://arxiv.org/abs/2605.09614) · [Code](https://github.com/coder-gx/RAPO) · [Project](https://coder-gx.github.io/RAPO/)<br>
  Xuan Gong et al. · Shanghai Jiao Tong University; Shanghai AI Laboratory
- <a id="paper-1acd1760542c8774"></a>**Reframe: Observation-Aligned Multi-Teacher On-Policy Distillation for Agentic Visual Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12886)* · [Paper](https://arxiv.org/abs/2611.12886) · [Code](https://github.com/EliYuan30/Reframe)<br>
  Haozhi Yuan, Handong Li, Yifan Zhang, Qianshan Wei · Nanjing University; Institute of Automation, Chinese Academy of Sciences
- <a id="paper-2516e5bf89b4496e"></a>**Regularized Score Centering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21791)* · [Paper](https://arxiv.org/abs/2611.21791) · [Project](https://biechi.github.io/blog/rsc/)<br>
  Hao Bai et al. · UIUC; CMU
- <a id="paper-47830e923a014ff1"></a>**REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27713)* · [Paper](https://arxiv.org/abs/2612.27713) · [Code](https://github.com/NVIDIA-NeMo/labs-molt/blob/main/examples/scripts/quick_start/rl_reinforce_k_r1d_1p5b.sh)<br>
  Jian Hu et al. · NVIDIA
- <a id="paper-b41b9a61d7dc16ab"></a>**Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34425)* · [Paper](https://arxiv.org/abs/2612.34425) · [Code](https://github.com/yfsong00/MemCredit)<br>
  Yifan Song, Goat Yang, Cristiano Luo, Jing Tang · Hong Kong University of Science and Technology (Guangzhou); Hong Kong University of Science and Technology
- <a id="paper-834c7f6f17813b3e"></a>**Replay, Don't Resample: Off-Policy Consolidation of Long-Horizon RL Experts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24059)* · [Paper](https://arxiv.org/abs/2611.24059) · [Code](https://github.com/Yueeeeeeee/MRPD)<br>
  Zhenrui Yue et al. · University of Illinois Urbana-Champaign; ANL; Independent Researcher; +1 institutions
- <a id="paper-4df782116169fe73"></a>**ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16368)* · [Paper](https://arxiv.org/abs/2612.16368) · [Project](https://liang-zhengyang.github.io/resisight/)<br>
  Jiatong Si, Zhengyang Liang, Zhihan Zhang, Lizi Liao · Singapore Management University
- <a id="paper-ef7a9b9eb5784028"></a>**Rethinking Exploration in Online RL with Diffusion-Based Robot Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17766)* · [Paper](https://arxiv.org/abs/2612.17766) · [Project](https://zeeshank95.github.io/pacegrpo/) · [Code](https://github.com/zeeshank95/PACE-GRPO)<br>
  Zeeshan Khan et al. · Inria; ´Ecole normale sup´erieure; CNRS; +1 institutions
- <a id="paper-4c049439a17b6b38"></a>**Reusing Trainable States, Not Just Solutions: Policy-Archive Search at Test Time for Automated Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44312)* · [Paper](https://arxiv.org/abs/2612.44312) · [Project](https://cnfjlhj.github.io/PAST/) · [Code](https://github.com/cnfjlhj/PAST)<br>
  Haijian Lu et al. · Xidian University; Beijing Institute for General Artificial Intelligence; ShanghaiTech University; +1 institutions
- <a id="paper-0948db3ba76883a6"></a>**Reviso: Not All Visual Evidence Deserves Equal Attention in Video Captioning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03602)* · [Paper](https://arxiv.org/abs/2611.03602) · [Code](https://github.com/pkucs-Ltf/Reviso)<br>
  Tengfei Liu et al. · PKU; KlingAI Research; HKUST(GZ); +5 institutions
- <a id="paper-59dbd0bbbeb5ae98"></a>**RiboLoop: A parameter-efficient and interpretable RNA foundation Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12434)* · [Paper](https://arxiv.org/abs/2612.12434) · [Project](https://pa-interp.github.io/riboloop/) · [Code](https://github.com/mbzuai-pai/RiboLoop) · [HF Model](https://huggingface.co/mbzuai-pai-lab/RiboLoop-Heads)<br>
  Jiahao Zhang et al. · MBZUAI; University of Florida; Stanford University; +3 institutions
- <a id="paper-76b0161550a0eb3d"></a>**Riemann-8K: Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32252)* · [Paper](https://arxiv.org/abs/2612.32252) · [Project](https://github.com/waltonfuture/Riemann-8K) · [Dataset](https://huggingface.co/datasets/WaltonFuture/Riemann-8K-SFT) · [HF Model](https://huggingface.co/WaltonFuture/Qwen3.8-27B-Riemann-8K)<br>
  Lai Wei, Xiangyu Zou, Linghe Kong, Weiran Huang · School of Computer Science, Shanghai Jiao Tong University; Zhongguancun Academy; Shanghai Innovation Institute; +1 institutions
- <a id="paper-fb863575ba5ebd3c"></a>**RL Post-Training in Diffusion Transformers Is Activation Steering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26627)* · [Paper](https://arxiv.org/abs/2611.26627) · [Project](https://rl-is-steering.github.io)<br>
  Tuna Han Salih Meral et al. · Virginia Tech; fal; Georgia Tech; +1 institutions
- <a id="paper-86e49494e8c5250a"></a>**RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32016)* · [Paper](https://arxiv.org/abs/2611.32016) · [Project](https://aim-uofa.github.io/RoboHarness-RL/) · [Code](https://github.com/aim-uofa/RoboHarness-RL) · [HF Model](https://huggingface.co/RoboHarness-RL/RoboHarness-RL-Qwen3.5-9B-RoboTwin) · [HF Model](https://huggingface.co/RoboHarness-RL/RoboHarness-RL-Qwen3.5-9B-LIBERO-Pro)<br>
  Liyang Li et al. · Zhejiang University; State Key Lab of CAD & CG
- <a id="paper-d30c00d4c3f5e6b2"></a>**RoboProgress: Dense Reward Prediction with Spatio-Temporal Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10013)* · [Paper](https://arxiv.org/abs/2612.10013) · [Project](https://www.di.ens.fr/willow/research/roboprogress/) · [Code](https://github.com/paulpacaud/roboprogress) · [HF Model](https://huggingface.co/paulpacaud/RoboProgress-Qwen3VL-4B) · [Dataset](https://huggingface.co/datasets/paulpacaud/RoboticRewardModels-Benchmarks)<br>
  Paul Pacaud et al. · Inria; ´Ecole normale sup´erieure; CNRS; +2 institutions
- <a id="paper-83af4354c611c921"></a>**Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46308)* · [Paper](https://arxiv.org/abs/2612.46308) · [Project](https://robota-ai.github.io/robota-pd/)<br>
  Peiran Wu et al. · NVIDIA
- <a id="paper-77674d7f948270f6"></a>**Rollback: Experience Backtracking in World Models for Policy Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36068)* · [Paper](https://arxiv.org/abs/2610.36068) · [Project](https://rollback-wm.github.io/)<br>
  Jiayi Luo et al. · AgiBot; BUAA; NUS
- <a id="paper-f200c9eda0eceafa"></a>**RoMA: VLM as Universal Robot Policy via Environment Scaling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41797)* · [Paper](https://arxiv.org/abs/2611.41797) · [Project](https://vlm-as-policy.github.io/RoMA) · [Code](https://github.com/vlm-as-policy/RoMA)<br>
  Siyuan Hu et al. · S-Lab, Nanyang Technological University
- <a id="paper-6458fcd3e61718e0"></a>**RSIPO: Recursive Self-Improving Policy Optimization for Agentic Reinforcement Learning via Skill-Policy Co-Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15772)* · [Paper](https://arxiv.org/abs/2610.15772) · [Code](https://github.com/zfkarl/RSIPO) · [HF Model](https://huggingface.co/Karl28/RSIPO-Qwen2.5-7B-Instruct-ALFWorld) · [HF Model](https://huggingface.co/Karl28/RSIPO-Qwen2.5-7B-Instruct-Search)<br>
  Fan Zhang et al. · CUHK; THU; NUS; +5 institutions
- <a id="paper-0687e07a2193b7e6"></a>**Rubric-CEPR: Self-Evolving Image Editing via Reward-Verified Self-Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.12469)* · [Paper](https://arxiv.org/abs/2610.12469) · [Code](https://github.com/riteshthawkar/Rubric-CEPR) · [Project](https://riteshthawkar.github.io/Rubric-CEPR/)<br>
  Ritesh Thawkar, Shubham Patle, Shravan Venkatraman, Rao Muhammad Anwer · Mohamed bin Zayed University of Artificial Intelligence; Aalto University
- <a id="paper-3b7f2fe0b2750f8f"></a>**S3AC: Stabilized, Selective, and Scalable Actor-Critic for LLM Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35518)* · [Paper](https://arxiv.org/abs/2610.35518)<br>
  Shuo Shen et al. · Shanghai AI Laboratory; Independent Researcher
- <a id="paper-3c8345f63e00a482"></a>**Sage S2.1 Flash Technical Report** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21072)* · [Paper](https://arxiv.org/abs/2611.21072) · [Project](https://internlm.github.io/Sage-S2.1-Flash/) · [Code](https://github.com/InternLM/Sage-S2.1-Flash) · [HF Model](https://huggingface.co/internlm/Sage-S2.1-Flash)<br>
  Sage S2.1 Flash Team · Shanghai AI Laboratory; Fudan University; Institute of Software Chinese Academy of Sciences; +5 institutions
- <a id="paper-6495ca94a6fbbabb"></a>**Sage-A1.5: From Long-Horizon Execution to Scientific Exploration with Capability Composition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28578)* · [Paper](https://arxiv.org/abs/2610.28578) · [Project](https://alpha-innovator.github.io/Sage-A1.5) · [HF Model](https://huggingface.co/InternScience/Sage-A1.5)<br>
  Sage-A1.5 Team et al. · Shanghai Artificial Intelligence Laboratory
- <a id="paper-1209e9c8cf15aee2"></a>**SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06090)* · [Paper](https://arxiv.org/abs/2612.06090) · [Project](https://sage-physicalai.github.io/sagevla-a2/) · [Code](https://github.com/Sage-PhysicalAI/SageVLA-A-series) · [HF Model](https://huggingface.co/InternRobotics/SageVLA-A2-base)<br>
  Haoxiang Ma et al. · Shanghai AI Laboratory
- <a id="paper-c758335f4f7f1c39"></a>**SAIL: Scientific Agentic Intelligence via a Science-Aware Loop** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11451)* · [Paper](https://arxiv.org/abs/2610.11451)<br>
  SAIL Model Team · IQuest Research
- <a id="paper-102a4f88c479428a"></a>**Sampler Replay: Train The Sampler Not The Trainer in Reinforcement Learning with Verifiable Rewards** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41862)* · [Paper](https://arxiv.org/abs/2611.41862) · [Code](https://github.com/chandar-lab/Sampler-Replay) · [Project](https://chandar-lab.github.io/Sampler-Replay/)<br>
  Milad Aghajohari et al. · Mila; Université de Montréal; Polytechnique Montréal; +2 institutions
- <a id="paper-94add46c7fde580e"></a>**ScaleMore: Scaling Object Motion Representations for Robotic Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22658)* · [Paper](https://arxiv.org/abs/2612.22658) · [Project](https://vlar-group.github.io/ScaleMore.html)<br>
  Shouwang Huang et al. · vLAR Group, The Hong Kong Polytechnic University; Astribot
- <a id="paper-f5ebfafb83c6121b"></a>**Scaling in Games: Continued Pre-Training For Embodied Agents In Diverse Virtual Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28698)* · [Paper](https://arxiv.org/abs/2610.28698) · [Project](https://gamescaling.github.io) · [Code](https://github.com/THUSI-Lab/GameScaling) · [HF Model](https://huggingface.co/THUSI-Lab/GameScaling-9B-S1)<br>
  Kuan Zhang et al. · miHoYo Honkai AI R&D Team; College AI, Tsinghua University; University of Chinese Academy of Sciences; +3 institutions
- <a id="paper-340544e65d6204be"></a>**Scaling Looped Language Models: Regularization and Efficiency in Depth** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13385)* · [Paper](https://arxiv.org/abs/2612.13385)<br>
  Boyi Zeng et al. · LLM-Core Xiaomi; LUMIA Lab, Shanghai Jiao Tong University
- <a id="paper-ddf59c186e3783c4"></a>**Scaling Mathematical Proof Supervision from Structured Textbooks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40394)* · [Paper](https://arxiv.org/abs/2610.40394) · [Project](https://tome-math.github.io/)<br>
  Youqing Fang et al. · University of Science and Technology of China; Fudan University; Shanghai AI Laboratory; +1 institutions
- <a id="d05"></a>**Scaling Scientific Discovery Environments for Turn-Level Agentic RL** · *[arXiv 2026 (preprint)](https://arxiv.org/html/2607.28990v1)* · [Paper](https://arxiv.org/html/2607.28990v1)<br>
  Yucheng Xu et al. · Shanghai AI Laboratory
- <a id="paper-03bbd10512f7e372"></a>**Seen, Forgotten, Regained: Label-Free Temporal Structure Recovery in MLLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03034)* · [Paper](https://arxiv.org/abs/2612.03034)<br>
  Xavier Thomas et al. · Boston University; Adobe Research; Google Research; +1 institutions
- <a id="paper-3540af631fa21f6d"></a>**Self-Assessment Reinforcement Learning for Search-State Awareness in Retrieval-Augmented Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30435)* · [Paper](https://arxiv.org/abs/2610.30435)<br>
  Taewhoo Lee et al. · Korea University; Amazon; AIGEN Sciences; +2 institutions
- <a id="paper-1ff51f6d4550cdeb"></a>**Self-Credit: Credit Assignment for Long-Horizon Agentic RL via Intra-group Rescaling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28388)* · [Paper](https://arxiv.org/abs/2610.28388)<br>
  Fangcong Yin et al. · Meta; New York University; Duke University
- <a id="paper-e55ba0ce535c45d0"></a>**Self-Evaluating Recursive Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04902)* · [Paper](https://arxiv.org/abs/2610.04902) · [Code](https://github.com/OliverLeeXZ/SERA) · [Dataset](https://github.com/OliverLeeXZ/SERA/blob/main/Dataset/README.md) · [HF Model](https://huggingface.co/Litux12138/SERA)<br>
  Tianyi Lyu et al. · Tongji University; Independent; Shanghai Artificial Intelligence Laboratory; +3 institutions
- <a id="paper-dc899dc4881918fb"></a>**Self-Evolve With a Reference:Anchored Training of Tool-Integrated Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.09856)* · [Paper](https://arxiv.org/abs/2610.09856)<br>
  Wenjie Liao, Liangjie Zhao, Zehong Cao · Waseda University; Adelaide University
- <a id="paper-0a41cf93b0ee9088"></a>**Self-Evolving Algorithm-Design Agents: Escaping In-Context Evolutionary Stagnation via Population-Curated Policy Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38757)* · [Paper](https://arxiv.org/abs/2609.38757)<br>
  Chen Lu et al. · State Key Laboratory of Novel Software Technology, Nanjing University, China; School of Artificial Intelligence, Nanjing University, China; Huawei Noah’s Ark Lab, China
- <a id="paper-8037ad4b8073aa57"></a>**Self-Improvement with Auxiliary Rewards: Learning from Verified Traces and Evaluating Transfer** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.41296)* · [Paper](https://arxiv.org/abs/2610.41296)<br>
  Minju Gwak, Alan Ritter · Georgia Institute of Technology
- <a id="paper-bd1e2b12c2fbcd61"></a>**Self-Improving Long-Horizon Reasoning by Learning Summaries from Local Continuations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31621)* · [Paper](https://arxiv.org/abs/2611.31621) · [Code](https://github.com/KenCao2007/DeltaKL) · [HF Model](https://huggingface.co/KenCao2007/DeltaKL-summarizer-qwen3-4b-math)<br>
  Haoqun Cao, Tengyang Xie · University of Wisconsin–Madison
- <a id="paper-04ff5b351901f2f4"></a>**Self-Reinforcing Creativity in Diffusion Generative Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06302)* · [Paper](https://arxiv.org/abs/2612.06302) · [Project](https://mayavishnevsky.github.io/reinforcing-creativity/)<br>
  Maya Vishnevsky et al. · Tel Aviv University; Flatiron Institute
- <a id="paper-8db5ea2ad1cae57f"></a>**SelfThinker: Self-Evolving Reasoning via Reliability-Verified Intrinsic Visual Thoughts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40115)* · [Paper](https://arxiv.org/abs/2610.40115) · [Code](https://github.com/zhangquanchen/SelfThinker)<br>
  Zhangquan Chen, Ruqi Huang · Tsinghua Shenzhen International Graduate School, Tsinghua University
- <a id="paper-4524ae6f78d2baaf"></a>**SeOPD: Self-Evolving LLMs via Online Policy Distillation from Self-Generated Chain-of-Thought** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33181)* · [Paper](https://arxiv.org/abs/2609.33181)<br>
  Xiaoshu Chen, Sihang Zhou, Ke Liang, Xinwang Liu · National University of Defense Technology
- <a id="paper-ae9617aa40438afd"></a>**SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09384)* · [Paper](https://arxiv.org/abs/2612.09384) · [Code](https://github.com/Zhiman-BJ/SiliconCoder) · [Project](https://albertwyp.github.io/SiliconCoder/) · [HF Model](https://huggingface.co/zhiman-ai/SiliconCoder)<br>
  Hongcheng Gao et al. · Tsinghua University; Zhiman AI; University of Chinese Academy of Sciences; +2 institutions
- <a id="paper-240a581406117434"></a>**Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44020)* · [Paper](https://arxiv.org/abs/2612.44020)<br>
  Emmanuel A. Olowe, Danial Chitnis · The University of Edinburgh
- <a id="paper-7834e5f79ac5d6c9"></a>**Single-Database Rewards Are Hackable: Counterfactual Execution for Trustworthy Text-to-SQL RL** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34363)* · [Paper](https://arxiv.org/abs/2611.34363) · [Code](https://github.com/RishiiGamer2201/counterfactual-sql-rewards)<br>
  Shreshth Rai, Rishii Kumar Singh, Aksh Aggarwal · Artificial Intelligence and Machine Learning Society (AIMS-DTU); Delhi Technological University
- <a id="paper-c179f2589fe8fad8"></a>**SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33738)* · [Paper](https://arxiv.org/abs/2612.33738) · [Code](https://github.com/inclusionAI/SingVL) · [Project](https://www.inclusion-ai.org/SingVL/)<br>
  SingVL Team · AI Security Lab, Ant Group
- <a id="paper-38ff3ab94b10eed2"></a>**SkillVec: Extracting Composable Skills via Weight-Space Editing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02295)* · [Paper](https://arxiv.org/abs/2612.02295) · [Code](https://github.com/Rituraj003/SkillVec)<br>
  Rituraj Sharma, Noah Provenzano, Tu Vu · Virginia Tech
- <a id="paper-f336a6107386fc72"></a>**SLA: Scaling Spatial-Language-Action Model via Continual Pre-training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08373)* · [Paper](https://arxiv.org/abs/2611.08373) · [Code](https://github.com/OpenHelix-Team/Spatial-Forcing/tree/master/SLA) · [Project](https://sla-team.github.io/omnisf_projectpage/)<br>
  Fuhao Li et al. · The Hong Kong University of Science and Technology (Guangzhou); OLA Dimensions; Beijing Academy of Artificial Intelligence; +1 institutions
- <a id="paper-b0a747f7d53aca09"></a>**SmoothOperator: Enhancing Representations for Fine-grained Open-set Recognition via Modulated Label Smoothing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.00851)* · [Paper](https://arxiv.org/abs/2610.00851)<br>
  Thiru Thillai Nadarasar Bahavan, Yu Xia, Sachith Seneviratne, Saman Halgamuge · The University of Melbourne
- <a id="paper-d517a6491d279e00"></a>**SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31328)* · [Paper](https://arxiv.org/abs/2612.31328)<br>
  Ethan Mendes et al. · Microsoft Research; Georgia Institute of Technology
- <a id="paper-4444098bcb01bb44"></a>**SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09018)* · [Paper](https://arxiv.org/abs/2612.09018) · [Project](https://w-ted.github.io/publications/SpaDAG/)<br>
  Yuxin Wang, Zhenxing Mi, Tianyuan Qu, Dan Xu · The Hong Kong University of Science and Technology; The Chinese University of Hong Kong
- <a id="paper-e71a99741e59c16a"></a>**Spinning Straw into Gold: Small Amounts of Synthetic Derivations Improve Reasoning in Instruction-Tuned Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04365)* · [Paper](https://arxiv.org/abs/2612.04365) · [Code](https://github.com/Thiggel/Spinning-Straw-into-Gold) · [Dataset](https://huggingface.co/datasets/flaitenberger/SpinningStrawIntoGold-SFT-Mixtures) · [HF Model](https://huggingface.co/flaitenberger/SpinningStrawIntoGold-Qwen2.5-7B-Dolci100k-English10pct)<br>
  Filipe Laitenberger et al. · Humboldt-Universität zu Berlin; Fundamental AI Lab, University of Technology Nuremberg
- <a id="r06"></a>**SPROUT: Scaling Agentic Reinforcement Learning for Long-Horizon Software Engineering** · *[arXiv 2026 (preprint)](https://arxiv.org/html/2610.14405v1)* · [Paper](https://arxiv.org/html/2610.14405v1) · [Code](https://github.com/RISE-X-Lab/SPROUT) · [Project](https://rise-x-lab.github.io/SPROUT/)<br>
  Mengyang Liu et al. · Shanghai Jiao Tong University; Amazon; Nanjing University; +2 institutions
- <a id="paper-2021981bc2b37f2d"></a>**Steer-S1: Scaling World-Action Models via Steerability Pretraining** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15277)* · [Paper](https://arxiv.org/abs/2612.15277) · [Project](https://hanyangyu1021.github.io/Steer-S1/) · [Code](https://github.com/hanyangyu1021/Steer-S1) · [HF Model](https://huggingface.co/Hanyangyu/Steer-S1-ckpt) · [Dataset](https://www.modelscope.ai/datasets/hanyangyu1021/Steer-S1-data)<br>
  Hanyang Yu et al. · The Hong Kong University of Science and Technology; Tencent Robotics X; Jilin University
- <a id="paper-a18a364ab42df63e"></a>**SteerDistill: Quantizing LLM Agents via Closed-Loop Teacher Steering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13410)* · [Paper](https://arxiv.org/abs/2611.13410) · [Code](https://github.com/air-embodied-brain/SteerDistill) · [Project](https://air-embodied-brain.github.io/SteerDistill)<br>
  Genming Cui et al. · Institute for AI Industry Research (AIR), Tsinghua University; University of Science and Technology of China
- <a id="paper-b40ae7e623658513"></a>**SteerSearch: Interactive Search Reasoning with Mid-Response Steering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24287)* · [Paper](https://arxiv.org/abs/2610.24287)<br>
  Udit Thakur et al. · Language Technology Lab, University of Amsterdam; eBay
- <a id="paper-9df7a52bf3e8f3da"></a>**StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Adaptive Latent Reasoning in Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40377)* · [Paper](https://arxiv.org/abs/2611.40377) · [Code](https://github.com/afz225/stepjepa)<br>
  Ahmed Elshabrawy, Masao Utiyama, Alham Fikri Aji · MBZUAI; NICT
- <a id="paper-1b40eef5c8bd9ada"></a>**StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11333)* · [Paper](https://arxiv.org/abs/2612.11333) · [Project](https://alexios-hub.github.io/StreamAPD-Page) · [Code](https://github.com/Alexios-hub/StreamAPD) · [HF Model](https://huggingface.co/Alexislhb/StreamAPD-9B) · [HF Model](https://huggingface.co/Alexislhb/StreamAPD-8B) · [HF Model](https://huggingface.co/Alexislhb/StreamAPD-4B)<br>
  Hongbo Liu et al. · Tongji University; Tencent Youtu Lab; Tencent TEG; +3 institutions
- <a id="paper-f39338f0b8771563"></a>**StreamDuo: A Live Commentator and a Research Agent for Unseen Games** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01120)* · [Paper](https://arxiv.org/abs/2611.01120) · [Project](https://zixiangao.github.io/StreamDuo/)<br>
  Zixian Gao et al. · Alaya Lab; The University of Tokyo; Georgia Institute of Technology; +2 institutions
- <a id="paper-074c42b8d84f402b"></a>**Strong Starts, Simple Recipes: Unified Multi-Teacher On-Policy Distillation from Multimodal Specialists** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34397)* · [Paper](https://arxiv.org/abs/2611.34397) · [Project](https://amberheart.github.io/Uni-MOPD/) · [Code](https://github.com/AmberHeart/Uni-MOPD) · [HF Model](https://huggingface.co/AmberHeart/Uni-MOPD)<br>
  Wenzheng Chang et al. · Shanghai Jiao Tong University; JD.COM; The University of Hong Kong; +6 institutions
- <a id="paper-f20e8c6618821de8"></a>**SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41420)* · [Paper](https://arxiv.org/abs/2611.41420)<br>
  Xiangyuan Xue et al. · The Chinese University of Hong Kong; University of Georgia; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-1526c0fccef70bd1"></a>**Supervising the Visible State: Separating Representation from View Selection in Streaming Video** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34926)* · [Paper](https://arxiv.org/abs/2610.34926) · [Code](https://github.com/yihaohu0118/ViSS) · [Project](https://yihaohu0118.github.io/ViSS/) · [HF Model](https://huggingface.co/mis2/ViSS-8B)<br>
  Yihao Hu et al. · Westlake University; ZJU; USTC; +4 institutions
- <a id="paper-962c71b0c852050d"></a>**Suppressing the Shortcut Hidden Behind the Gains of VideoLLM Fine-Tuning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25776)* · [Paper](https://arxiv.org/abs/2611.25776) · [Code](https://github.com/Youngwoo-git/VETO)<br>
  Youngwoo Shin, Jongsuk Kim, Junmo Kim · Korea Advanced Institute of Science and Technology (KAIST); PYLER
- <a id="paper-bf7f904127e5d365"></a>**SWAM: Scaling World Action Models with Cross-Modal Alignment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12870)* · [Paper](https://arxiv.org/abs/2611.12870) · [Code](https://github.com/shaaaaron/SWAM) · [Project](https://char-lotte-xia.github.io/swam-official/) · [Dataset](https://huggingface.co/datasets/FreDERicia/SWAM-Pretrain)<br>
  Yu Zhou et al. · Shanghai Jiao Tong University; Shanghai Innovation Institute; Noematrix Ltd.; +2 institutions
- <a id="paper-938f5dc32633c92e"></a>**SWE-Trail: History-Guided Trajectory Collection for Coding Agent Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02074)* · [Paper](https://arxiv.org/abs/2611.02074)<br>
  Ziming Li et al. · University of Connecticut; Ant Group
- <a id="paper-a2259b2fffb789f0"></a>**SynCo: Data Synthesis Co-Training for Self-Evolving LLMs via Multi-Agent Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11345)* · [Paper](https://arxiv.org/abs/2610.11345) · [Code](https://github.com/weiyang930/SynCo) · [Dataset](https://huggingface.co/datasets/weiyang930/SynCo)<br>
  Wei Yang et al. · University of Southern California; The George Washington University; Georgia Institute of Technology
- <a id="paper-27bd02daa94b0979"></a>**TAC-CoT: Tool-Empowered Implicit Chain-of-Thought via Interleaving Explicit Tokens** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01926)* · [Paper](https://arxiv.org/abs/2611.01926)<br>
  Juseon Do, Sangmin Bae, Jeesu Jung, Hwanjun Song · Data Intelligence System Lab, KAIST; Optimization and Statistical Inference Lab, KAIST AI; Cluvion
- <a id="paper-0190aa0cb6ed0467"></a>**The Lexical Imprint of Pre-training Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2602.10657)* · [Paper](https://arxiv.org/abs/2602.10657) · [Code](https://github.com/penpaperkeycode/lexical-imprint)<br>
  Jeonghoon Kim et al. · NAVER Cloud; KAIST
- <a id="paper-579a115bfd9bf64f"></a>**The Surprising Effectiveness of Deleting Weights in LLM Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10866)* · [Paper](https://arxiv.org/abs/2611.10866) · [Project](https://agenticlearning.ai/deleting-weights/)<br>
  Jack Lu et al. · New York University; University of Calgary
- <a id="paper-f02c3614db7dd665"></a>**The Value of Thinking: Learning When to Reason in Hybrid Decision Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16961)* · [Paper](https://arxiv.org/abs/2611.16961) · [Code](https://github.com/zhengxuyu/HDM-code)<br>
  Zhengxu Yu et al. · Huawei Noah’s Ark Lab; University of Liverpool; University College London
- <a id="paper-964fb0eadb7c9085"></a>**Theta: A Foundation Model of Neural Networks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25075)* · [Paper](https://arxiv.org/abs/2612.25075) · [Project](https://weightspacelabs.ai/theta/) · [Code](https://github.com/weightspacelabs/theta) · [HF Model](https://huggingface.co/weightspacelabs/theta-200M) · [HF Model](https://huggingface.co/weightspacelabs/theta-1B) · [HF Model](https://huggingface.co/weightspacelabs/theta-3B)<br>
  Boris Knyazev et al. · Weight Space Labs; Université de Montréal; Mila; +1 institutions
- <a id="paper-5ae91bff08b3cb5c"></a>**Think Less, Locally: Local Preference Learning for Reasoning Compression** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04814)* · [Paper](https://arxiv.org/abs/2611.04814) · [Code](https://github.com/MuyaoYuan/LoCo) · [HF Model](https://huggingface.co/MuyaoYuan/LoCo-7B)<br>
  Muyao Yuan et al. · MOEKLINNS, School of Computer Science and Technology, Xi’an Jiaotong University; WeChat AI, Tencent Inc.
- <a id="paper-0f837235d680cb4e"></a>**Think Twice: The Metis-1.6 Technical Report** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37903)* · [Paper](https://arxiv.org/abs/2610.37903) · [HF Model](https://huggingface.co/Lernex/Metis-1.6-Logos) · [HF Model](https://huggingface.co/Lernex/Metis-1.6-Praxis) · [HF Model](https://huggingface.co/Lernex/Metis-1.6-Logos-Base) · [HF Model](https://huggingface.co/Lernex/Metis-1.6-Praxis-Base)<br>
  Giulianno Vollmer · Lernex Research
- <a id="paper-32395afcd598389c"></a>**Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17323)* · [Paper](https://arxiv.org/abs/2612.17323) · [Project](https://insait-institute.github.io/EvidenceThinker/)<br>
  Deheng Zhang et al. · INSAIT, Sofia University “St. Kliment Ohridski”; Stanford University; vivo Mobile Communication Co., Ltd; +1 institutions
- <a id="paper-cf9f4fd6674e23e8"></a>**ThinkMorph-SSL: Scaling Interleaved Multimodal Reasoning with Pretext Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32183)* · [Paper](https://arxiv.org/abs/2611.32183) · [Project](https://thinkmorph.github.io/ssl/) · [HF Model](https://huggingface.co/ThinkMorph/ThinkMorph-SSL-Base) · [HF Model](https://huggingface.co/ThinkMorph/ThinkMorph-SSL-Instruct) · [Dataset](https://huggingface.co/datasets/ThinkMorph/Pretext-270K) · [Dataset](https://huggingface.co/datasets/ThinkMorph/Instruct-180K)<br>
  Jiawei Gu et al. · University of Washington; Tsinghua University; Zhejiang University; +8 institutions
- <a id="paper-f11c120345a76678"></a>**ThinkWorld: World Imagination Reinforces Chain-of-Dynamics Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37666)* · [Paper](https://arxiv.org/abs/2610.37666) · [Project](https://thinkworld-project.github.io/)<br>
  Chaehyun Kim et al. · NVIDIA; KAIST
- <a id="paper-7818e52d803846e7"></a>**Thompson-Sampled Curriculum for GRPO: Improving the Accuracy-Rollout Efficiency Frontier** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39369)* · [Paper](https://arxiv.org/abs/2611.39369)<br>
  O. Ozan Koyluoglu · Samaya AI
- <a id="paper-b49fd4d4157e6ebb"></a>**TICK: Self-Grounding from Unlabeled Videos for Open-World Activity Recognition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27717)* · [Paper](https://arxiv.org/abs/2612.27717)<br>
  Shanmukha Vellamcheti, Sathyanarayanan N. Aakur · Auburn University
- <a id="paper-91ea313ab7a546c8"></a>**TinyAstral: Transferring Self-Evolving Harnesses to Tiny Generalist Manipulation Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.41216)* · [Paper](https://arxiv.org/abs/2610.41216) · [Project](https://garfield-kh.github.io/TinyAstral/)<br>
  Kehong Gong et al. · Huawei Technologies Co., Ltd; Huawei Noah Research Institute; Independent Researcher
- <a id="paper-f8fff3515e78af2f"></a>**TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04874)* · [Paper](https://arxiv.org/abs/2612.04874) · [Code](https://github.com/joykirat18/Tmin) · [Dataset](https://huggingface.co/datasets/joykirat/TMin-ZPD-Pools) · [HF Model](https://huggingface.co/joykirat/TMin-4B)<br>
  Zaid Khan et al. · UNC Chapel Hill; Microsoft Research; UT Austin
- <a id="paper-7af4030312fdc9aa"></a>**ToM2Vec: Continuous Theory-of-Mind Tokens for Multi-Agent Coordination** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29934)* · [Paper](https://arxiv.org/abs/2610.29934) · [Code](https://github.com/nsivaku/tom2vec)<br>
  Nithin Sivakumaran et al. · UNC Chapel Hill; Cisco; The University of Texas at Austin
- <a id="paper-ca40517477010364"></a>**ToolSpace: Scaling Tool-Centric Environment Synthesis for Long-Horizon Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05036)* · [Paper](https://arxiv.org/abs/2611.05036) · [Code](https://github.com/dongguanting/ToolSpace) · [Project](https://toolspace-agent.github.io/)<br>
  Guanting Dong et al. · Renmin University of China; Fudan University; Shanghai Jiao Tong University
- <a id="paper-7d53788a49da1f85"></a>**Towards Training Your Language Flow Model from Scratch** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06003)* · [Paper](https://arxiv.org/abs/2612.06003) · [HF Model](https://huggingface.co/black-forest-labs/flung-8b)<br>
  Adnen Abdessaied et al. · Black Forest Labs
- <a id="paper-38e70b683c26da97"></a>**TraceForge: Distilling with Your Own Thinking** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29680)* · [Paper](https://arxiv.org/abs/2610.29680)<br>
  Yan Wang · Independent Researcher
- <a id="paper-9187cbda0576c309"></a>**TRACER: Dual Evidence Modeling for Generalizable Image Forgery Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18922)* · [Paper](https://arxiv.org/abs/2612.18922) · [Code](https://github.com/LangShiyun/TRACER) · [Project](https://langshiyun.github.io/TRACER/) · [HF Model](https://huggingface.co/LangShiyun/tracer-5b)<br>
  Shiyun Lang, Haisu Guan, Yuliang Liu · Huazhong University of Science and Technology
- <a id="paper-a5ef109d91171341"></a>**Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28290)* · [Paper](https://arxiv.org/abs/2612.28290) · [Project](https://cirrus-agents.github.io/cirrus-search/) · [Code](https://github.com/cirrus-agents/cirrus-search)<br>
  Siqi Miao et al. · Georgia Institute of Technology; Google Cloud AI; Google Research
- <a id="paper-a0a322ba27dfcc7c"></a>**Training Foundation Models with a Single Algorithm** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40564)* · [Paper](https://arxiv.org/abs/2610.40564) · [Code](https://github.com/yudasong/unified-training) · [Project](https://yudasong.github.io/unified-training/) · [HF Model](https://huggingface.co/sfanm/unified-training)<br>
  Yuda Song et al. · Carnegie Mellon University; Johns Hopkins University; Aurora Innovation
- <a id="paper-9e2f9fe91ea38fa6"></a>**Training Reasoning Models to Generate Diverse Scientific Ideas** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22324)* · [Paper](https://arxiv.org/abs/2610.22324) · [Code](https://github.com/ManyaWadhwa/diverge_ideation)<br>
  Manya Wadhwa et al. · New York University; Stony Brook University; Salesforce AI Research
- <a id="paper-16ab0f9e2218180c"></a>**Training the Whole Agent, Not Just the Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28069)* · [Paper](https://arxiv.org/abs/2610.28069) · [Code](https://github.com/lingxiaotang/HarnessAdapt-RL) · [HF Model](https://huggingface.co/anon-review-7f3a/HarnessAdapt-RL)<br>
  Lingxiao Tang, Wei Tao, Yiwen Guo, Lingfeng Bao · Zhejiang University; LIGHTSPEED; Independent Researcher
- <a id="paper-f36aae58506d9db5"></a>**Training Vision Models for LLM-Driven Weight-Space Programming** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26408)* · [Paper](https://arxiv.org/abs/2611.26408)<br>
  Timo Ropinski, Sebastian Kranz · Ulm University
- <a id="paper-e5af65d8ed72be8d"></a>**Trajectory2Gym: Decision-Grounded Compositional Interaction Synthesis for Tool-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33568)* · [Paper](https://arxiv.org/abs/2610.33568) · [Project](https://yihaohu0118.github.io/Trajectory2Gym-page/) · [Code](https://github.com/yihaohu0118/Trajectory2Gym) · [Dataset](https://huggingface.co/datasets/mis2/Trajectory2gym)<br>
  Yihao Hu et al. · Westlake University; Ant International
- <a id="paper-00159faa9003182a"></a>**Tree-Ising: Repairing Language Models with Bit-Level Ising Edits** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14210)* · [Paper](https://arxiv.org/abs/2611.14210) · [Code](https://github.com/TheQuantumGOAT/Tree-Ising)<br>
  Hadi Salloum, Ammar Ali · QDeep; LEAD (Lab for Efficient AI and Data), ITMO University
- <a id="paper-c8f3602bba98a90b"></a>**Trinity: Self-Evolving Vision-Language Models with a Self-Verifier** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04469)* · [Paper](https://arxiv.org/abs/2610.04469)<br>
  Youngwan Lee, Yong-Ju Lee, Sung Ju Hwang · Electronics and Telecommunications Research Institute (ETRI); Korea Advanced Institute of Science and Technology (KAIST); DeepAuto.ai
- <a id="paper-0b505e26bd7bda76"></a>**TRIO: Task Refinement with Individual Optimization for Retrieval-Augmented Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02810)* · [Paper](https://arxiv.org/abs/2611.02810) · [Code](https://github.com/yingtaoren/TRIO) · [HF Model](https://huggingface.co/An998/TRIO)<br>
  Yingtao Ren et al. · University of Technology Sydney; University of Wisconsin–Madison; Peking University
- <a id="paper-f4342f9cc76e5830"></a>**UMM-JEPA: Generative Pretraining via Masked Next-Scale Representation Prediction for Unified Multimodal Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18668)* · [Paper](https://arxiv.org/abs/2611.18668)<br>
  Yucheng Zhou, Yunjia Xi, Di Yin, Jianbing Shen · University of Macau; Tencent Youtu Lab
- <a id="paper-8929a1f1d97a5d12"></a>**Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Right Direction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39249)* · [Paper](https://arxiv.org/abs/2611.39249) · [Project](https://berkegokmen1.github.io/contrastive-direction-steering/)<br>
  Ahmet Berke G¨okmen et al. · University of California, Berkeley
- <a id="paper-a2e38bc087909599"></a>**Unlocking the Power of Loops in Pretrained LLMs with Loop Residuals** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31094)* · [Paper](https://arxiv.org/abs/2611.31094) · [Code](https://github.com/NUS-HPC-AI-Lab/LoopRes)<br>
  Xuanlei Zhao et al. · National University of Singapore; Independent Researcher
- <a id="paper-712d5bac9cba2de8"></a>**V-JEPA-LM: Video-Language Models That Read Dynamics Beyond Static, Text-Aligned Representations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17831)* · [Paper](https://arxiv.org/abs/2611.17831) · [Code](https://github.com/kkt94/Llama-V-JEPA-LM) · [HF Model](https://huggingface.co/kkt94/Llama-V-JEPA-LM-Qwen3-4B)<br>
  Keuntae Kim, Dongjun Kim, Yong Suk Choi · Hanyang University
- <a id="paper-a114c06552aa88b7"></a>**VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18128)* · [Paper](https://arxiv.org/abs/2612.18128)<br>
  Zhengzhou Cai et al. · University of Science and Technology of China; Meituan; National University of Singapore
- <a id="paper-5f561ee475edd415"></a>**Verifying Visual Claims Step by Step for On-Policy Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35321)* · [Paper](https://arxiv.org/abs/2611.35321) · [Code](https://github.com/lipzh5/VV-OPD) · [Project](https://lipzh5.github.io/VV-OPD/)<br>
  Peizhen Li et al. · Adelaide University; The University of Sydney; Curtin University; +2 institutions
- <a id="paper-6ef02fa25ea875a7"></a>**VERVE: Verified Visual Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00589)* · [Paper](https://arxiv.org/abs/2612.00589) · [Project](https://sean-xr.github.io/verve_project/) · [Code](https://github.com/ExplainableML/verve) · [Dataset](https://huggingface.co/datasets/xiaorui638/VERVE-MCQ) · [Dataset](https://huggingface.co/datasets/xiaorui638/VERVE-Data) · [HF Model](https://huggingface.co/xiaorui638/VERVE-7B-opsv)<br>
  Rui Xiao, Yiran Huang, Stephan Alaniz, Zeynep Akata · Technical University of Munich; Munich Center for Machine Learning (MCML); Helmholtz Munich; +1 institutions
- <a id="paper-a2d721c61337526c"></a>**ViDecide: Teaching Video Diffusion Models to Reason and Plan Step by Step** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26389)* · [Paper](https://arxiv.org/abs/2611.26389) · [Project](https://kevin-thu.github.io/ViDecide/) · [Code](https://github.com/Kevin-thu/ViDecide) · [HF Model](https://huggingface.co/Kevin-thu/ViDecide) · [Dataset](https://huggingface.co/datasets/Kevin-thu/ViDecide-Data)<br>
  Kaiwen Zhang et al. · S-Lab, Nanyang Technological University; KlingAI Research; CUHK
- <a id="paper-6256bf233951b5a0"></a>**Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16076)* · [Paper](https://arxiv.org/abs/2612.16076)<br>
  Yeyao Tao, Liaoyaqi Wang, Elias Stengel-Eskin, Hong Xu · The Chinese University of Hong Kong; The University of Texas at Austin
- <a id="paper-03141415402349a6"></a>**Video-Coder: Reinforcing Agentic Coding for Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.09894)* · [Paper](https://arxiv.org/abs/2611.09894) · [Code](https://github.com/CYWang735/Video-Coder) · [Project](https://cywang735.github.io/Video-Coder/) · [HF Model](https://huggingface.co/Video-Coder/Video-Coder-9B) · [Dataset](https://huggingface.co/datasets/Video-Coder/Train-Data)<br>
  Chaoyang Wang et al. · University of Central Florida; University of W¨urzburg; Microsoft Research; +3 institutions
- <a id="paper-68b386b7e11d65ec"></a>**VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26190)* · [Paper](https://arxiv.org/abs/2612.26190) · [Code](https://github.com/mlvlab/VideoFoundry)<br>
  Seohyun Lee et al. · KAIST; Korea University; Hanwha Vision
- <a id="paper-f25291638fa3e4c7"></a>**VideoResearchAgent: Grounded Task Synthesis and Sim-to-Real RL for Open-Web Video Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04911)* · [Paper](https://arxiv.org/abs/2610.04911) · [Code](https://github.com/Ralph-Zhou/VideoResearchAgent) · [Dataset](https://huggingface.co/datasets/VideoResearchAgent/VideoResearchAgent-Data) · [HF Model](https://huggingface.co/VideoResearchAgent/VideoResearchAgent-4B-SFT) · [HF Model](https://huggingface.co/VideoResearchAgent/VideoResearchAgent-4B-RL)<br>
  Yuhang Zhou et al. · Institute of Trustworthy Embodied AI, Fudan University; Shanghai Key Laboratory of Multimodal Embodied AI; Singapore Management University
- <a id="paper-f1df04219b766bf8"></a>**VidUEU-Agent: A Data-Curation Agent for Multimodal Understanding, Editing, and Unified Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04418)* · [Paper](https://arxiv.org/abs/2611.04418) · [Code](https://github.com/LRuca/VidUEU-Agent) · [Dataset](https://huggingface.co/datasets/Lruca/VidUEU100k)<br>
  Tengju Ru et al. · Zhejiang University; The University of Hong Kong; Institute of Automation, Chinese Academy of Sciences; +1 institutions
- <a id="paper-b15b08ca17718e27"></a>**ViRA: Toward Ultra-High-Resolution Visual Agents via Cross-Input Relative Policy Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21605)* · [Paper](https://arxiv.org/abs/2611.21605) · [Code](https://github.com/huawei-lin/ViRA) · [Dataset](https://huggingface.co/datasets/huaweilin/ViRA-Train) · [Dataset](https://huggingface.co/datasets/huaweilin/ViRA-Bench) · [HF Model](https://huggingface.co/huaweilin/ViRA-9B) · [HF Model](https://huggingface.co/huaweilin/ViRA-27B)<br>
  Huawei Lin et al. · Rochester Institute of Technology; Purdue University; University of Utah; +1 institutions
- <a id="paper-c597ebcff760d449"></a>**Vision-Language-Action or World-Action? Just Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37219)* · [Paper](https://arxiv.org/abs/2610.37219) · [Project](https://y0uroy.github.io/JAM)<br>
  Yonghao Yu, Lang Huang, Runyi Li, Toshihiko Yamasaki · The University of Tokyo; National Institute of Informatics
- <a id="paper-671434a571f06c11"></a>**VisualFD-27k: Building 27k-Hour Audio-Visual Full-Duplex Dialogue with Streaming Causal Vision-Speech Rollout** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46430)* · [Paper](https://arxiv.org/abs/2612.46430) · [Project](https://slai-aitp-team.github.io/VisualFD-27K/) · [Code](https://github.com/SLAI-AITP-Team/VisualFD-27K) · [Dataset](https://huggingface.co/datasets/HIT-TMG/VisualFD-27k) · [Dataset](https://huggingface.co/datasets/HIT-TMG/VisualFD-Bench)<br>
  Kuang Wang et al. · Shenzhen Loop Area Institute; Harbin Institute of Technology, Shenzhen; The Chinese University of Hong Kong, Shenzhen
- <a id="paper-bb4a9d57b22b1467"></a>**VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11416)* · [Paper](https://arxiv.org/abs/2612.11416) · [Project](https://github.com/om-ai-lab/VLX-Decide)<br>
  Tiancheng Zhao et al. · Om AI Research
- <a id="paper-c0230f668ccc1d3b"></a>**Weaken to Strengthen: Weakening-Induced On-Policy Self-Distillation for Large Reasoning Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38681)* · [Paper](https://arxiv.org/abs/2610.38681) · [Code](https://github.com/jet-ai-projects/WISD) · [Project](https://jet-ai-projects.github.io/WISD/)<br>
  Yecheng Wu, Song Han, Han Cai · Massachusetts Institute of Technology; NVIDIA
- <a id="paper-809bf0b5e998d653"></a>**Web2LongTraj: Scaling Long-Horizon Agent Trajectories from Natural Web Corpora for Mid-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29491)* · [Paper](https://arxiv.org/abs/2612.29491) · [Project](https://attention-is-all-i-need.github.io/Web2LongTraj/)<br>
  Weize Liu et al. · Tencent Hy Team
- <a id="paper-d6e79c9aed17d18d"></a>**Weight-Space Programming Doesn't Need Transformers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22055)* · [Paper](https://arxiv.org/abs/2611.22055) · [Code](https://github.com/effl-lab/Weight-Space-Programming) · [Project](https://wsp-no-transformer.github.io) · [Model](https://github.com/effl-lab/Weight-Space-Programming/tree/main/models)<br>
  Hyunjong Ok, Jaeho Lee · Pohang University of Science and Technology (POSTECH)
- <a id="paper-566165d4c9fa52db"></a>**WeVisForensics: Self-Evolving Agent for Omni AI-Generated Video Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21373)* · [Paper](https://arxiv.org/abs/2611.21373)<br>
  Yipeng Du et al. · Nanjing University; WeChat Vision, Tencent Inc.
- <a id="paper-ce88f69c0203ec29"></a>**WeVisOne-VL: Unified Visual Perception from Objects to Pixels** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31329)* · [Paper](https://arxiv.org/abs/2610.31329) · [Project](https://tencent.github.io/WeVisOne-VL) · [Code](https://github.com/Tencent/WeVisOne-VL)<br>
  Tianming Liang et al. · WeChat Vision, Tencent Inc.
- <a id="paper-6918dac91c55645b"></a>**What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06483)* · [Paper](https://arxiv.org/abs/2611.06483) · [Project](https://rethinking-agentic-rl.github.io/)<br>
  Kejian Zhu et al. · The Key Laboratory of Cognition and Decision Intelligence for Complex Systems, Institute of Automation, Chinese Academy of Sciences; School of Artificial Intelligence, University of Chinese Academy of Sciences; Tsinghua University
- <a id="paper-3d712e5697170e0c"></a>**What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40749)* · [Paper](https://arxiv.org/abs/2612.40749) · [Code](https://github.com/lauvlalala/EpiC)<br>
  Yongkang Yang et al. · Tencent, WorkBuddy Team; Zhejiang University; Tsinghua University
- <a id="paper-4f81071420d385cd"></a>**What Makes Good Data for Training Coding Agents? A Systematic Study on SWE-Gym** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30207)* · [Paper](https://arxiv.org/abs/2611.30207) · [Code](https://github.com/Arist12/SWE-Gym-Verified) · [Dataset](https://huggingface.co/datasets/Arist12/SWE-Gym-Verified) · [Project](https://arist12.github.io/writing/swe-gym-verified/)<br>
  Yikai Zhang et al. · AMD; University of Michigan; Tulane University; +4 institutions
- <a id="paper-bb834545ea072825"></a>**When Every Rollout Fails: Splicing Learner-Conditioned Options into Long-Horizon Agent RL** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34777)* · [Paper](https://arxiv.org/abs/2611.34777)<br>
  Haowen Hou, Yicheng Liu, Zhen Huang, Jiaqi Wang · Shanghai Jiao Tong University; Shanghai Innovation Institute; JD.com
- <a id="paper-608a9b8719135fd2"></a>**When Fine-Grained Credit Assignment Helps and Hurts: Multimodal Agentic Reinforcement Learning through Video Editing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35497)* · [Paper](https://arxiv.org/abs/2610.35497) · [Project](https://leizhao7.github.io/videoedit/) · [Code](https://github.com/leizhao7/video-editing-credit-assignment) · [HF Model](https://huggingface.co/leizhao7/VideoEdit-Qwen3.5-9B) · [HF Model](https://huggingface.co/leizhao7/VideoEdit-Qwen3.6-35B-A3B)<br>
  Lei Zhao, Zongheng Cao, Xinyu Hu · University of Pennsylvania; Philo Labs
- <a id="paper-8741373104a1068a"></a>**When Requirements Interact: Scaling Long-Horizon Coding via Interdependent Specifications** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40256)* · [Paper](https://arxiv.org/abs/2610.40256)<br>
  Yishuo Cai et al. · LLM Core, Xiaomi; Peking University; University of Hong Kong
- <a id="paper-9e5da08c24c810d8"></a>**When Solver Progress Outruns Selection in Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12902)* · [Paper](https://arxiv.org/abs/2612.12902)<br>
  ZhenDong Zhang et al. · Phancy Group; Beijing Institute of Technology, Zhuhai; Zhejiang University; +2 institutions
- <a id="paper-8b271ec8d0b4131d"></a>**When to Respond, Where to Ground: Streaming 3D Affordance Grounding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34067)* · [Paper](https://arxiv.org/abs/2611.34067)<br>
  Wenting Luan et al. · National University of Defense Technology; National University of Singapore; The Chinese University of Hong Kong, Shenzhen
- <a id="paper-29b6bdf1923373d0"></a>**Where Research Ideation Begins: Forward-Citation Supervision for Actionable Limitation Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23038)* · [Paper](https://arxiv.org/abs/2610.23038)<br>
  Liyang Zhao, Yong Cao, Haibin Ling · Westlake University; University of Tübingen
- <a id="paper-fc9f7fe1ec631cff"></a>**Where to Learn and How Far to Roll Out: Efficient Adaptive Training for GUI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39251)* · [Paper](https://arxiv.org/abs/2610.39251)<br>
  Yuxiang Chai et al. · Alibaba Token Hub, Alibaba Group; MMLab, The Chinese University of Hong Kong
- <a id="paper-dd0575522a340479"></a>**WorkFactory: Turning Professional Intents into Executable Work for Scalable Agent Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37161)* · [Paper](https://arxiv.org/abs/2610.37161) · [Project](https://github.com/IQuestLab/WorkFactory)<br>
  Ziyang Zeng et al. · IQuest Research; Zhejiang University; Gaoling School of Artificial Intelligence, Renmin University of China; +3 institutions
- <a id="paper-01406572f72cbacf"></a>**WorldBridge: Bridging Video and Action for Task Generalization in World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40748)* · [Paper](https://arxiv.org/abs/2610.40748) · [Project](https://worldbridge-jd.github.io/)<br>
  WorldBridge Team et al. · Joy Future Academy
- <a id="paper-749d86b447334aca"></a>**WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11709)* · [Paper](https://arxiv.org/abs/2612.11709) · [Project](https://polyu-vclab.github.io/WorldGround3D-page/) · [Project](https://huggingface.co/spaces/VCLab-PolyU/WorldGround3D) · [Code](https://github.com/PolyU-VCLab/WorldGround3D) · [Dataset](https://huggingface.co/datasets/VCLab-PolyU/WorldGround3D-Data) · [Dataset](https://huggingface.co/datasets/VCLab-PolyU/WorldGround3D-Bench) · [HF Model](https://huggingface.co/VCLab-PolyU/WorldGround3D-2B)<br>
  Shihao Wang et al. · The Hong Kong Polytechnic University; NVIDIA
- <a id="paper-b5155407e70463f2"></a>**WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30215)* · [Paper](https://arxiv.org/abs/2612.30215) · [Code](https://github.com/ZYT-AIM/WorldWalker) · [Code](https://github.com/ZYT-AIM/verl-WorldWalker)<br>
  Yang Zhou et al. · Zhejiang University; Zhuoyu Technology; Beihang University; +2 institutions
- <a id="paper-a97d27e9c3a33c95"></a>**WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47164)* · [Paper](https://arxiv.org/abs/2612.47164) · [Project](https://worv-ai.github.io/worv-0/)<br>
  Suhwan Choi et al. · MAUM.AI; Seoul National University; KAIST; +1 institutions
- <a id="paper-421cc907510c173a"></a>**Xiaomi-Lens-0 Technical Report** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23279)* · [Paper](https://arxiv.org/abs/2610.23279) · [Project](https://seerray-lab.github.io/Xiaomi-Lens-0/) · [Code](https://github.com/SeerRay-Lab/Xiaomi-Lens-0) · [HF Model](https://huggingface.co/SeerRay-Lab/Xiaomi-Lens-0) · [Dataset](https://huggingface.co/datasets/SeerRay-Lab/LensBench)<br>
  Pei Fu et al. · Xiaoai Plus; SeerRay Team
- <a id="paper-7c8eed9919bc8ff0"></a>**ZeroSphere: Multi-Evidence Open-Set Recognition for Wi-Fi Intrusion Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03530)* · [Paper](https://arxiv.org/abs/2612.03530)<br>
  Yassine Himeur et al. · University of Dubai; University Mohamed El Bachir El Ibrahimi of Bordj Bou Arreridj; Macquarie University
- <a id="paper-a81baa5d2f5ff6cf"></a>**ZeroVLN: Learning to Navigate without Supervised Fine-Tuning of the VLM Brain** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26414)* · [Paper](https://arxiv.org/abs/2611.26414) · [Code](https://github.com/hzx122/ZeroVLN) · [HF Model](https://huggingface.co/hzxllll/ZeroVLN)<br>
  Zixuan Huang et al. · Beihang University; Zhuoyu Technology; Zhejiang University
- <a id="paper-6f50cf31e6c5a7e2"></a>**ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09708)* · [Paper](https://arxiv.org/abs/2612.09708) · [Code](https://github.com/zgcagi/ZGCM-1.5) · [Project](https://zgcagi.github.io/ZGCM-1.5/) · [HF Model](https://huggingface.co/zgcagi/ZGCM-1.5-27B) · [Dataset](https://huggingface.co/datasets/zgcagi/ZGCM-1.5-Data)<br>
  ZGCM Team · Zhongguancun Academy; Zhongguancun Institute of Artificial Intelligence
- <a id="paper-011638e46489f0f9"></a>**Zooming without Zooming v2: From Seeing Details to Connecting Evidence for Generalizable Multimodal Perception** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37037)* · [Paper](https://arxiv.org/abs/2610.37037) · [Code](https://github.com/inclusionAI/Zooming-without-Zooming-v2) · [Dataset](https://huggingface.co/datasets/inclusionAI/ZwZ2-RL-VQA) · [HF Model](https://huggingface.co/inclusionAI/ZwZ2-4B) · [HF Model](https://huggingface.co/inclusionAI/ZwZ2-9B) · [HF Model](https://huggingface.co/inclusionAI/ZwZ2-27B)<br>
  Lai Wei et al. · School of Computer Science, Shanghai Jiao Tong University; Ant Group; Zhongguancun Academy; +2 institutions
- <a id="paper-8505165d1dd07a5b"></a>**ZoomLynx: Learning to Zoom In on What Matters** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40816)* · [Paper](https://arxiv.org/abs/2611.40816) · [Project](https://skywalker-yqz.github.io/ZoomLynx/) · [Code](https://github.com/Skywalker-yqz/ZoomLynx) · [HF Model](https://huggingface.co/Skywalker0410/ZoomLynx) · [Dataset](https://huggingface.co/datasets/Skywalker0410/Aperture-580)<br>
  Wei Wei et al. · XPeng Inc.; Peking University; The University of Hong Kong; +4 institutions

### 2025

- <a id="agentevolver"></a>**AgentEvolver: Towards Efficient Self-Evolving Agent System** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2511.10395)* · [Paper](https://arxiv.org/abs/2511.10395) · [Code](https://github.com/modelscope/AgentEvolver) · [Project](https://modelscope.github.io/AgentEvolver/)<br>
  Yunpeng Zhai et al. · Tongyi Lab, Alibaba Group
- <a id="f09"></a>**DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning** · *[Nature 2025](https://www.nature.com/articles/s41586-025-09422-z)* · [Paper](https://arxiv.org/abs/2501.12948) · [Code](https://github.com/deepseek-ai/DeepSeek-R1) · [HF Model](https://huggingface.co/deepseek-ai/DeepSeek-R1)<br>
  DeepSeek-AI
- <a id="r01"></a>**RAGEN: Understanding Self-Evolution in LLM Agents via Multi-Turn Reinforcement Learning** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2504.20073)* · [Paper](https://arxiv.org/abs/2504.20073) · [Code](https://github.com/RAGEN-AI/RAGEN) · [Project](https://ragen-ai.github.io/)<br>
  Zihan Wang et al. · Northwestern University; University of Washington; Stanford University; +4 institutions
- <a id="search-r1"></a>**Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning** · *[COLM 2025](https://arxiv.org/abs/2503.09516)* · [Paper](https://arxiv.org/abs/2503.09516) · [Code](https://github.com/PeterGriffinJin/Search-R1) · [HF Collection](https://huggingface.co/collections/PeterJinGo/search-r1-67d1a021202731cb065740f5) · [HF Model (7B)](https://huggingface.co/PeterJinGo/SearchR1-nq_hotpotqa_train-qwen2.5-7b-em-ppo) · [HF Dataset](https://huggingface.co/datasets/PeterJinGo/nq_hotpotqa_train)<br>
  Bowen Jin et al. · University of Illinois Urbana-Champaign; University of Massachusetts Amherst; Google Cloud AI Research
- <a id="r10"></a>**WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning** · *[ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c66e1fcc9691aae706250638f36f681b-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2411.02337) · [Code](https://github.com/THUDM/WebRL) · [HF Model (GLM-9B)](https://huggingface.co/THUDM/webrl-glm-4-9b) · [HF Model (Llama-8B)](https://huggingface.co/THUDM/webrl-llama-3.1-8b) · [HF Model (Llama-70B)](https://huggingface.co/THUDM/webrl-llama-3.1-70b) · [HF Reward Model](https://huggingface.co/THUDM/webrl-orm-llama-3.1-8b)<br>
  Zehan Qi et al. · Tsinghua University; Zhipu AI

### 2024

- <a id="agenttuning"></a>**AgentTuning: Enabling Generalized Agent Abilities for LLMs** · *[Findings of ACL 2024](https://aclanthology.org/2024.findings-acl.181/)* · [Paper](https://arxiv.org/abs/2310.12823) · [Code](https://github.com/THUDM/AgentTuning) · [Project](https://thudm.github.io/AgentTuning/) · [HF Model (70B)](https://huggingface.co/THUDM/agentlm-70b) · [HF Dataset](https://huggingface.co/datasets/THUDM/AgentInstruct)<br>
  Aohan Zeng et al. · Tsinghua University; Zhipu.AI
- <a id="restem"></a>**Beyond Human Data: Scaling Self-Training for Problem-Solving with Language Models** · *[TMLR 2024](https://arxiv.org/abs/2312.06585)* · [Paper](https://arxiv.org/abs/2312.06585)<br>
  Avi Singh et al. · Google DeepMind; Mila
- <a id="eureka"></a>**Eureka: Human-Level Reward Design via Coding Large Language Models** · *[ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/70c26937fbf3d4600b69a129031b66ec-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2310.12931) · [Project](https://eureka-research.github.io) · [Code](https://github.com/eureka-research/Eureka)<br>
  Yecheng Jason Ma et al. · NVIDIA; University of Pennsylvania; California Institute of Technology; +1 institutions
- <a id="r07"></a>**Re-ReST: Reflection-Reinforced Self-Training for Language Agents** · *[EMNLP 2024](https://aclanthology.org/2024.emnlp-main.861/)* · [Paper](https://arxiv.org/abs/2406.01495) · [Code](https://github.com/PlusLabNLP/Re-ReST)<br>
  Zi-Yi Dou et al. · UCLA

### 2023

- <a id="meta-causal"></a>**A Meta-Reinforcement Learning Algorithm for Causal Discovery** · *[CLeaR 2023](https://proceedings.mlr.press/v213/sauter23a.html)* · [Paper](https://arxiv.org/abs/2207.08457) · [Code](https://github.com/sa-and/MCD)<br>
  Andreas Sauter, Erman Acar, Vincent François-Lavet · Vrije Universiteit Amsterdam; University of Amsterdam
- <a id="rest-react"></a>**ReST meets ReAct: Self-Improvement for Multi-Step Reasoning LLM Agent** · *[arXiv 2023 (preprint)](https://arxiv.org/abs/2312.10003)* · [Paper](https://arxiv.org/abs/2312.10003)<br>
  Renat Aksitov et al. · Google Research; Google DeepMind; Google

### 2022

- <a id="star"></a>**STaR: Bootstrapping Reasoning With Reasoning** · *[NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/639a9a172c044fbb64175b5fad42e9a5-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2203.14465)<br>
  Eric Zelikman, Yuhuai Wu, Jesse Mu, Noah D. Goodman · Stanford University; Google Research

### 2021

- <a id="f01"></a>**Deep Adaptive Design Amortizing Sequential Bayesian Experimental Design** · *[ICML 2021](https://proceedings.mlr.press/v139/foster21a.html)* · [Paper](https://proceedings.mlr.press/v139/foster21a.html) · [Code](https://github.com/ae-foster/dad)<br>
  Adam Foster, Desi R Ivanova, Ilyas Malik, Tom Rainforth · University of Oxford

### 2020

- <a id="f02"></a>**VariBAD: A Very Good Method for Bayes-Adaptive Deep RL via Meta-Learning** · *[ICLR 2020](https://arxiv.org/abs/1910.08348)* · [Paper](https://arxiv.org/abs/1910.08348) · [Code](https://github.com/lmzintgraf/varibad)<br>
  Luisa Zintgraf et al. · University of Oxford; Latent Logic; Microsoft Research

### 2019

- <a id="c02"></a>**Causal Reasoning from Meta-reinforcement Learning** · *[arXiv 2019 (preprint)](https://arxiv.org/abs/1901.08162)* · [Paper](https://arxiv.org/abs/1901.08162)<br>
  Ishita Dasgupta et al. · DeepMind; UCL; Harvard University

### 2017

- <a id="r08"></a>**Hindsight Experience Replay** · *[NeurIPS 2017](https://proceedings.neurips.cc/paper_files/paper/2017/hash/453fadbd8a1a3af50a9df4df899537b5-Abstract.html)* · [Paper](https://arxiv.org/abs/1707.01495)<br>
  Marcin Andrychowicz et al. · OpenAI

### 1999

- <a id="f08"></a>**Policy Invariance under Reward Transformations Theory and Application to Reward Shaping** · *[ICML 1999](https://people.eecs.berkeley.edu/~russell/papers/icml99-shaping.pdf)* · [Paper](https://ai.stanford.edu/~ang/papers/shaping-icml99.pdf) · [Author PDF](https://people.eecs.berkeley.edu/~russell/papers/icml99-shaping.pdf)<br>
  Andrew Y. Ng, Daishi Harada, Stuart Russell · UC Berkeley

[↑ Contents](#contents)

<a id="adaptation"></a>

## 🔄 Continual Discovery

*How can agents learn from ongoing investigations?*

### 2026

- <a id="paper-fb225ddb02e2ff21"></a>**A Recursive Self-Improving Harness for Training-Free Generalist Navigation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34244)* · [Paper](https://arxiv.org/abs/2612.34244)<br>
  Zeyu Jiang, Yufei Zhang, Changqing Zhou, Changhao Chen · The Hong Kong University of Science and Technology (Guangzhou); The Hong Kong University of Science and Technology
- <a id="paper-cec4915f9b766cef"></a>**A Self-Exploring and Self-Evolving Paradigm for Adaptive Edge AI Development** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01377)* · [Paper](https://arxiv.org/abs/2611.01377)<br>
  Leming Shen et al. · The Hong Kong Polytechnic University; University of Cambridge; University College London
- <a id="paper-f75545d19e8b67be"></a>**AeroRSI: Recursive Self-Improvement for Aerial Vision-Language Navigation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24077)* · [Paper](https://arxiv.org/abs/2611.24077) · [Project](https://starsholic.github.io/AeroRSI/)<br>
  Shiwei Wu et al. · SIGS, Tsinghua University; Department of Electronic Engineering, Tsinghua University; Foshan University; +1 institutions
- <a id="paper-e8c2f49fbd5a7edf"></a>**AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38166)* · [Paper](https://arxiv.org/abs/2612.38166) · [Project](https://github.com/yangliuav/AF-JEV)<br>
  Yang Liu et al. · Meta
- <a id="paper-ae2e3ecfc6e3f7c0"></a>**Agent Learning from Single-Feedback Deployment Experience** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35765)* · [Paper](https://arxiv.org/abs/2611.35765) · [Code](https://github.com/trxcc/SRE) · [Dataset](https://huggingface.co/datasets/trxcc2002/DEAL-RS) · [Dataset](https://huggingface.co/datasets/trxcc2002/DEAL-WS) · [HF Model](https://huggingface.co/trxcc2002/DEAL-RS-Gemma) · [HF Model](https://huggingface.co/trxcc2002/DEAL-WS-Gemma) · [HF Model](https://huggingface.co/trxcc2002/DEAL-RS-Qwen) · [HF Model](https://huggingface.co/trxcc2002/DEAL-WS-Qwen)<br>
  Rong-Xi Tan et al. · Nanjing University; Shanghai Artificial Intelligence Laboratory; Shanghai Jiao Tong University; +4 institutions
- <a id="paper-31bed9d45d7a21d1"></a>**AlphaResearch: A Self-Evolving Agentic Approach for Alpha Mining and Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30481)* · [Paper](https://arxiv.org/abs/2612.30481)<br>
  Zhehao Yin et al. · SenseTime Research; University of Science and Technology of China
- <a id="paper-fa4b49243a6ab2fc"></a>**ANCHOR: Adaptive Non-parametric Continual Hyperspherical Open-set Recognition for Home-Robot Object Recognition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34851)* · [Paper](https://arxiv.org/abs/2612.34851)<br>
  Rishav Kumar, Darshita Jain, Anima Majumder · TCS Research, Bengaluru
- <a id="paper-0ffd35130fc956d4"></a>**AnyAct: Universal Action for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.37025)* · [Paper](https://arxiv.org/abs/2609.37025) · [Code](https://github.com/HKUDS/AnyTool)<br>
  Lingrui Xu et al. · The University of Hong Kong
- <a id="paper-ca0e651c6c1996d5"></a>**AOPSI: Assisted On-Policy Self-Improvement for World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07980)* · [Paper](https://arxiv.org/abs/2612.07980)<br>
  Jaden Park, Yiqun Mei, Yong Jae Lee, Shraman Pramanick · Adobe Research; University of Wisconsin–Madison
- <a id="paper-6f63cd1d3b1feb5c"></a>**Are Self-Evolving Agents Continual Learners?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25858)* · [Paper](https://arxiv.org/abs/2610.25858)<br>
  Xiaoyin Chen et al. · Mila – Quebec AI Institute; Université de Montréal; Google DeepMind
- <a id="paper-2fb42fa5fa3e9829"></a>**ARISE: Practical Self-Evolving Memory for Accurate and Cost-Efficient Enterprise Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23588)* · [Paper](https://arxiv.org/abs/2611.23588)<br>
  Jiangyun Zhang et al. · Amazon
- <a id="paper-192e4a6d19b7715f"></a>**ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24235)* · [Paper](https://arxiv.org/abs/2612.24235)<br>
  Mu Huang et al. · Fudan University; Robbyant, Ant Group; Shanghai Jiao Tong University; +3 institutions
- <a id="t13"></a>**ASCENT: Online Test-Time Training of Long-Horizon Agents via Self-Distillation of Verified Experience** · *[arXiv 2026 (preprint)](https://arxiv.org/html/2610.05303v1)* · [Paper](https://arxiv.org/html/2610.05303v1) · [Project](https://artificer-ai-lab.github.io/ASCENT/)<br>
  Haodong Lu, Dong Gong · UNSW Sydney
- <a id="paper-a882ab01aedd0b1c"></a>**Asynchronous Agentic Poisoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06851)* · [Paper](https://arxiv.org/abs/2612.06851)<br>
  Guangnian Wan, Shizun Wang, Qi Li, Xinchao Wang · National University of Singapore
- <a id="paper-1f32d81d448901ed"></a>**AuraWorld: An Agent Harness for Self-Evolving Code to World** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26709)* · [Paper](https://arxiv.org/abs/2612.26709) · [Project](https://auraworld-project.github.io/) · [Code](https://github.com/NoizAI/AuraWorld) · [HF Model](https://huggingface.co/NoizAI/AuraWorld)<br>
  Yaqi Zhao et al. · The Hong Kong University of Science and Technology; Noiz AI; Shanghai Film Academy, Shanghai University
- <a id="paper-b0e862cd337d77ff"></a>**AutoRSI: Recursive Self-Improvement for End-to-End Autonomous Driving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34776)* · [Paper](https://arxiv.org/abs/2612.34776)<br>
  Jiwei Yang et al. · School of Vehicle and Mobility, Tsinghua University
- <a id="paper-94ab554ffc39816c"></a>**Beyond Successor Accuracy: State Retention for Recursive Self-Improvement in Recommendation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.07105)* · [Paper](https://arxiv.org/abs/2610.07105) · [Code](https://github.com/Jinfeng-Xu/RecRSI)<br>
  Jinfeng Xu et al. · The University of Hong Kong; The Hong Kong Polytechnic University; The Hong Kong University of Science and Technology; +1 institutions
- <a id="paper-025ebc86b1a437d5"></a>**Boosting Class-Incremental Learning with Vision-Language Model via Test-Time Calibration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38324)* · [Paper](https://arxiv.org/abs/2612.38324) · [Code](https://github.com/z1968357787/TTCCL)<br>
  Zhiping Zhou et al. · School of Computer Science and Engineering, Sun Yat-sen University, Guangzhou, China; Peng Cheng Laboratory, Shenzhen, China; Key Laboratory of Machine Intelligence and Advanced Computing, MOE, Guangzhou, China; +1 institutions
- <a id="paper-ae8cd0aae3f0a9a9"></a>**Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32238)* · [Paper](https://arxiv.org/abs/2611.32238) · [Project](https://kaipengfang.github.io/bapl-agentic-manip)<br>
  Kaipeng Fang et al. · University of Electronic Science and Technology of China; Shanghai Artificial Intelligence Laboratory; Tongji University; +1 institutions
- <a id="paper-b63eb380f793e8cb"></a>**Can Coding Agents Sustain Continual Evolution without Forgetting?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03219)* · [Paper](https://arxiv.org/abs/2611.03219) · [Code](https://github.com/THU-Agent/continual-harness-evolution)<br>
  Shangziqi Zhao, Yitong Zhang, Jia Li · Tsinghua University
- <a id="paper-acc620c8c3d90b39"></a>**Can Large Language Model Agents Learn by Watching Tutorial Videos?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01460)* · [Paper](https://arxiv.org/abs/2611.01460)<br>
  Haoyu Zhao, Zafeirios Fountas, Jun Wang · University College London
- <a id="paper-88ed6b4d7523fe2d"></a>**Can Test-Time Memory Evolution Outperform Test-Time Training for Scientific Discovery?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32046)* · [Paper](https://arxiv.org/abs/2610.32046) · [Code](https://github.com/yepengliu/TTME)<br>
  Yepeng Liu et al. · UC Santa Barbara; UC Berkeley
- <a id="paper-469b168f239f43c8"></a>**CARE: Grounded Recursive Self-Improvement for Production Customer-Service Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02839)* · [Paper](https://arxiv.org/abs/2611.02839)<br>
  Yanbei Jiang et al. · AI and Data Team, Keeta, Meituan; University of Melbourne; Fudan University
- <a id="paper-63c5fd925e9f2dcd"></a>**ChartEvo: Self-Evolving Agent Harnesses for Long-Tail Chart Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28282)* · [Paper](https://arxiv.org/abs/2610.28282)<br>
  Qi Wang et al. · State Key Laboratory of Multimodal Artificial Intelligence Systems, CASIA; School of Artificial Intelligence, University of Chinese Academy of Sciences; New Laboratory of Pattern Recognition, CASIA; +1 institutions
- <a id="paper-938b2e2f20505a69"></a>**CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35114)* · [Paper](https://arxiv.org/abs/2612.35114) · [Code](https://github.com/Azhou0/CLS-RSI)<br>
  Ziyang Zhou et al. · Nanyang Technological University; Huazhong University of Science and Technology; Carnegie Mellon University
- <a id="paper-c8a6179974a0dfa2"></a>**Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40749)* · [Paper](https://arxiv.org/abs/2611.40749) · [Code](https://github.com/AIGeeksGroup/Code2RSI) · [Project](https://aigeeksgroup.github.io/Code2RSI)<br>
  Jingyu Hu et al. · University of Bristol; School of Computer Science, Peking University
- <a id="paper-3e81610e46058692"></a>**CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45872)* · [Paper](https://arxiv.org/abs/2612.45872)<br>
  Fangfei Liu, Fan Liu, Jindong Han · Beijing Institute of Technology; The Hong Kong University of Science and Technology (Guangzhou); Shandong University
- <a id="paper-7f537879bf2ffb4a"></a>**CoEvolve: Self-Evolving Code Policies from Skills to Strategies for Humanoid Robots** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23288)* · [Paper](https://arxiv.org/abs/2610.23288)<br>
  Zicheng Liu et al. · Peking University; Renmin University of China; Beijing XYZ Embodied AI Co., Ltd.; +1 institutions
- <a id="paper-deabec7a20ec6fb3"></a>**Compatible Multimodal Continual Learning Across Model Upgrades** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05233)* · [Paper](https://arxiv.org/abs/2612.05233) · [Code](https://github.com/marco-garosi/CoBe) · [Project](https://cobe.marcogarosi.com/)<br>
  Marco Garosi et al. · University of Trento; Politecnico di Torino; Fondazione Bruno Kessler
- <a id="paper-e11066052178cad8"></a>**Compile Away Uncertainty: Self-Evolving Agent Skills via Programmatic Compilation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39508)* · [Paper](https://arxiv.org/abs/2610.39508)<br>
  Chengyu Yang et al. · East China Normal University; China University of Geoscience
- <a id="paper-3a6bdcb72c48a73f"></a>**Composable Soft-Prompt Distillation of RL Experts: Toward Continual Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27376)* · [Paper](https://arxiv.org/abs/2611.27376) · [Code](https://github.com/UCSB-AI/CSPD) · [Dataset](https://huggingface.co/datasets/ucsbai/cspd)<br>
  Zhen Zhang et al. · University of California, Santa Barbara; Carnegie Mellon University; University of California, Santa Cruz; +13 institutions
- <a id="paper-99f0601838e26364"></a>**Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for Continual Multimodal Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32044)* · [Paper](https://arxiv.org/abs/2612.32044) · [Code](https://github.com/AMAP-ML/DiGPro)<br>
  Chengxiang Huang et al. · Amap Alibaba; University of Tübingen; University of New South Wales; +1 institutions
- <a id="paper-16d24bea815c572a"></a>**Continual Event Recognition for Autonomous Optical Network Monitoring** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16038)* · [Paper](https://arxiv.org/abs/2611.16038)<br>
  Khouloud Abdelli · Nokia Bell Labs
- <a id="paper-7c2200c3b06de2c1"></a>**Continual Facial Deepfake Detection Using Relative Representations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18270)* · [Paper](https://arxiv.org/abs/2612.18270) · [Project](https://niccobiondi.github.io/projects/cfd-rr/) · [Code](https://github.com/NiccoBiondi/CVIU2026_CFD-RR)<br>
  Gianluca Giuliani et al. · Independent Researcher; University of Florence; University of Trento; +2 institutions
- <a id="paper-448129bb317feb1a"></a>**Contrastive Self-Distillation from User Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35151)* · [Paper](https://arxiv.org/abs/2612.35151) · [Code](https://github.com/bebr2/CoSD)<br>
  Changyue Wang et al. · Tsinghua University; Tencent Hunyuan
- <a id="paper-170b1b3638167106"></a>**CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34071)* · [Paper](https://arxiv.org/abs/2612.34071) · [Project](https://cyw-3d.github.io/projects/CoSiT/)<br>
  Yongwei Chen, Zexin He, Zhi Hou, Xingang Pan · S-Lab, Nanyang Technological University; ACE Robotics
- <a id="paper-68c4d078d5e76020"></a>**CoSMO: Conformal Semantic Mapping for Open-World Safe Robot Navigation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18321)* · [Paper](https://arxiv.org/abs/2610.18321) · [Project](https://yangming911.github.io/cosmo-page/)<br>
  Shuqi Wang et al. · Shanghai Jiao Tong University; Shanghai Innovation Institute; Fudan University
- <a id="paper-5ff961211382d518"></a>**Counterfactual Self-Evolving Agents for Evidence-Grounded Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.32870)* · [Paper](https://arxiv.org/abs/2609.32870)<br>
  Xing Han et al. · Johns Hopkins University; MIT; University of Texas at Austin; +1 institutions
- <a id="paper-78a114c2df605959"></a>**CurvDelta: Low-Curvature Delta Modeling For Surgical Learning and Unlearning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24654)* · [Paper](https://arxiv.org/abs/2611.24654) · [Project](https://xiaozi-max.github.io/CurvDelta/)<br>
  Zeguan Xiao et al. · Shanghai University of Finance and Economics; Alibaba Group; Southern University of Science and Technology
- <a id="paper-4bd61eafe4f2ad4e"></a>**Darwin-Claw: Environment-Adaptive Experience Consolidation for Recursively Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23574)* · [Paper](https://arxiv.org/abs/2610.23574)<br>
  Mingze Yin et al. · Zhejiang University; Tencent; Zhongguancun Academy
- <a id="paper-d9d89eb166cc0963"></a>**Dataset as Policy: Generalizing Dexterity through Agentic Composition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14378)* · [Paper](https://arxiv.org/abs/2612.14378) · [Project](https://jingliangli.com/DaP/) · [Dataset](https://huggingface.co/datasets/Sharpa-Robotics/SharpaDex-v1.0)<br>
  Jingliang Li et al. · Sharpa Robotics; Nanyang Technological University
- <a id="paper-c957a0f75278243d"></a>**Decoupled Predictive Decision Making: A Shared Conditional Predictor for Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02075)* · [Paper](https://arxiv.org/abs/2611.02075)<br>
  Lang Mo et al. · Stable AI; Tsinghua University
- <a id="paper-46525b2349ebc776"></a>**DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15199)* · [Paper](https://arxiv.org/abs/2612.15199) · [Project](https://dejaworld.github.io)<br>
  Zheng Cao et al. · UMass Amherst
- <a id="paper-9d2d85dadea50c76"></a>**Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35514)* · [Paper](https://arxiv.org/abs/2612.35514) · [Project](https://simon-agentic-humanoid.github.io/)<br>
  Runpei Dong, Xialin He, Saurabh Gupta, C. Karen Liu · UIUC; Amazon FAR; Stanford University
- <a id="paper-8c25de7e3b883e2e"></a>**Do Self-Evolving Skills Generalize to Held-Out Tasks?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39148)* · [Paper](https://arxiv.org/abs/2609.39148)<br>
  Xihao Piao, Zifeng Wang, Zheng Chen · Osaka University
- <a id="paper-eb14eb0a2555fec3"></a>**DoppelVet: Comparative Safety Verification for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29306)* · [Paper](https://arxiv.org/abs/2611.29306)<br>
  Yifan Duan et al. · UNSW Sydney
- <a id="paper-e3723c6ce79f7d4c"></a>**DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.51192)* · [Paper](https://arxiv.org/abs/2612.51192) · [Project](https://projects.thelabone.org/dreamone/)<br>
  Junyu Zhang et al. · University of Pennsylvania; Princeton University; Amazon FAR; +2 institutions
- <a id="paper-ef110106d074ab14"></a>**DriveDreamer-RSI: Recursive Self-Improvement of Driving Perception and Agentic Data Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30671)* · [Paper](https://arxiv.org/abs/2611.30671)<br>
  Dingyi Yao et al. · GigaAI; Tsinghua University
- <a id="paper-274759ea4fce57e7"></a>**EASE: Behavior-Adaptive Skill Curation for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36746)* · [Paper](https://arxiv.org/abs/2609.36746)<br>
  Zhen Xiong, Qiaoyu Tan · New York University; New York University Shanghai
- <a id="paper-895d8b3bbc382784"></a>**eDIAR: Training-Free Open-Speaker Streaming Diarization for Long Meetings and Large Archives via e-means** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18529)* · [Paper](https://arxiv.org/abs/2611.18529) · [Project](https://kyudan1.github.io/eDIAR/) · [HF Model](https://huggingface.co/Kyudan/eDIAR)<br>
  Kyudan Jung et al. · KAIST AI; Ewha W. University
- <a id="paper-8879ae0e381f80ac"></a>**Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27689)* · [Paper](https://arxiv.org/abs/2611.27689) · [Project](https://embodied-harness.github.io/)<br>
  Zhenxuan Fan et al. · Zhejiang University; Huazhong University of Science and Technology
- <a id="paper-8e422795873eb25c"></a>**EmbodiedEvo: Self-Evolving Coding Agent For Physical Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18867)* · [Paper](https://arxiv.org/abs/2610.18867) · [Project](https://lab.einsia.ai/embodiedevo/) · [Code](https://github.com/Einsia/EmbodiedEvo)<br>
  Wenyi Li et al. · Navers Lab; Einsia.AI; Tsinghua University
- <a id="paper-b56cec7975dcc6e9"></a>**EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03276)* · [Paper](https://arxiv.org/abs/2612.03276)<br>
  Zhifeng Gu et al. · Spatial Intelligence Group, The Hong Kong Polytechnic University; XPENG Robotics
- <a id="paper-d27b79ad52026607"></a>**EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38905)* · [Paper](https://arxiv.org/abs/2609.38905)<br>
  Haoran Lang et al. · ShanghaiTech University; InstAdapt
- <a id="paper-baf0c324b7542809"></a>**EmoHarness: Boosting Multimodal Emotion Understanding with Meta-Harness Evolving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11994)* · [Paper](https://arxiv.org/abs/2611.11994) · [Project](https://emo-harness.github.io) · [Code](https://github.com/Emo-Harness/EmoHarness)<br>
  Fenghai Li et al. · University of Illinois Urbana-Champaign; University of California, Davis; Stanford University
- <a id="paper-00609d1ae3cc785c"></a>**Endogenous Forgetting in RL Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35529)* · [Paper](https://arxiv.org/abs/2611.35529)<br>
  Jingyan Shen, Stephanie Milani, Akshay Krishnamurthy, Jordan T. Ash · New York University; Microsoft Research NYC
- <a id="paper-d20bb21bfca9c7c3"></a>**Energy Ring: Stabilizing Feature Energy for Reliable Test-Time Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14525)* · [Paper](https://arxiv.org/abs/2610.14525) · [Code](https://github.com/LeTianL-TT/ER-for-TTD)<br>
  Tianle Liu et al. · School of Electronics and Information Engineering, Suzhou University of Science and Technology; Computer Vision Center, Universitat Autònoma de Barcelona; College of Computer Science, Northwest University; +4 institutions
- <a id="paper-8d8f622093b5e50c"></a>**Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38896)* · [Paper](https://arxiv.org/abs/2612.38896) · [Code](https://github.com/Tim-Siu/cdup) · [Project](https://timxsy.com/cdup/)<br>
  Shuyao Xu et al. · University of Virginia; National University of Singapore; Stanford University; +1 institutions
- <a id="paper-f128cef6245387b0"></a>**EvoAD: Self-Evolving Autonomous Driving via Latent World-Model Guided Post-hoc Reflection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23886)* · [Paper](https://arxiv.org/abs/2610.23886)<br>
  Junjie Yang et al. · The Hong Kong University of Science and Technology; The Hong Kong University of Science and Technology (Guangzhou); The Chinese University of Hong Kong, Shenzhen; +2 institutions
- <a id="paper-dc5079437446d0d5"></a>**EvoBelief: Falsifiable World Models for Self-Improving LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.12789)* · [Paper](https://arxiv.org/abs/2610.12789)<br>
  Janet Wang et al. · Tulane University; Amazon
- <a id="paper-ebebe948240eeb3e"></a>**EvoDex: Unlocking Complex Dexterous Manipulation with Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32395)* · [Paper](https://arxiv.org/abs/2612.32395) · [Project](https://matrix0721.github.io/Evodex_page/)<br>
  Jiadong Pan, Juncheng Mu, Boyi Li · The Chinese University of Hong Kong; Tsinghua University
- <a id="paper-85f8d8d86ab1961e"></a>**EvoGroup: A Self-Evolving Harness for Group Agents in Shared Contexts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03868)* · [Paper](https://arxiv.org/abs/2611.03868) · [Code](https://github.com/BigggFatttRabittt/EvoGroup)<br>
  Xinyi Xu et al. · Sun Yat-sen University; Longcat Team, Meituan Inc.
- <a id="paper-2b33f6b48d079e59"></a>**Evolving Pixel-Based Game Agent: Generalizable Strategy Learning from Open-World Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36945)* · [Paper](https://arxiv.org/abs/2611.36945)<br>
  Xinyu Liu et al. · Sichuan University; Engineering Research Center of Machine Learning and Industry Intelligence, Ministry of Education; Institute of High Performance Computing, Agency for Science, Technology and Research (A*STAR)
- <a id="paper-9cb4fd90a578a1f8"></a>**Evolving to Match Capabilities: Improving Harness Self-Evolution via Skill Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33024)* · [Paper](https://arxiv.org/abs/2610.33024) · [Project](https://zhihaoyang30.github.io/skill-adaptation/)<br>
  Zhihao Yang et al. · University of Chinese Academy of Sciences; Independent Researcher; University of California, Santa Cruz; +4 institutions
- <a id="paper-4faf84fcc2c0dce6"></a>**EvolvingBrain: An Adaptive Skill System for Multi-modal Agents Self-Evolution in Open Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20786)* · [Paper](https://arxiv.org/abs/2610.20786) · [Code](https://github.com/Runxuan-Liu/EvolvingBrain)<br>
  Runxuan Liu et al. · Harbin Institute of Technology; iFLYTEK; Meituan; +1 institutions
- <a id="paper-098386427e67d485"></a>**EvoMem: Self-Evolving Skills for Time-Aware Long Video Memory Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25889)* · [Paper](https://arxiv.org/abs/2611.25889)<br>
  Yutong Guan et al. · Zhejiang University; Shanghai Artiffcial Intelligence Laboratory; Research Center, National Certiffcation Technology (Hangzhou) Co., Ltd
- <a id="paper-27ac84fdcf090df1"></a>**EvoPMG-Nav: Recursive Self-Improvement for Navigation over Physical Memory Graphs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42242)* · [Paper](https://arxiv.org/abs/2612.42242)<br>
  Fun Ken Zhu, Hanwen Liu, Jiaxuan Lu · Independent Researcher; New York University; NoetixAI Research; +1 institutions
- <a id="paper-10e35e85ef288409"></a>**EvoRec: A Unified Self-Evolving Agentic Recommender with Dynamic Reflection Trees** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01977)* · [Paper](https://arxiv.org/abs/2611.01977) · [Project](https://mtli-buaa.github.io/evorec-project-page/)<br>
  Mengting Li et al. · Kuaishou
- <a id="paper-795b51132cf40a82"></a>**EvoSim: Learning to Model, Modeling to Learn** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11344)* · [Paper](https://arxiv.org/abs/2610.11344)<br>
  Yun-Wei Song et al. · Beijing Key Laboratory of Complex Solid-State Batteries, Department of Chemical Engineering, Tsinghua University, Beijing, China; State Key Laboratory of Chemical Engineering and Low-Carbon Technology, Tsinghua University, Beijing, China; Beijing Tsingyu Technology Co., Ltd., Beijing, China; +5 institutions
- <a id="paper-42a182fd255a151d"></a>**EvoTeam: Multi-Agent Collaboration via Evolving Teams** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39813)* · [Paper](https://arxiv.org/abs/2610.39813) · [Code](https://github.com/DEEP-JLU/EvoTeam)<br>
  Qinuo Cao et al. · Jilin University; Nanjing University of Science and Technology; Shanghai AI Lab
- <a id="paper-a538d50253de64e0"></a>**EVOTEST: Self-Evolving Agent for Test Suite Generation with Repository Context** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42872)* · [Paper](https://arxiv.org/abs/2612.42872) · [Code](https://github.com/sunc71/EvoTest)<br>
  Shuai Liu et al. · Xi’an Jiaotong University; Nanyang Technological University; Beihang University
- <a id="paper-9757010ee8b89c6d"></a>**EvoUSR: Self-Evolving Expert Teachers for Low-Resource User Simulation in Recommender Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13269)* · [Paper](https://arxiv.org/abs/2612.13269) · [Code](https://github.com/chenghaoYang/evousr)<br>
  Chenghao Yang et al. · HiThink Research; Beijing Jiaotong University
- <a id="paper-0a63f4d6c8819e92"></a>**EvoVAD: Data-Centric Recursive Self-Improvement for Video Anomaly Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33025)* · [Paper](https://arxiv.org/abs/2612.33025)<br>
  Zihao Liu et al. · Harbin Institute of Technology; Beijing Zhongguancun Academy; The Chinese University of Hong Kong Shenzhen; +1 institutions
- <a id="paper-7b90e2f19cbc5f00"></a>**EvoViM: Recursively Self-Evolving Visual Agents for Exploration with Deferred Queries** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28574)* · [Paper](https://arxiv.org/abs/2611.28574) · [Project](https://evovim.github.io/) · [Code](https://github.com/Lewis-Xinyu/EvoViM) · [Dataset](https://huggingface.co/datasets/evovim/EvoViM-Research-Data) · [Dataset](https://huggingface.co/datasets/evovim/EvoViM-Visual-Trajectories) · [Dataset](https://huggingface.co/datasets/evovim/EvoViM-Memory-Traces)<br>
  Xinyu Cao, Tianjie Ju, Zhuosheng Zhang · Shanghai Jiao Tong University; Hunan University; National University of Singapore
- <a id="paper-2f4decb5fa4ac25b"></a>**Exploring Weight-Space Programming: Capabilities, Generalization, and Limitations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.09382)* · [Paper](https://arxiv.org/abs/2611.09382) · [Project](https://wsp-scope.github.io/) · [Code](https://github.com/WSP-Scope/WSP-Scope-Project)<br>
  Junru Hu et al. · Shanghai Artificial Intelligence Laboratory; Tongji University; Fudan University
- <a id="paper-f42e048709152cf0"></a>**ExRL: Sample-Efficient Online Adaptation of Long-Chunk Policies via Execution Length Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13482)* · [Paper](https://arxiv.org/abs/2611.13482) · [Project](https://exrl-project.github.io) · [Code](https://github.com/Frankluox/ExRL)<br>
  Xu Luo et al. · UESTC; Tongji University; The Hong Kong Polytechnic University
- <a id="paper-d683e49a70c46ecb"></a>**Fast Weight External Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27029)* · [Paper](https://arxiv.org/abs/2612.27029) · [Project](https://github.com/sdkyuanpanda/FWEM)<br>
  Samuel Yuan, Hongning Wang, Kaku Benti · MIT
- <a id="paper-4fdfb39aab5188a4"></a>**Feature Space Novelty Detection for Open-Set Recognition of Root-Pathogen Volatiles with an Electronic Nose** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36512)* · [Paper](https://arxiv.org/abs/2611.36512)<br>
  Krzysztof Siwek, Tomasz Grzywacz, Tran Hoai Linh · Faculty of Electrical Engineering, Warsaw University of Technology
- <a id="paper-6a67380ee059e8a8"></a>**FINDER: Studying and Repairing What Test-Time Learning Changes in Deep-Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35455)* · [Paper](https://arxiv.org/abs/2611.35455) · [Code](https://github.com/larryinx/finder)<br>
  Yinxi Li et al. · University of Waterloo; Northwestern University; The University of Tokyo; +4 institutions
- <a id="paper-65f2aa74e4cbffb5"></a>**ForkPilot: Self-Evolving Policy for Retrospective Search in Long-Horizon Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04889)* · [Paper](https://arxiv.org/abs/2610.04889)<br>
  Xinyue Zeng et al. · Virginia Tech; Microsoft
- <a id="paper-34888769ed597b21"></a>**Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12383)* · [Paper](https://arxiv.org/abs/2612.12383) · [Code](https://github.com/plusnli/Forth-and-Back)<br>
  Jiaxi Li et al. · University of Georgia; Georgia Institute of Technology
- <a id="paper-5095dee825366c6b"></a>**From Identification to Discovery: Holistic RF Fingerprinting via Learning-Aided Quantization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.05979)* · [Paper](https://arxiv.org/abs/2610.05979) · [Code](https://github.com/omer-hazan/RFFI-with-GCD-via-VQVAE)<br>
  Omer Hazan, Gil Paryanti, Nir Shlezinger · ECE School, Ben-Gurion University of the Negev; Elbit Systems
- <a id="paper-0a989cd160b2fef2"></a>**From Intervention to Skill: Evolving Small--large Language Model Collaboration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05100)* · [Paper](https://arxiv.org/abs/2612.05100) · [Code](https://github.com/ModalityDance/I2S)<br>
  Zhenning Shi, Ran Wei, Ning Song, Yongqi Li · The Hong Kong Polytechnic University; Hangzhou Diagens Biotechnology Co., Ltd
- <a id="paper-173432e0518b18b9"></a>**From Pareto to Preference: Personalized Test-Time Scaling via Amortized Agentic Policy Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.09684)* · [Paper](https://arxiv.org/abs/2610.09684) · [Code](https://github.com/WangXinglin/PersonTTS)<br>
  Xinglin Wang et al. · Beijing Institute of Technology; Xiaohongshu Inc
- <a id="paper-89665711f9d5bd24"></a>**From Reflection to Co-Evolution: Self-Evolving Agents with Locally Verified Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10382)* · [Paper](https://arxiv.org/abs/2611.10382)<br>
  Xinxiang Yin et al. · The University of Hong Kong; Huazhong University of Science and Technology; The Hong Kong University of Science and Technology; +4 institutions
- <a id="paper-eb67a46d1dffb8ee"></a>**From Semantic Decisions to Feasible Trajectories: Self-Evolving LLM-Guided Optimal Control for Narrow-Space Parking** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.24631)* · [Paper](https://arxiv.org/abs/2609.24631)<br>
  Zhengbao Yao, Yuanfu Luo, Kehan Xue · xLean Robotics Co., Ltd.
- <a id="paper-1656162e058b3752"></a>**From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31817)* · [Paper](https://arxiv.org/abs/2612.31817) · [Code](https://github.com/SoheylM/ccf-lora) · [HF Model](https://huggingface.co/SoheylM/ccf-lora-adapters) · [Dataset](https://huggingface.co/datasets/SoheylM/ccf-wsp-agent-logs)<br>
  Soheyl Massoudi, Nathan Corecco, Gregory Duthé, Mark Fuge · Department of Mechanical and Process Engineering, ETH Zurich, Switzerland; Department of Civil, Environmental and Geomatic Engineering, ETH Zurich, Switzerland
- <a id="paper-aa474b1d44419ef3"></a>**G-CAST: Governed Continual Self-Training for E-Commerce Agents under Evolving Demands** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17814)* · [Paper](https://arxiv.org/abs/2611.17814)<br>
  Yuechun Yu, Wenzheng Kong, Xiaofeng Mao, Jin Zhang · Alibaba Group
- <a id="paper-abdb694dba7a5279"></a>**G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36935)* · [Paper](https://arxiv.org/abs/2611.36935) · [Code](https://github.com/XMUDeepLIT/G-Skill) · [Project](https://xmudeeplit.github.io/G-Skill/)<br>
  Jue Hou et al. · Xiamen University; Key Lab of Digital Protection and Intelligent Processing of Intangible Cultural Heritage of Fujian-Taiwan (XMU), Ministry of Culture and Tourism; Unisound; +1 institutions
- <a id="paper-a5ff9a218203c4e6"></a>**GenMem: Generative Symbolic Memory for Self-Evolving Harness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34633)* · [Paper](https://arxiv.org/abs/2609.34633)<br>
  Xinke Jiang et al. · National Engineering Research Center of Software Engineering, Peking University; School of Computer Science, Peking University; Key Laboratory of High Confidence Software Technologies, Ministry of Education; +2 institutions
- <a id="paper-06e5f39490db60fb"></a>**GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02290)* · [Paper](https://arxiv.org/abs/2612.02290)<br>
  Egor Cherepanov et al. · AXXX; MIRAI; NUST MISIS; +1 institutions
- <a id="paper-edeb22d8faeb1b94"></a>**Graph-grounded LLM Agent for Self-evolving Analog Testbench Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14480)* · [Paper](https://arxiv.org/abs/2612.14480)<br>
  Jiayi Tu et al. · Southeast University; The Chinese University of Hong Kong, Shenzhen; Singapore University of Technology and Design; +2 institutions
- <a id="paper-e9d0bb428b5a9fc5"></a>**GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23476)* · [Paper](https://arxiv.org/abs/2611.23476)<br>
  Minghe Zhang et al. · Google Cloud
- <a id="paper-e09d1f0886d47146"></a>**Harness-Model Collaboration for Long-Horizon Continual Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34724)* · [Paper](https://arxiv.org/abs/2610.34724)<br>
  Zhen Bi et al. · Huzhou Normal University; Alibaba Group; Zhejiang University; +1 institutions
- <a id="harness-ttt"></a>**HarnessTTT: Learn to Optimize Harness at Test-Time for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17370)* · [Paper](https://arxiv.org/abs/2610.17370) · [Code](https://github.com/SaFo-Lab/Self_Adapt_Harness) · [Project](https://gray311.github.io/harnessrl/) · [HF Dataset](https://huggingface.co/datasets/gray311/HarnessRL)<br>
  Yingzi Ma et al. · University of Wisconsin-Madison; NVIDIA; Johns Hopkins University; +2 institutions
- <a id="paper-b02948a8bf78b79e"></a>**How Many Exposures Does a World Model Need? Learning Unseen Game Mechanics at Test Time** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12324)* · [Paper](https://arxiv.org/abs/2611.12324) · [Code](https://github.com/third-intelligence/WARC) · [HF Model](https://huggingface.co/third-intelligence/WARC)<br>
  Ku Onoda, Haruto Kawano, Shota Takashiro, Kohei Hayashi · Third Intelligence, Inc.; The University of Tokyo
- <a id="paper-4deb772bb9aa4a46"></a>**How to Learn from Videos through Recursive Self-Improvement for Socially Proactive Intelligence?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38691)* · [Paper](https://arxiv.org/abs/2611.38691)<br>
  Xinyi Che, Kuofei Fang, Zheng Lian · State Key Laboratory of Autonomous Intelligent Unmanned Systems; Tongji University
- <a id="paper-e86c5d55b8099877"></a>**ImageRSI: Verification-Driven Recursive Self-Improvement for Agentic Image Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32120)* · [Paper](https://arxiv.org/abs/2610.32120)<br>
  Shuo Han et al. · University of Science and Technology of China; Qwen Business Unit of Alibaba, Alibaba Token Hub; Xidian University
- <a id="paper-4422beed0f4c5922"></a>**Implicit Minor Detection from Multi-Turn Dialogue in High-Risk AI Interactions: A Constrained Self-Evolving LLM Harness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38546)* · [Paper](https://arxiv.org/abs/2610.38546)<br>
  Xiaohan Zhang et al. · Beijing University of Posts and Telecommunications
- <a id="paper-396ef1a44f871e38"></a>**InstAgent: A Recursively Self-Improving Agent Operating System for Heterogeneous Robot Collaboration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23098)* · [Paper](https://arxiv.org/abs/2610.23098)<br>
  Haoyang Luo et al. · ShanghaiTech University, Shanghai, China; InstAdapt, Shanghai, China
- <a id="paper-46a16d82ed849908"></a>**Instant-RUA: Less Reasoning through Skill and Program Reuse** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46283)* · [Paper](https://arxiv.org/abs/2612.46283) · [Code](https://github.com/chenkangjie1123/Instant-RUA) · [Project](https://chenkangjie1123.github.io/Instant-RUA/)<br>
  Kangjie Chen et al. · XPENG; UCAS; THU; +2 institutions
- <a id="paper-4e0653d413f526d4"></a>**InstructReplay: Replaying Assistant Turns to Preserve General Behavior During Factual Fine-Tuning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32918)* · [Paper](https://arxiv.org/abs/2611.32918) · [Project](https://xiaofengshi.github.io/InstructReplay/) · [Code](https://github.com/xiaofengShi/InstructReplay)<br>
  Xiaofeng Shi, Qian Kou, Hua Zhou · Beijing Academy of Artificial Intelligence (BAAI)
- <a id="paper-47d9c27401b76abb"></a>**InterMimicGen: Scaling Humanoid Loco-Manipulation through Self-Evolving Motion Imitation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.06850)* · [Paper](https://arxiv.org/abs/2610.06850) · [Project](https://sirui-xu.github.io/InterMimicGen/)<br>
  Yucheng Zhang et al. · University of Illinois Urbana-Champaign; NVIDIA
- <a id="paper-c89c0ebe446bd129"></a>**It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.51119)* · [Paper](https://arxiv.org/abs/2612.51119) · [Project](https://wozengyi.github.io/RoboITT/)<br>
  Zengyi Wo et al. · Nanjing University; Action Intelligence; Imperial College London; +1 institutions
- <a id="paper-10f015de1f412286"></a>**jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31221)* · [Paper](https://arxiv.org/abs/2612.31221) · [HF Model](https://huggingface.co/jinaai/jina-embeddings-v5.1-omni-nano) · [HF Model](https://huggingface.co/jinaai/jina-embeddings-v5.1-omni-small)<br>
  Florian Hönicke et al. · Jina by Elastic
- <a id="paper-2b34f441f5443a8b"></a>**Knowledge Circuits for Knowledge Manipulation in Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09775)* · [Paper](https://arxiv.org/abs/2612.09775)<br>
  Yunzhi Yao et al. · Zhejiang University; HongKong Univesity; University of Science and Technology of China
- <a id="paper-92f77b29d79f4074"></a>**LabApprentice: Towards Harness-Level Recursive Self-Improvement for Wetlab Robotics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40568)* · [Paper](https://arxiv.org/abs/2611.40568) · [Project](https://jill0001.github.io/LabApprentice/)<br>
  Guoyue Xu et al. · University of Notre Dame
- <a id="paper-55dc9acfb2330fb5"></a>**Learning from Expert-Corrected Misdiagnoses: A Self-Evolving Consultation Agent for Traditional Chinese Medicine after Failed Treatment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40663)* · [Paper](https://arxiv.org/abs/2610.40663)<br>
  Ye Wang et al. · China Academy of Chinese Medical Sciences; University of Science and Technology Beijing
- <a id="paper-7420a54429f1ece0"></a>**Learning from Fleet Experience: A Collective Learning Paradigm for Robots** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25736)* · [Paper](https://arxiv.org/abs/2610.25736) · [Project](https://cel-robot-learning.github.io/)<br>
  Chao Yu et al. · Tsinghua University; AgiBot; Infinigence AI
- <a id="paper-e05f4aabbd0e3798"></a>**Learning Quality-Controllable Robot Policies with Iterative Hindsight Relabeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37393)* · [Paper](https://arxiv.org/abs/2610.37393) · [Project](https://sinnnj.github.io/qcp/)<br>
  Sinjae Kang et al. · KAIST; LGE; Microsoft Research; +1 institutions
- <a id="paper-f67c24c899266324"></a>**Learning to Compose: Recursive Self-Improvement of Shared Executable Stacks for Zero-Shot Long-Horizon Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24464)* · [Paper](https://arxiv.org/abs/2610.24464) · [Code](https://github.com/cocacola-lab/Recursia) · [Project](https://cocacola-lab.github.io/Recursia-website/)<br>
  Yangzhi Chen et al. · Beijing Jiaotong University; New York University; University of Southern California; +2 institutions
- <a id="t11"></a>**Learning to Discover at Test Time** · *[ICML 2026](https://proceedings.mlr.press/v306/yuksekgonul26a.html)* · [Paper](https://arxiv.org/html/2601.16175v1) · [Code](https://github.com/test-time-training/discover) · [Project](https://test-time-training.github.io/discover)<br>
  Mert Yuksekgonul et al. · Stanford University; NVIDIA; Astera Institute; +2 institutions
- <a id="paper-28d6d958efad75db"></a>**Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.50973)* · [Paper](https://arxiv.org/abs/2612.50973)<br>
  Florin Cuconasu, Kwei-Herng Lai, Mohammad Alqudah · Sapienza University of Rome; Microsoft
- <a id="paper-00d152a6800ca3a3"></a>**Learning Where to Adapt: Sparse Delta Learning for Online Test-Time Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44892)* · [Paper](https://arxiv.org/abs/2612.44892)<br>
  Yachen Gao et al. · Fudan University; Shanghai Innovation Institute; Huazhong University of Science and Technology
- <a id="paper-e5389faf8d543b8c"></a>**Leveraging 2D Foundation Priors for Generalized Category Discovery under Test-Time Adaptation in 3D LiDAR Segmentation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01682)* · [Paper](https://arxiv.org/abs/2611.01682)<br>
  Hanqi Chen, Chaoqi Chen, Tian Ji, Hui Huang · Shenzhen University; The Hong Kong University of Science and Technology (Guangzhou); Guangdong Provincial Key Laboratory of Visual Media and Multidimensional Intelligence
- <a id="paper-999dacf2c440a95e"></a>**Listen, Look Up, Learn: Towards Recursively Self-Improving Automatic Speech Recognition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12673)* · [Paper](https://arxiv.org/abs/2612.12673)<br>
  Donghang Wu et al. · Nanyang Technological University; AI Singapore
- <a id="paper-a9e16283ae7b073e"></a>**LiT: Towards Efficient Training for Continual Learning Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41224)* · [Paper](https://arxiv.org/abs/2611.41224) · [Code](https://github.com/declare-lab/LiT)<br>
  Jingdi Lei et al. · Nanyang Technological University; Fudan University; LIGHTSPEED; +1 institutions
- <a id="paper-17866df6502c6a38"></a>**LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06147)* · [Paper](https://arxiv.org/abs/2612.06147) · [Code](https://github.com/BofangJia/LoopEngine) · [Project](https://bofangjia.github.io/LoopEngine/) · [HF Model](https://huggingface.co/bofang1227/LoopEngine-Pi05-LIBERO-Round-10) · [HF Model](https://huggingface.co/bofang1227/LoopEngine-Pi05-RoboTwin-2.0-Round-10)<br>
  Bofang Jia et al. · Nanyang Technological University; Fudan University; Beijing University of Posts and Telecommunications; +3 institutions
- <a id="paper-8c0724120c0fea98"></a>**LoopROS: A Deployable Embodied Recursive Self-Improvement Framework Based on Logical and Physical Constraints** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16642)* · [Paper](https://arxiv.org/abs/2612.16642)<br>
  Meilin Suo et al. · Tianjin University; LoopMaster; Northeastern University; +1 institutions
- <a id="paper-faa9e8915a3739ba"></a>**Maco-RL: Scaling Agent Capabilities with Mixed-Task Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34703)* · [Paper](https://arxiv.org/abs/2611.34703)<br>
  Jiacheng Zhang et al. · Institute of Automation, Chinese Academy of Sciences; Huawei Technologies Co., Ltd
- <a id="paper-73e7e7f6ce4315bc"></a>**MedForge-RSI: Medical Deepfake Detection via Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36549)* · [Paper](https://arxiv.org/abs/2609.36549)<br>
  Zhihui Chen, Mengling Feng · National University of Singapore
- <a id="paper-bf157ba63fabe951"></a>**Memory as Belief: Bayesian Evolution of Memory for Self-Evolving LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25119)* · [Paper](https://arxiv.org/abs/2610.25119)<br>
  Yiming Xu et al. · School of Computer Science and Technology, Xi’an Jiaotong University; Shaanxi Provincial Key Laboratory of Big Data Knowledge Engineering, Xi’an Jiaotong University; University of Virginia, Charlottesville, Virginia, USA; +1 institutions
- <a id="paper-890684a9186dfbc3"></a>**Memory as Program: Should Agents Run Their Experience Instead of Rereading It?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38570)* · [Paper](https://arxiv.org/abs/2612.38570) · [Code](https://github.com/MemoryAsProgram/MemAP-code)<br>
  Tianyi Tang, Yuyang Li, Jie-Jing Shao, Haiyan Yin · CFAR, IAIC, A*STAR; National University of Singapore
- <a id="paper-bac7a8d35c8eb59e"></a>**Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24873)* · [Paper](https://arxiv.org/abs/2612.24873) · [Project](https://astrazeneca.github.io/dime-web/)<br>
  Chen Jin et al. · AstraZeneca; University of Oxford; Pathos AI; +3 institutions
- <a id="paper-191da1e6fb5e987a"></a>**MemSteer: Turning User Histories into Supervision for Agent Memory Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39276)* · [Paper](https://arxiv.org/abs/2610.39276)<br>
  Jie Huang et al. · Peking University; Microsoft Research Asia
- <a id="paper-f46e042d0f23b6f7"></a>**MemT-1.0: Towards Memory-Native Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26825)* · [Paper](https://arxiv.org/abs/2610.26825) · [Code](https://github.com/MemTensor/MemT-1.0) · [HF Model](https://huggingface.co/MemTensor/MemT-1.0-Nano)<br>
  MemTensor Team et al. · NVIDIA
- <a id="paper-c40f6a44b8a150b2"></a>**MEOW: Medical Open-World Interactive Segmentation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13935)* · [Paper](https://arxiv.org/abs/2611.13935)<br>
  Philip Matthias Winter et al. · VRVis GmbH - Vienna Research Center for Visual Computing
- <a id="paper-c4b953c74558e4d6"></a>**Meta-Learning Adaptations for Pretrained Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.23287)* · [Paper](https://arxiv.org/abs/2612.23287)<br>
  Mohammed Mazin, Mishal Muneer · TheWariend
- <a id="paper-0f5f1d8d9f5ec85b"></a>**MetaAct: Self-Evolving Executable Action Constraints for Embodied Language Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20655)* · [Paper](https://arxiv.org/abs/2611.20655) · [Code](https://github.com/BaiCubed/MetaAct)<br>
  Jiaxing Zhao et al. · Jilin University; Southern University of Science and Technology; Northwestern Polytechnical University; +4 institutions
- <a id="paper-a04604e70f2d13fa"></a>**MMMem: Self-Improving Agents with Task-Aware Multimodal Experience Consolidation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30287)* · [Paper](https://arxiv.org/abs/2611.30287) · [Code](https://github.com/ChenYX24/MMMem)<br>
  Yuxuan Chen et al. · Peking University; Clemson University; Nanjing University; +1 institutions
- <a id="paper-83761d76b7cb289c"></a>**MOFAgent: A Knowledge-Enhanced Self-Evolving Agent for Accelerated Discovery of Metal--Organic Frameworks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30384)* · [Paper](https://arxiv.org/abs/2612.30384)<br>
  Hao Wang et al. · College of Computer Science and Technology Zhejiang University; Department of Chemistry University of Liverpool; ZJU-UIUC Institute, International Campus Zhejiang University; +1 institutions
- <a id="paper-525106dd3d667eac"></a>**MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18167)* · [Paper](https://arxiv.org/abs/2612.18167) · [Code](https://github.com/dptech-corp/MolParser) · [Project](https://uniparser.dp.tech/)<br>
  Xi Fang, Chaozheng Huang · DP Technology
- <a id="paper-15db23f231fe269b"></a>**MoLRSI: A Recursive Self-Improving AI agent for Molecular Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39714)* · [Paper](https://arxiv.org/abs/2610.39714)<br>
  Yikun Zhang et al. · Northeastern University; Broad Institute of MIT and Harvard; Harvard University; +12 institutions
- <a id="paper-4f24e668bd567dab"></a>**More Memory, Worse Agents: Error Reproduction and Anti-Persistence in LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27406)* · [Paper](https://arxiv.org/abs/2610.27406)<br>
  Ruhan Wang, Kishan Panaganti, Dongruo Zhou · Indiana University; Tencent HY
- <a id="paper-bb11c7dcbd6603d3"></a>**MOVE: Multimodal Open-world Verification and Expansion for Graph Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.00268)* · [Paper](https://arxiv.org/abs/2610.00268)<br>
  Zekai Chen et al. · Beijing Institute of Technology; Shandong University
- <a id="paper-2efb1b5ff7999b18"></a>**MUON-RT Reusing the Teacher's Trajectory for Momentum-Free Muon for LLM Self-Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.41104)* · [Paper](https://arxiv.org/abs/2610.41104)<br>
  Aryan Das, Vinay Kumar Verma, Aakansha Mishra · IIT Kanpur; Amazon
- <a id="paper-2688a4b095ad2a70"></a>**Nested Sparsity for Scalable Pretraining and Continual Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31818)* · [Paper](https://arxiv.org/abs/2610.31818) · [Code](https://github.com/Ma-Lab-Berkeley/Nestor)<br>
  Tianzhe Chu, Druv Pai, Yi Ma · University of Hong Kong; UC Berkeley
- <a id="paper-9091cb8dd45473e8"></a>**NLPG: Natural-Language Policy Gradients for Self-Evolving Language Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33379)* · [Paper](https://arxiv.org/abs/2609.33379)<br>
  Xu Liu et al. · School of Electronic Information, Wuhan University; School of Remote Sensing and Information Engineering, Wuhan University; State Key Laboratory of Information Engineering in Surveying, Mapping and Remote Sensing, Wuhan University
- <a id="t12"></a>**No Time Like the Present: Agentic Test-Time Training for LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2607.03441)* · [Paper](https://arxiv.org/abs/2607.03441)<br>
  Yanbo Wang et al. · Kuaishou Technology
- <a id="paper-face013f88831e8d"></a>**Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40783)* · [Paper](https://arxiv.org/abs/2612.40783)<br>
  Weiyao Zhang et al. · Institute of Trustworthy Embodied AI, Fudan University
- <a id="paper-3f0d0ad2811db61e"></a>**One Space, Dynamically Many Detectors: OOD and Few-Shot Detection of Adversarial Inputs to VLA Policies, Toward Self-Evolving Robot Defenses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28459)* · [Paper](https://arxiv.org/abs/2612.28459)<br>
  Jonathan Brokman, Sindhu Padakandla, Roman Vainshtein · Fujitsu Research of Europe; Fujitsu Research India
- <a id="paper-9aacc2d93d75193b"></a>**OneSteer: Unlocking Steerable General Humanoid Motion Tracking via One-Step Diffusion Whole-Body Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.41354)* · [Paper](https://arxiv.org/abs/2610.41354) · [Project](https://onesteer.github.io)<br>
  Yifei Huang et al. · Southeast University; Southern University of Science and Technology; The Hong Kong Polytechnic University; +5 institutions
- <a id="paper-be4946e8cc76efa7"></a>**Online Context Distillation: Learning from a Single Forward Pass** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26372)* · [Paper](https://arxiv.org/abs/2612.26372) · [Code](https://github.com/MidbrainAI/online-context-distillation)<br>
  Jesper Derehag · MidBrain AI
- <a id="paper-6273fff431181535"></a>**Online Open-World Wafer Defect Discovery using Hyperdimensional Computing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28949)* · [Paper](https://arxiv.org/abs/2610.28949)<br>
  Quanling Zhao et al. · University of California San Diego; IBM Research; Anderon
- <a id="paper-6dfe4885aea4d173"></a>**Open-World Object Motion Anticipation via Meta-Learned Semantic Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38993)* · [Paper](https://arxiv.org/abs/2610.38993)<br>
  Mason Peterson et al. · Amazon Fulfillment Technologies & Robotics; Massachusetts Institute of Technology; University of Iowa
- <a id="paper-28971e1859d3c00c"></a>**Open-world Reconstruction-based Classifier with Concept Drift Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.09350)* · [Paper](https://arxiv.org/abs/2611.09350) · [Code](https://github.com/JKomorniczak/orcca)<br>
  Joanna Komorniczak · Wrocław University of Science and Technology
- <a id="paper-ce4d143d1206dc70"></a>**Palimpsest: Spatial Belief Improvement through Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40627)* · [Paper](https://arxiv.org/abs/2611.40627)<br>
  Tianjun Gu et al. · East China Normal University; Tencent Youtu Lab; Shanghai AI Laboratory; +3 institutions
- <a id="paper-265401cba7c0fb65"></a>**PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41052)* · [Paper](https://arxiv.org/abs/2612.41052)<br>
  Lngel Kyo · A2O Labs
- <a id="paper-08d8d6e9b61cb83e"></a>**PICE: Prototype-Informed Conditional Model Evolution Toward Self-Evolving Medical Image Recognition** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33626)* · [Paper](https://arxiv.org/abs/2611.33626)<br>
  Yifan Zhu et al. · College of Biomedical Engineering, Fudan University
- <a id="paper-a998449d78656ff5"></a>**PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25716)* · [Paper](https://arxiv.org/abs/2612.25716) · [Code](https://github.com/BaiCubed/PinPatch)<br>
  Jiaxing Zhao et al. · Jilin University; Peking University; Northwestern Polytechnical University
- <a id="paper-955a12b2feff56ed"></a>**Poisoning Self-Evolving Security Policies in LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33385)* · [Paper](https://arxiv.org/abs/2611.33385) · [Code](https://github.com/MN-NR/PSED)<br>
  Aymen Noor, Honglu Jiang · Miami University
- <a id="paper-52731a9209ac98ed"></a>**PreCoMem: Predictive Cognitive Memory for Self-Evolving Long-Term Dialogue Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29467)* · [Paper](https://arxiv.org/abs/2610.29467) · [Code](https://github.com/ZhongWishing/PreCoMem)<br>
  Jian Zhong et al. · Nankai University; vivo AI Lab; Tsinghua University; +2 institutions
- <a id="paper-c39c1720f04cb8d1"></a>**Preserving Task Principles in Recursive Self-Play** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14114)* · [Paper](https://arxiv.org/abs/2612.14114) · [Code](https://github.com/yurunsheng1/RGSP)<br>
  Runsheng Yu et al. · Lionrock AI Lab; The Hong Kong University of Science and Technology; City University of Hong Kong; +2 institutions
- <a id="paper-703a7a1d4550110d"></a>**Prior-as-Skill: Remember Outside and Read Inside with On-Policy Self-Distillation for Self-Evolving VLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.15766)* · [Paper](https://arxiv.org/abs/2611.15766)<br>
  Yan Lin et al. · Newcastle University; University of Manchester; University of Melbourne; +6 institutions
- <a id="paper-7b2003ed3b99394c"></a>**PRISM: A Personalized Dual-Memory Self-Evolving Framework** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41123)* · [Paper](https://arxiv.org/abs/2611.41123)<br>
  Qijia Zhuang et al. · Nanjing University; Jiutian Research
- <a id="paper-b2d39182f36164f6"></a>**PrivMeSA: Privacy-Aware Self-Evolving Multi-Agent System for Medicine via Local-Remote LLM Collaboration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38458)* · [Paper](https://arxiv.org/abs/2609.38458)<br>
  Dannong Wang et al. · University of Central Florida; Universit´e de Montr´eal
- <a id="paper-51ea9037a058d04f"></a>**ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36225)* · [Paper](https://arxiv.org/abs/2612.36225) · [Code](https://github.com/LI-MAX72/ProcEvo)<br>
  Mingyu Li et al. · University of Science and Technology of China; The Hong Kong University of Science and Technology (Guangzhou); The Hong Kong University of Science and Technology
- <a id="paper-8e1a195b2913692e"></a>**Progressive Feature and Knowledge Evolution for Continuous Understanding of Complex Open Worlds by Autonomous Robots** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08528)* · [Paper](https://arxiv.org/abs/2612.08528)<br>
  Hong Su · Chengdu University of Information Technology
- <a id="paper-9752f967ba715846"></a>**PsyEvo: A Personalized Counseling Agent That Self-Evolves at Test Time** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.02885)* · [Paper](https://arxiv.org/abs/2610.02885) · [Code](https://github.com/Lingxi-mental-health/PsyEvo)<br>
  Yuting Yan et al. · Lyncia Lab; Tianqiao and Chrissy Chen Institute
- <a id="paper-2509537decd965f0"></a>**PyRUA-REAL: Robot Exploration and Adaptive Learning through RSI in the Real World** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06768)* · [Paper](https://arxiv.org/abs/2611.06768) · [Project](https://dagroup-pku.github.io/PyRUA-Lean/real/)<br>
  Qiang Wang et al. · Peking University; EngineAI; National University of Singapore
- <a id="paper-3e209f9f9138f27c"></a>**Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31098)* · [Paper](https://arxiv.org/abs/2611.31098) · [Project](https://real2worlds2real.github.io/) · [Code](https://github.com/real2worlds2real/real2worlds2real)<br>
  Jinzhong Gu et al. · University of California, Berkeley; NVIDIA; University of Illinois Urbana-Champaign; +1 institutions
- <a id="paper-3047f605fea82b45"></a>**ReBranch: Self-Evolving Agents through Retrospective Branching** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01870)* · [Paper](https://arxiv.org/abs/2612.01870)<br>
  Jie Deng, Dan Liu, Libo Zhang · Institute of Software, Chinese Academy of Sciences; University of Chinese Academy of Sciences
- <a id="paper-33001bf6cc794749"></a>**Recurrent Domain Incremental Adaptation of Time-Series Foundation Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24075)* · [Paper](https://arxiv.org/abs/2611.24075) · [Code](https://github.com/Sachithx/PACT)<br>
  Sachith Abeywickrama et al. · Nanyang Technological University; Institute of Advanced Intelligence and Computing (IAIC), A*STAR; Khalifa University
- <a id="paper-8fb07cb6e3d92798"></a>**Recursive Self-Improvement of Agentic Systems for Spacecraft Rendezvous Trajectory Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40340)* · [Paper](https://arxiv.org/abs/2612.40340) · [Project](https://rsi-rpo.github.io/)<br>
  Eleanor Brosius, Leonardo Liparulo, Daniele Gammelli, Marco Pavone · Stanford University; Italian Institute of Artificial Intelligence (AI4I); NVIDIA
- <a id="paper-7060bf3392645395"></a>**Recursive Self-Improvement of Exoskeleton Assistance Policies through Human-in-the-Loop Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01581)* · [Paper](https://arxiv.org/abs/2611.01581)<br>
  Muyuan Ma et al. · University of Chinese Academy of Sciences; State Key Laboratory of Multimodal Artificial Intelligence Systems, Institute of Automation, Chinese Academy of Sciences
- <a id="paper-cb72119b3b1f3079"></a>**Recursive Self-Improvement of Visuomotor Policies through Local Recovery Supervision** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.05151)* · [Paper](https://arxiv.org/abs/2610.05151)<br>
  Yuzhi Zhang, Xinyu Liu, Yu Zhang · Beihang University
- <a id="paper-3bc6585012142c6f"></a>**Recursively Self-Improving Electromagnetic Spectrum Agents: Architecture and Operation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.09318)* · [Paper](https://arxiv.org/abs/2611.09318)<br>
  Baolin Chong et al. · Nanjing University of Aeronautics and Astronautics
- <a id="paper-55ab01be48315197"></a>**Reflect After Failure: Brain-Inspired Self-Evolving Agents for Embodied Spatial Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20312)* · [Paper](https://arxiv.org/abs/2610.20312)<br>
  Xin Li et al. · City University of Hong Kong; East China Normal University; University of Electronic Science and Technology of China; +2 institutions
- <a id="paper-ba706a0fac781c00"></a>**ReFocus: Progress-Guided Adaptive Practice for Long-Horizon Robotic Manipulation Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32639)* · [Paper](https://arxiv.org/abs/2611.32639) · [Project](https://refocus-robotics.github.io/) · [Code](https://github.com/ReFocus-Robotics/ReFocus)<br>
  Haoyuan Li et al. · Zhejiang University; The University of Hong Kong
- <a id="paper-5f578362e97630cb"></a>**ReGE: Stronger Agents through Experience Synthesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33861)* · [Paper](https://arxiv.org/abs/2610.33861) · [Code](https://github.com/TIGER-AI-Lab/ReGE)<br>
  Jiarong Liang et al. · University of Waterloo; University of North Carolina at Chapel Hill; University of British Columbia
- <a id="paper-f3b8c46979dd8fe5"></a>**Reimagining computational quantum research with AI scientists** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02833)* · [Paper](https://arxiv.org/abs/2611.02833) · [Project](https://omniq-qid-lab.github.io/)<br>
  Yuxuan Du et al. · Nanyang Technological University
- <a id="paper-bf8ebac80a705321"></a>**Relational Semantic Grounding for Test-Time Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14721)* · [Paper](https://arxiv.org/abs/2610.14721) · [Code](https://github.com/LeTianL-TT/SEGA-for-TTD)<br>
  Tianle Liu et al. · School of Electronics and Information Engineering, Suzhou University of Science and Technology; School of Intelligence Science and Technology, Nanjing University; School of Computer Science Engineering, North Minzu University; +1 institutions
- <a id="paper-c15fc300d6309d58"></a>**Remembering Has a Price: Learning Memory Worth under Resource Constraints** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26453)* · [Paper](https://arxiv.org/abs/2610.26453) · [Code](https://github.com/AIGNLAI/TokenWorth)<br>
  Guannan Lai, Zi-Yang Bai, Jun-Peng Jiang, Han-Jia Ye · School of Artificial Intelligence, Nanjing University; National Key Laboratory for Novel Software Technology, Nanjing University
- <a id="paper-c9f8f3ab02d4c27b"></a>**RetroNav: Scene-Grounded Retrospection and Retry for Self-Evolving Lifelong Navigation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35172)* · [Paper](https://arxiv.org/abs/2610.35172)<br>
  Diantao Tu et al. · Institute of Automation, Chinese Academy of Sciences; School of Artificial Intelligence, University of Chinese Academy of Sciences; School of Advanced Interdisciplinary Sciences, University of Chinese Academy of Sciences
- <a id="paper-412b3761d895f080"></a>**ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01887)* · [Paper](https://arxiv.org/abs/2612.01887) · [Project](https://ursulalujun.github.io/ReViSE-Homepage/) · [Code](https://github.com/ursulalujun/ReViSE)<br>
  Xiaoya Lu et al. · AGIBOT Innovation (Shanghai) Technology Co., Ltd.; Shanghai Jiao Tong University; Nanjing University; +2 institutions
- <a id="paper-256ec415fdba134a"></a>**RewardWeaver: Long-Horizon Interactive Learning for Language Agents via Self-Evolving Reward Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.10120)* · [Paper](https://arxiv.org/abs/2610.10120)<br>
  Hengbo Xiao et al. · Yoolee.ai; University of Science and Technology of China; Peking University; +1 institutions
- <a id="paper-e14d2a7f5703f4db"></a>**ReWeave: Emergent Physical Task Topologies for Embodied Harness Optimization and Cross-Task Meta-Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31053)* · [Paper](https://arxiv.org/abs/2611.31053) · [Code](https://github.com/xuyicheng-zju/ReWeave) · [Project](https://xuyicheng-zju.github.io/ReWeave/)<br>
  Yicheng Xu et al. · Zhejiang University; Stanford University; Tsinghua University; +1 institutions
- <a id="paper-41968877a20ed1a5"></a>**RoboBridge: A Self-Evolving Embodied Agent Framework for Sim-to-Real Transfer** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.02717)* · [Paper](https://arxiv.org/abs/2610.02717)<br>
  Chenxi Li et al. · Shanghai Artificial Intelligence Laboratory; Zhejiang University; Beihang University; +3 institutions
- <a id="paper-3ec53d4cbe1b3187"></a>**RoboDoctor: Training-Free Recursive Self-Improvement for Robot Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35604)* · [Paper](https://arxiv.org/abs/2610.35604) · [Code](https://github.com/THUSI-Lab/RoboDoctor) · [Project](https://robodoctor-rsi.github.io/)<br>
  Heyang Yu et al. · Tsinghua University; New York University; Northwestern University
- <a id="paper-d974bb8c1af49ab6"></a>**Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13193)* · [Paper](https://arxiv.org/abs/2612.13193) · [Project](https://robota-ai.github.io/robota-rsi/) · [Code](https://github.com/robota-ai/robota-rsi)<br>
  Yunze Liu et al. · NVIDIA
- <a id="paper-1ea2177cd17b7de6"></a>**Robots Should Not Start Over** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05284)* · [Paper](https://arxiv.org/abs/2612.05284) · [Project](https://robbyant-research.github.io/Agentic-SnowBall/)<br>
  Zeyu Lou et al. · Nanjing University; Ant Group; Zhejiang University; +2 institutions
- <a id="paper-131518bea8fe3daf"></a>**RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25282)* · [Paper](https://arxiv.org/abs/2612.25282) · [Project](https://roversi-paper.github.io/) · [Code](https://github.com/roversi-paper/RoVeRSI)<br>
  Hui Liu et al. · Microsoft
- <a id="paper-c3706e843fa0e7ff"></a>**RSI-ICD: Recursive Self-Improvement of Multi-Agent Workflows for Clinical Coding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21618)* · [Paper](https://arxiv.org/abs/2612.21618)<br>
  Aonan Su et al. · City University of Macau; Zhejiang Provincial People’s Hospital; Hangzhou Trizen Medical Technology Co., Ltd.; +1 institutions
- <a id="paper-38c7133e3b3479b3"></a>**RxnPFN: Towards Universal Training-free Prediction of Reaction Properties from Enantioselectivity to Yield** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38505)* · [Paper](https://arxiv.org/abs/2611.38505)<br>
  Jiaqing Xie et al. · Shanghai Innovation Institute; Fudan University; Shanghai Jiao Tong University; +3 institutions
- <a id="paper-8e34297817f344f0"></a>**SAGE-VQA: A Training-Free, Self-Evolving Agentic Framework with Grounded Evidence for Knowledge-Based Visual Question Answering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19933)* · [Paper](https://arxiv.org/abs/2611.19933)<br>
  Ruirui Shen et al. · Shanghai University; The Hong Kong University of Science and Technology; Stanford University; +1 institutions
- <a id="paper-11fd9b1a5a2a256f"></a>**SAGE: A Statistical Acceptance Gate for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36043)* · [Paper](https://arxiv.org/abs/2609.36043)<br>
  Yihao Wang et al. · Peking University; University of Oklahoma; Imperial College London; +5 institutions
- <a id="paper-7395cfef08160f26"></a>**Same Answer, Different Evidence: Visual Dependence Rewards for Test-Time Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40308)* · [Paper](https://arxiv.org/abs/2611.40308) · [Project](https://zhangzhen258.github.io/ViDeR/)<br>
  Zhen Zhang et al. · Hefei University of Technology; University of Amsterdam; Jianghuai Advance Technology Center
- <a id="paper-2824a6eea08570a3"></a>**SciMARS: Multi-Agent Recursive Self-Improvement for Closed-Loop Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12552)* · [Paper](https://arxiv.org/abs/2611.12552) · [Code](https://github.com/WeiminWu2000/SciMARS)<br>
  Weimin Wu, Han Liu · Center for Foundation Models and Generative AI, Northwestern University; Department of Computer Science, Northwestern University; Department of Statistics and Data Science, Northwestern University
- <a id="paper-44d313ca8f7a6ce2"></a>**SE-ADD: Self-Evolving Audio Deepfake Detection with Mistake-Driven Supervision** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39679)* · [Paper](https://arxiv.org/abs/2609.39679) · [Code](https://github.com/SE-ADD/SE-ADD)<br>
  Rong Wan et al. · University of Surrey; Guangxi University; Shenzhen University of Advanced Technology; +1 institutions
- <a id="paper-4c874f548e01422d"></a>**SE-JEPA: Self-Evolving Latent World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39434)* · [Paper](https://arxiv.org/abs/2611.39434) · [Project](https://celveen.github.io/SE-JEPA-Page/) · [Code](https://github.com/Celveen/SE-JEPA)<br>
  Chen Lin et al. · Tongji University; Zhejiang University of Technology; Fudan University; +2 institutions
- <a id="paper-7f2029d0ffba62dc"></a>**SEEK: Self-Evolution through Execution Knowledge for Agentic Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33915)* · [Paper](https://arxiv.org/abs/2611.33915) · [Project](https://zeyangguan.github.io/SEEK-Agentic-Robot-Manipulation/) · [Code](https://github.com/ZeyangGuan/SEEK-Agentic-Robot-Manipulation)<br>
  Zeyang Guan et al. · Nanyang Technological University; Microsoft Research; National University of Singapore
- <a id="paper-2e4a524137176712"></a>**SEER: Self-Evolving Event Reasoning and Retrieval for Time Series Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04109)* · [Paper](https://arxiv.org/abs/2610.04109) · [Project](https://github.com/BennyTMT/SEER)<br>
  Mingtian Tan et al. · Google Cloud AI Research; University of Virginia
- <a id="paper-8341014696695a89"></a>**SEES: A Self-Evolving Embodied System via Failure-Guided VLA Policy Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.32698)* · [Paper](https://arxiv.org/abs/2609.32698)<br>
  Ziwen Li et al. · Mohamed bin Zayed University of Artificial Intelligence; University of Sydney; University of Oxford; +3 institutions
- <a id="paper-de6fe75413164b01"></a>**SELAS: Self-Evolving Legal Agent System** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12551)* · [Paper](https://arxiv.org/abs/2612.12551)<br>
  Mengbing Wang, Lei Lu, Qihao Qin, Xiaokun Chen · Northeastern University; Amazon; California Institute of Advanced Management; +1 institutions
- <a id="paper-c23dfbf6e2a90d25"></a>**Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02376)* · [Paper](https://arxiv.org/abs/2612.02376) · [Code](https://github.com/ADAPT-sea/self-evolve-safely) · [Project](https://adapt-sea.github.io/self-evolve-safely-page/)<br>
  Tarık Ege Bilsel et al. · Middle East Technical University; Massachusetts Institute of Technology; Harvard University
- <a id="paper-7d02994824d5cc6a"></a>**Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41273)* · [Paper](https://arxiv.org/abs/2612.41273)<br>
  Jiho Choi et al. · KAIST; NEC Labs America; UC San Diego
- <a id="paper-2d5446a91ef47109"></a>**Self-Evolving Agents through Privileged Retrospective Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27495)* · [Paper](https://arxiv.org/abs/2610.27495)<br>
  Yuhang Zhou et al. · Meta AI
- <a id="paper-9cdbed943ac0c08a"></a>**Self-Evolving Agents via Likelihood-Guided Tool-Space Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34151)* · [Paper](https://arxiv.org/abs/2609.34151)<br>
  Xuanqi Zhang et al. · University of British Columbia; Vector Institute; Columbia University
- <a id="paper-dae9992927e48496"></a>**Self-Evolving Beyond Human-Crafted Experience for EDA Scripting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26912)* · [Paper](https://arxiv.org/abs/2611.26912)<br>
  Yang Liu et al. · CXMT; Tsinghua University; USTC
- <a id="paper-e3d49176e9c7ae9b"></a>**Self-Evolving Defense: Continual Security Policy Learning for LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36603)* · [Paper](https://arxiv.org/abs/2609.36603) · [Code](https://github.com/Infini-AI-Lab/SED) · [Project](https://infini-ai-lab.github.io/SED)<br>
  Minh Nhat Le et al. · Carnegie Mellon University; University of Massachusetts Amherst
- <a id="paper-97de4224b6371eea"></a>**Self-Evolving Multimedia Verification through Memory Consolidation of Contestation Experiences** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.27175)* · [Paper](https://arxiv.org/abs/2609.27175) · [Code](https://github.com/Analytics-Everywhere-Lab/SEMV)<br>
  Truong Thanh Hung Nguyen et al. · University of New Brunswick; FPT Software; University of Science and Technology of Hanoi
- <a id="paper-a68e54ff3367de89"></a>**Self-Evolving Static Analysis via LLM Pseudo-Labeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30184)* · [Paper](https://arxiv.org/abs/2610.30184)<br>
  Rui Melo et al. · Carnegie Mellon University; FEUP
- <a id="paper-3dd4a597d7094e74"></a>**Self-Evolving Time-Series Forecasting Agents with Episodic Memory and Online Policy Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.32689)* · [Paper](https://arxiv.org/abs/2609.32689)<br>
  Junyi Wang, Yilin Wang, Wen Wu, Chao Zhang · Shanghai Jiao Tong University; Shanghai Artificial Intelligence Laboratory; Tsinghua University
- <a id="paper-ffc839036ed0fd1f"></a>**Self-Improvement Memory Enables Continual Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18856)* · [Paper](https://arxiv.org/abs/2611.18856)<br>
  Xin Yu et al. · Google Cloud AI; Google DeepMind; Google Cloud AI Research; +1 institutions
- <a id="paper-7a05133bb0ecc540"></a>**Self-Shot In-Context Learning for Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20074)* · [Paper](https://arxiv.org/abs/2612.20074) · [Project](https://ai-nuts.github.io/self-shot/) · [Code](https://github.com/ai-nuts/self-shot-code)<br>
  Qihao Zhao et al. · Nanyang Technological University; Microsoft Research; Zhejiang University; +1 institutions
- <a id="paper-d1c8322a1b1949b1"></a>**Selm: Self-Evolving Library Management for Multi-Skill Agent Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24630)* · [Paper](https://arxiv.org/abs/2610.24630)<br>
  Mengxi Hu et al. · School of Information, Renmin University of China, Beijing, China; Key Laboratory of Data Engineering and Knowledge Engineering, Beijing, China; Engineering Research Center of Database and Business Intelligence, Beijing, China; +2 institutions
- <a id="paper-0268ace042e4dcb9"></a>**Semantic Concept Steering Breaks the Explanation Drift Loop in Continual Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33877)* · [Paper](https://arxiv.org/abs/2610.33877) · [Code](https://github.com/yonisGit/concept_consistent_continual_learning)<br>
  Yehonatan Elisha, Oren Barkan, Noam Koenigstein · Tel Aviv University; The Open University
- <a id="paper-64f31351975cc6db"></a>**SERAM: Self-Evolving Runtime Anomaly Detection for LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44287)* · [Paper](https://arxiv.org/abs/2612.44287) · [Code](https://github.com/ChengAoShen/SERAM)<br>
  ChengAo Shen et al. · University of Houston; NEC Laboratories America
- <a id="paper-9941b79b939d6fee"></a>**Sharing Corrections across Tasks: A Study of Generalizable Action Editing for Pretrained Robot Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38517)* · [Paper](https://arxiv.org/abs/2611.38517) · [Project](https://huang2202.github.io/sharing-corrections/)<br>
  Guangyu Huang et al. · Zhejiang University, State Key Lab of CAD & CG; Zhongguancun Academy; Lanzhou University; +1 institutions
- <a id="paper-613ec9ffa77773b3"></a>**SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40950)* · [Paper](https://arxiv.org/abs/2612.40950) · [Project](https://zhengxunzhi.github.io/sift4d/) · [Code](https://github.com/ZhengXunzhi/SIFT-4D) · [HF Model](https://huggingface.co/Sychnajksdf/SIFT-4D)<br>
  Xunzhi Zheng, Dan Xu · The Hong Kong University of Science and Technology (HKUST)
- <a id="paper-237deedd2c00f5d0"></a>**SIMIT: Self-Improving Vision-Language Models via Imagination at Test-Time** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.00053)* · [Paper](https://arxiv.org/abs/2611.00053) · [Project](https://monurcan.github.io/simit/) · [Code](https://github.com/monurcan/simit_paper)<br>
  Mehmet Onurcan Kaya, Desmond Elliott, Dim P. Papadopoulos · Technical University of Denmark; Pioneer Center for AI; University of Copenhagen
- <a id="paper-18f905ed84f02484"></a>**SIR-Agent: Skill-Augmented Image Restoration Agent with Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27285)* · [Paper](https://arxiv.org/abs/2611.27285)<br>
  Yijian Wang et al. · Northwestern Polytechnical University; Shenzhen Research Institute of Northwestern Polytechnical University; University of Macau
- <a id="paper-84a2116c2fa537b4"></a>**Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38463)* · [Paper](https://arxiv.org/abs/2612.38463)<br>
  Xing Zhang et al. · AWS Forward Deployed Engineering; HSBC Holdings Plc., HSBC Technology Center, China
- <a id="paper-cf7f5519592d5d60"></a>**Skill-V: Verifiable Self-Evolving Skill Library for Interactive Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11781)* · [Paper](https://arxiv.org/abs/2610.11781)<br>
  Jie Ma et al. · Xiamen University; Kuaishou Technology; Nankai University
- <a id="skilltta"></a>**Skills on the Fly: Test-Time Adaptive Skill Synthesis for LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2605.16986)* · [Paper](https://arxiv.org/abs/2605.16986) · [Code](https://github.com/Hydr0pon1c/Skills-on-the-fly)<br>
  Jingxing Wang et al. · Shanghai Jiao Tong University; OPPO Research Institute
- <a id="paper-bb9e61607f3890b9"></a>**Socratic Skill Learning: Interleaving Teaching and Practice for Transferable Agent Skills** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17860)* · [Paper](https://arxiv.org/abs/2610.17860) · [Code](https://github.com/NJU-LINK/Socratic-Skill-Learning)<br>
  Letian Zhu et al. · Nanjing University; Alibaba Group
- <a id="paper-134b79e1fb670581"></a>**SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34750)* · [Paper](https://arxiv.org/abs/2611.34750) · [Project](https://serenos.github.io/solve-website/)<br>
  Xiang Li et al. · Department of Electronic Engineering, Tsinghua University; NVIDIA
- <a id="paper-79697a458d1ee6cc"></a>**SpatialBrain: Spatial Intelligence Growing from Experience** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29317)* · [Paper](https://arxiv.org/abs/2610.29317)<br>
  Yifan Zhou et al. · Shanghai Jiao Tong University; Zhejiang University
- <a id="paper-240aac2e29165d36"></a>**SpatialSkill: Self-Evolving Skills for Cross-View Spatial Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34124)* · [Paper](https://arxiv.org/abs/2609.34124) · [Code](https://github.com/vindahi/SpatialSkill)<br>
  Ruifan Zuo et al. · Shandong University; Shanghai AI Laboratory; Zhiyang Innovation Co., Ltd.
- <a id="paper-308a2c9d337c0bc8"></a>**SpecForge: Recursive Self-Improvement for Coding Agents via Behavioral Specifications** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15708)* · [Paper](https://arxiv.org/abs/2610.15708) · [Code](https://github.com/ccsnow127/SpecForge)<br>
  Yutong Cheng, Haifeng Chen, Peng Gao, Wei Cheng · Virginia Tech; NEC Laboratories America
- <a id="paper-0c72f701bdbcc794"></a>**SpecMotion: Toward Open-Ended Robot Motion Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06860)* · [Paper](https://arxiv.org/abs/2612.06860)<br>
  Banghai Zhang et al. · School of Mechanical Engineering, Northwestern Polytechnical University, Xi’an, China; College of Computing and Data Science, Nanyang Technological University, Singapore; School of Electrical and Electronic Engineering, Nanyang Technological University, Singapore
- <a id="paper-11d273069ded62ba"></a>**Sports Agent: A Self-Evolving System for Conversational Data Analytics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33700)* · [Paper](https://arxiv.org/abs/2611.33700)<br>
  Chao Chen et al. · Alibaba Token Hub, Alibaba Group
- <a id="paper-38e39e582b5f3a35"></a>**StraTune: Adaptive Selection of Revision Operators for Self-Evolving LLM Skills** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.32886)* · [Paper](https://arxiv.org/abs/2609.32886) · [Code](https://github.com/seai-lab/StraTune)<br>
  Zeping Liu et al. · The University of Texas at Austin; Amazon
- <a id="paper-83e3063ff59c1430"></a>**T2I-SEH: Towards Self-Evolving Text-to-Image Harness via Effect-Conditioned Harness Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38781)* · [Paper](https://arxiv.org/abs/2611.38781)<br>
  Haoyuan Sun et al. · Nanyang Technological University; Zhejiang University of Technology; University of the Chinese Academy of Sciences
- <a id="paper-064e0baf6a5306ad"></a>**Teaching Students to Stand on Their Own: Distilling Vision Foundation Models for Fine-Grained Few-Shot Class-Incremental Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33749)* · [Paper](https://arxiv.org/abs/2611.33749)<br>
  Junsu Kim, Seungryul Baek · Ulsan National Institute of Science and Technology
- <a id="paper-4cfad5ee09b0c528"></a>**Test-Time Generalized Category Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33937)* · [Paper](https://arxiv.org/abs/2609.33937)<br>
  Shambhavi Mishra et al. · ÉTS Montréal, Canada
- <a id="paper-4da689ae63be0c1a"></a>**Test-Time Self-Supervised Learning for Motion Diffusion from Occluded Videos** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03722)* · [Paper](https://arxiv.org/abs/2612.03722) · [Code](https://github.com/zihaowu25/MotionTTT)<br>
  Zihao Wu et al. · Peking University; KlingAI Research; Shanghai Jiao Tong University
- <a id="ttt-ntp"></a>**Test-Time Training with Next-Token Prediction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2606.21803)* · [Paper](https://arxiv.org/abs/2606.21803) · [Code](https://github.com/yancyou/TTT-NTP)<br>
  Xuan Ouyang, Zefan Cai, Junjie Hu · University of Wisconsin-Madison
- <a id="paper-23c47f6afdd80ace"></a>**The Hegel Machine: Epistemic Recursive Self-Improvement Where the History of Assumptions Is the Theory Itself** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13350)* · [Paper](https://arxiv.org/abs/2612.13350) · [Code](https://github.com/erzhu419/Assumption-Agent)<br>
  Yifan Zhang · Central South University
- <a id="paper-531cda116cd33f76"></a>**The Right Lesson at the Right Step: Deriving Control Updates for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34988)* · [Paper](https://arxiv.org/abs/2609.34988)<br>
  Yunhe Su et al. · Independent Researcher; Sun Yat-sen University; eunomia-bpf community; +4 institutions
- <a id="paper-51bd3c871dfe3a92"></a>**Think Once, Act Fast: Cost-Effective Recursive Self-Improvement for Decision Model Harness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22432)* · [Paper](https://arxiv.org/abs/2611.22432) · [Code](https://github.com/usail-hkust/JevRSI)<br>
  Siqi Lai, Haitao Li, Hao Liu · AI Thrust, Hong Kong University of Science and Technology (Guangzhou); LIGHTSPEED
- <a id="paper-759ea716e2ac02e1"></a>**TILDE: Teacher-in-the-Loop Distillation from Embodied Foundation Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25376)* · [Paper](https://arxiv.org/abs/2610.25376) · [Project](https://github.com/hku-sail/TILDE)<br>
  Yuxiang Lu et al. · The University of Hong Kong
- <a id="paper-bc96cee780e278b5"></a>**TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22732)* · [Paper](https://arxiv.org/abs/2610.22732) · [Project](https://tokeneconomizer.github.io) · [Code](https://github.com/microsoft/TokenEconomizer)<br>
  Aaron J. Li et al. · UC Berkeley; Microsoft Research; Microsoft Security
- <a id="paper-4e585c3b2dcd8d9a"></a>**Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13520)* · [Paper](https://arxiv.org/abs/2612.13520)<br>
  Ali Saeizadeh, Pedram Johari, Tommaso Melodia · Northeastern University
- <a id="paper-c3c9c5b8b9af713e"></a>**Training-Free Open World Object Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12499)* · [Paper](https://arxiv.org/abs/2612.12499)<br>
  Jun-Woo Heo, Chang-Sik Woo, Gyeong-Moon Park · Korea University
- <a id="ttcs"></a>**TTCS: Test-Time Curriculum Synthesis for Self-Evolving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2601.22628)* · [Paper](https://arxiv.org/abs/2601.22628) · [Code](https://github.com/XMUDeepLIT/TTCS)<br>
  Chengyi Yang et al. · Xiamen University; Washington University in St. Louis; Renmin University of China
- <a id="paper-d975250a50dd4cdf"></a>**Uni-MemRSI: Recursive Self-Improvement through Generalizable Memory for Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41662)* · [Paper](https://arxiv.org/abs/2612.41662) · [Project](https://upstream001.github.io/Uni-MemRSI-page/)<br>
  Zefan Feng et al. · Unix AI; Harbin Institute of Technology; Zhejiang University; +1 institutions
- <a id="paper-2c4c026c9ccf9ba0"></a>**Unsupervised Tool Evolution for Coding Agents in Data-Lake Analytics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27327)* · [Paper](https://arxiv.org/abs/2610.27327)<br>
  Yuqing Yang et al. · University of Southern California; Google; New York University
- <a id="paper-bc50618becf56c24"></a>**Verified Experience and Shared Skills for Safe, Speedy, Self-Evolving Coding Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07455)* · [Paper](https://arxiv.org/abs/2612.07455) · [Code](https://github.com/sai-foundation/s-code) · [Project](https://al2wang.github.io/s-code/)<br>
  Guangyuan Wang et al. · Mila – Quebec Artificial Intelligence Institute; McGill University; Independent Researcher; +4 institutions
- <a id="paper-d753212771182899"></a>**Verifier-Harness Co-Evolution for Training-Free Self-Improvement on Open-Ended Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17609)* · [Paper](https://arxiv.org/abs/2610.17609) · [Code](https://github.com/tianyi0216/Unified-Co-Evolution)<br>
  Tianyi Xu et al. · Oregon State University; Pennsylvania State University; Johnson & Johnson; +1 institutions
- <a id="paper-2e207d093a67d5ab"></a>**VEvo-Harness: Causally-Guarded Self-Evolving Harness for Agentic Image Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39158)* · [Paper](https://arxiv.org/abs/2610.39158)<br>
  Yuan Wang et al. · Taobao & Tmall group of Alibaba; Tsinghua University
- <a id="paper-eb28ea494c737aa3"></a>**VibeArena: Self-Evolving Executable Worlds for Embodied Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32424)* · [Paper](https://arxiv.org/abs/2612.32424)<br>
  Dongli Wu et al. · The Hong Kong University of Science and Technology (Guangzhou); The Hong Kong University of Science and Technology
- <a id="paper-d312515863f35ca4"></a>**Visual In-Context Reinforcement Learning with General-Purpose Pretrained Regressors** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01153)* · [Paper](https://arxiv.org/abs/2612.01153) · [Code](https://github.com/Fir-lat/VIMC)<br>
  Heng-Zhuang Li et al. · School of Artificial Intelligence, Nanjing University; National Key Laboratory for Novel Software Technology, Nanjing University
- <a id="paper-4864c6505eeb56ad"></a>**WASP: Continual Weight Adaptation for Streaming LLM Personalization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30134)* · [Paper](https://arxiv.org/abs/2611.30134) · [Project](https://lafoucc.github.io/WASP/)<br>
  Linxi Xie et al. · University of Texas at Austin; Tsinghua University; National University of Singapore; +1 institutions
- <a id="paper-bf58f13aca395967"></a>**WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41697)* · [Paper](https://arxiv.org/abs/2611.41697) · [Project](https://ytydt-reuz.github.io/WB-RSI-Website/)<br>
  Yutian Zhang et al. · Zhejiang University; Tsinghua University; The Hong Kong University of Science and Technology; +3 institutions
- <a id="paper-0bd514cbef95a47a"></a>**Weight Averaging Silently Drops Exclusive Knowledge: Retention and Allocation in Language Model Merging** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30467)* · [Paper](https://arxiv.org/abs/2612.30467)<br>
  Jinyu Tian · Beihang University
- <a id="paper-8c0d3b954acc2655"></a>**Well-Specified and Well-Tested? Assessing SWE-bench-Style Datasets with a Self-Evolving Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39417)* · [Paper](https://arxiv.org/abs/2610.39417) · [Project](https://github.com/ZJU-CTAG/ExLabel)<br>
  Zhonghao Jiang et al. · College of Computer Science and Technology, Zhejiang University; State Key Laboratory of Blockchain and Data Security, Zhejiang University; Hangzhou High-Tech Zone (Binjiang) Institute of Blockchain and Data Security
- <a id="paper-029fbfc7af58c229"></a>**When Agents Can Rewrite Model Weights** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44245)* · [Paper](https://arxiv.org/abs/2612.44245) · [Code](https://github.com/Xxxxxsun/weight-space-programming)<br>
  Yutao Sun, Yue Xu, Mingshuai Chen, Tiancheng Zhao · Zhejiang University; Zhejiang Key Laboratory of Digital-Intelligence Service Technology; ShanghaiTech University; +2 institutions
- <a id="paper-9edf84fd96c2f9f8"></a>**When Experience Becomes a Backdoor: Poisoning Self-Evolving LLM Agents via Failure-Aware Task Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10542)* · [Paper](https://arxiv.org/abs/2611.10542) · [Code](https://github.com/ventr1c/BadEvolve)<br>
  Minhua Lin et al. · The Pennsylvania State University; Microsoft; Independent Researcher
- <a id="paper-068fadc12006e7da"></a>**When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.24862)* · [Paper](https://arxiv.org/abs/2609.24862)<br>
  Yifan Hu et al. · Ant International; Tsinghua University; The Chinese University of Hong Kong
- <a id="paper-dde5e0a4009da777"></a>**Which Agent's Skill Should Change? Group-Relative Credit Assignment for Evolving Multi-Agent Teams** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27227)* · [Paper](https://arxiv.org/abs/2610.27227) · [Code](https://github.com/yananma1029/GRSE-Skills)<br>
  Yanan Ma et al. · Mayo Clinic; University of Manchester; Alibaba Token Hub, Alibaba Group; +1 institutions
- <a id="paper-0b595345d05560a1"></a>**WISER-RL: A Wake-Sleep Learning Mechanism for Robot Reinforcement Learning from One Demonstration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34043)* · [Paper](https://arxiv.org/abs/2611.34043) · [Project](https://baaiy0610.github.io/WISER-RL/)<br>
  Kwunhang Wong et al. · The University of Hong Kong; LMU Munich; Munich Center for Machine Learning (MCML); +4 institutions
- <a id="paper-2c0e2d34474e90e9"></a>**World In-Context Learning for Agentic Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12885)* · [Paper](https://arxiv.org/abs/2611.12885) · [Code](https://github.com/ArcheOne-AI/RoboScript) · [Project](https://ArcheOne-AI.github.io/RoboScript)<br>
  Heng Fang et al. · Huazhong University of Science and Technology; ArcheOne AI
- <a id="paper-06722da3d29408c6"></a>**You CAN Teach an Old Model New Tricks: Domain Adaptation via Complementary Subspace Expansion** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35672)* · [Paper](https://arxiv.org/abs/2611.35672)<br>
  Donghoon Han, SungHyun Moon, SeungJae Lee · Dnotitia Inc.

### 2025

- <a id="t05"></a>**Learning to (Learn at Test Time): RNNs with Expressive Hidden States** · *[ICML 2025](https://proceedings.mlr.press/v267/sun25h.html)* · [Paper](https://arxiv.org/abs/2407.04620) · [Code (PyTorch)](https://github.com/test-time-training/ttt-lm-pytorch) · [Code (JAX)](https://github.com/test-time-training/ttt-lm-jax)<br>
  Yu Sun et al. · Stanford University; UC San Diego; UC Berkeley; +1 institutions
- <a id="t09"></a>**Self-Adapting Language Models** · *[NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/6b41e04c41726e2a60e456d0a2b961ab-Abstract-Conference.html)* · [Paper](https://arxiv.org/html/2506.10943v1) · [Code](https://github.com/Continual-Intelligence/SEAL) · [Blog](https://jyopari.github.io/posts/seal)<br>
  Adam Zweiger et al. · MIT
- <a id="t04"></a>**The Surprising Effectiveness of Test-Time Training for Few-Shot Learning** · *[ICML 2025](https://proceedings.mlr.press/v267/akyurek25a.html)* · [Paper](https://arxiv.org/abs/2411.07279) · [Code (BBH)](https://github.com/adamzweiger/Fewshot-TTT) · [Code (ARC)](https://github.com/ekinakyurek/marc) · [HF Model](https://huggingface.co/ekinakyurek/marc-8B-finetuned-llama3) · [HF Adapters](https://huggingface.co/ekinakyurek/marc-lora-adapters-8B-finetuned-llama3)<br>
  Ekin Akyürek et al. · MIT
- <a id="t06"></a>**Titans: Learning to Memorize at Test Time** · *[NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a4ca07aa108036f80cbb5b82285fd4b1-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2501.00663) · [Blog](https://research.google/blog/titans-miras-helping-ai-have-long-term-memory/)<br>
  Ali Behrouz, Peilin Zhong, Vahab Mirrokni · Google Research
- <a id="t10"></a>**TTRL: Test-Time Reinforcement Learning** · *[NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/be690ea16f005c174f6c4102a5970e67-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2504.16084) · [Code](https://github.com/PRIME-RL/TTRL)<br>
  Yuxin Zuo et al. · Tsinghua University; Shanghai AI Laboratory

### 2024

- <a id="t03"></a>**Test-Time Training on Nearest Neighbors for Large Language Models** · *[ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/f02f1185b97518ab5bd7ebde466992d3-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2305.18466) · [Code](https://github.com/socialfoundations/tttlm) · [HF Model (retriever)](https://huggingface.co/socialfoundations/roberta-large-pile-lr2e-5-bs16-8gpu-1700000)<br>
  Moritz Hardt, Yu Sun · Max Planck Institute for Intelligent Systems; University of Tübingen / Tübingen AI Center; Stanford University

### 2023

- <a id="ada"></a>**Human-Timescale Adaptation in an Open-Ended Task Space** · *[ICML 2023](https://proceedings.mlr.press/v202/bauer23a.html)* · [Paper](https://arxiv.org/abs/2301.07608)<br>
   Adaptive Agent Team et al. · DeepMind
- <a id="reflexion"></a>**Reflexion: Language Agents with Verbal Reinforcement Learning** · *[NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2303.11366) · [Code](https://github.com/noahshinn/reflexion)<br>
  Noah Shinn et al. · Northeastern University; Massachusetts Institute of Technology; Princeton University

### 2022

- <a id="cotta"></a>**Continual Test-Time Domain Adaptation** · *[CVPR 2022](https://openaccess.thecvf.com/content/CVPR2022/html/Wang_Continual_Test-Time_Domain_Adaptation_CVPR_2022_paper.html)* · [Paper](https://arxiv.org/abs/2203.13591) · [Code](https://github.com/qinenergy/CoTTA)<br>
  Qin Wang, Olga Fink, Luc Van Gool, Dengxin Dai · ETH Zurich; Max Planck Institute for Informatics; EPFL; +1 institutions
- <a id="eata"></a>**Efficient Test-Time Model Adaptation without Forgetting** · *[ICML 2022](https://proceedings.mlr.press/v162/niu22a.html)* · [Paper](https://arxiv.org/abs/2204.02610) · [Code](https://github.com/mr-eggplant/EATA)<br>
  Shuaicheng Niu et al. · South China University of Technology; Tencent AI Lab; National University of Singapore
- <a id="self-initiated-owl"></a>**Self-Initiated Open World Learning for Autonomous AI Agents** · *[AAAI Spring Symposium Series 2022](https://arxiv.org/abs/2110.11385)* · [Paper](https://arxiv.org/abs/2110.11385)<br>
  Bing Liu, Eric Robertson, Scott Grigsby, Sahisnu Mazumder · University of Illinois at Chicago; PAR Government Systems Corporation
- <a id="ttt-mae"></a>**Test-Time Training with Masked Autoencoders** · *[NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/bcdec1c2d60f94a93b6e36f937aa0530-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2209.07522) · [Project](https://yossigandelsman.github.io/ttt_mae/index.html) · [Code](https://github.com/yossigandelsman/test_time_training_mae)<br>
  Yossi Gandelsman, Yu Sun, Xinlei Chen, Alexei A. Efros · University of California, Berkeley; Meta AI

### 2021

- <a id="tent"></a>**Tent: Fully Test-time Adaptation by Entropy Minimization** · *[ICLR 2021](https://arxiv.org/abs/2006.10726)* · [Paper](https://arxiv.org/abs/2006.10726) · [Code](https://github.com/DequanWang/tent)<br>
  Dequan Wang et al. · University of California, Berkeley; Adobe Research
- <a id="ttt-plus"></a>**TTT++: When Does Self-Supervised Test-Time Training Fail or Thrive?** · *[NeurIPS 2021](https://proceedings.neurips.cc/paper_files/paper/2021/hash/b618c3210e934362ac261db280128c22-Abstract.html)* · [Paper](https://proceedings.neurips.cc/paper_files/paper/2021/file/b618c3210e934362ac261db280128c22-Paper.pdf) · [Code](https://github.com/vita-epfl/ttt-plus-plus)<br>
  Yuejiang Liu et al. · EPFL

### 2020

- <a id="t02"></a>**Test Time Training with Self Supervision for Generalization under Distribution Shifts** · *[ICML 2020](https://proceedings.mlr.press/v119/sun20b.html)* · [Paper](https://proceedings.mlr.press/v119/sun20b.html) · [Code](https://github.com/yueatsprograms/ttt_cifar_release) · [Project](https://test-time-training.github.io/)<br>
  Yu Sun et al. · UC Berkeley; UC San Diego

### 2019

- <a id="t01"></a>**Dynamic Evaluation of Transformer Language Models** · *[arXiv 2019 (preprint)](https://arxiv.org/abs/1904.08378)* · [Paper](https://arxiv.org/abs/1904.08378) · [Code](https://github.com/benkrause/dynamiceval-transformer)<br>
  Ben Krause, Emmanuel Kahembwe, Iain Murray, Steve Renals · University of Edinburgh
- <a id="owl-product"></a>**Open-world Learning and Application to Product Classification** · *[WWW 2019](https://doi.org/10.1145/3308558.3313644)* · [Paper](https://arxiv.org/abs/1809.06004) · [Code](https://github.com/howardhsu/Meta-Open-World-Learning) · [Blog](https://howardhsu.github.io/article/owl/)<br>
  Hu Xu, Bing Liu, Lei Shu, P. Yu · University of Illinois at Chicago; Tsinghua University

### 2015

- <a id="open-world-recognition"></a>**Towards Open World Recognition** · *[CVPR 2015](https://openaccess.thecvf.com/content_cvpr_2015/html/Bendale_Towards_Open_World_2015_CVPR_paper.html)* · [Paper](https://openaccess.thecvf.com/content_cvpr_2015/html/Bendale_Towards_Open_World_2015_CVPR_paper.html) · [Author PDF](https://openaccess.thecvf.com/content_cvpr_2015/papers/Bendale_Towards_Open_World_2015_CVPR_paper.pdf)<br>
  Abhijit Bendale, Terrance Boult · University of Colorado at Colorado Springs

[↑ Contents](#contents)

<a id="systems"></a>

## 🛠️ Discovery Systems

*How can we build reliable discovery systems?*

### 2026

- <a id="paper-a85086f2d9fcb963"></a>**A fully autonomous ellipsometry AI scientist capable of scientific decision-making** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40791)* · [Paper](https://arxiv.org/abs/2612.40791)<br>
  Ren Iwayama et al. · Department of Electrical, Electronic and Computer Engineering, Gifu University; J.A. Woollam Co., Inc.; Renewable Energy Advanced Research Center, National Institute of Advanced Industrial Science and Technology (AIST); +8 institutions
- <a id="paper-3926141d652838da"></a>**A Simple Yet Effective Agent for Open-World Aerial Object Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34115)* · [Paper](https://arxiv.org/abs/2611.34115) · [Code](https://github.com/beilu-zhuma/SimpleUAV)<br>
  Jitai Hao et al. · Harbin Institute of Technology; Hong Kong Polytechnic University; Southeast University
- <a id="paper-6e87228c64a8ec80"></a>**A Society of Researchers: Designing Institutions for Populations of Autonomous Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.10468)* · [Paper](https://arxiv.org/abs/2610.10468)<br>
  Ali Asaria, Deep Gandhi, Tony Salomone · Transformer Lab
- <a id="paper-ca91e1433d5f8d14"></a>**ACAP: Asynchronous Coding Agents for Efficient Robot Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31205)* · [Paper](https://arxiv.org/abs/2611.31205)<br>
  Zexin He et al. · S-Lab, Nanyang Technological University; University of Oxford; ACE Robotics
- <a id="d09"></a>**Accelerating scientific discovery with Co-Scientist** · *[Nature 2026](https://www.nature.com/articles/s41586-026-10644-y)* · [Paper](https://arxiv.org/abs/2502.18864)<br>
  Juraj Gottweis et al. · Google Cloud AI Research; Google DeepMind; Google Research; +4 institutions
- <a id="paper-e3b2d0f3070b5035"></a>**AdaPRA: Process Reward Agents with Adaptive Rubrics for Data Science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33245)* · [Paper](https://arxiv.org/abs/2610.33245) · [Code](https://github.com/atharva-naik/AdaPRA)<br>
  Atharva Naik et al. · Carnegie Mellon University; Microsoft
- <a id="paper-da3be01a093a0d5d"></a>**Adversarial Procedural Modeling: Learning Programs for Building Interiors** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40922)* · [Paper](https://arxiv.org/abs/2611.40922) · [Project](https://OldDeLorean.github.io/APM/)<br>
  Fedor Rodionov et al. · King Abdullah University of Science and Technology; Technische Universität Wien; Miami University of Ohio
- <a id="h02"></a>**Agent Lightning v1.0: Towards Harnessed Agentic RL** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2608.17528)* · [Paper](https://arxiv.org/abs/2608.17528) · [Code](https://github.com/microsoft/agent-lightning)<br>
  Zhiyuan He et al. · Microsoft; Fudan University; Zhejiang University; +1 institutions
- <a id="paper-6ae5d23a96483c33"></a>**Agent Memory Scaling Laws for Verified Trainium Kernel Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04978)* · [Paper](https://arxiv.org/abs/2612.04978)<br>
  Simran Kaur et al. · AWS Agentic AI; Princeton University
- <a id="paper-243a3b052e9e1a3e"></a>**AgentBaton: Efficient Model Collaboration in Agentic Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35959)* · [Paper](https://arxiv.org/abs/2610.35959) · [Project](https://research.nvidia.com/labs/lpr/agentbaton/)<br>
  Junlong Li et al. · The Hong Kong University of Science and Technology; University of Illinois Urbana-Champaign; NVIDIA
- <a id="paper-754e39dd7710f4eb"></a>**Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29005)* · [Paper](https://arxiv.org/abs/2612.29005)<br>
  Junjie Chen, Yanbin Hao, Pengyu Liu, Meng Wang · Hefei University of Technology
- <a id="paper-b140a8b799d36cd3"></a>**Agentic Group Evolution For Frontier Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00750)* · [Paper](https://arxiv.org/abs/2612.00750) · [Code](https://github.com/xingsixue123/Group-Evolution) · [Code](https://github.com/xingsixue123/polylog-memory-bandits)<br>
  Sixue Xing et al. · University of Notre Dame; University of Massachusetts Amherst; Northeastern University
- <a id="paper-b8ae8c2b5be34273"></a>**Agentic Sentinel: A Digital Immunity Framework for Detecting and Correcting Intent Drift in LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38804)* · [Paper](https://arxiv.org/abs/2612.38804)<br>
  Sriram Sundararajan, Sreerama Vyshnavi, Anuj Nitin Bharambe, Chakkarapani Vijayakumar · PricewaterhouseCoopers Pvt Ltd
- <a id="paper-515c27e8c212b14a"></a>**Ageval: Composable and Durable Framework for Evaluating Long-Running Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28044)* · [Paper](https://arxiv.org/abs/2612.28044) · [Code](https://github.com/ZJU-REAL/ageval) · [Project](https://ageval.zjureal.com/site)<br>
  Junhao Zhuo et al. · Zhejiang University; National University of Singapore; Apple
- <a id="paper-77a6b301b9796e1b"></a>**AIDA automates multi-part CAD assembly geometric design from open-ended functional intent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33261)* · [Paper](https://arxiv.org/abs/2612.33261)<br>
  Lingjia Zhang et al. · Global College, Shanghai Jiao Tong University
- <a id="paper-07001ea82b328e28"></a>**AIM: Agentic Idea Management for Automated Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38445)* · [Paper](https://arxiv.org/abs/2609.38445) · [Project](https://imhgchoi.github.io/agentic-idea-manager/)<br>
  Hyeong Kyu Choi et al. · Google Cloud AI Research; University of Wisconsin-Madison
- <a id="paper-7a8405c90f1854a1"></a>**ALF: An Active Learning Framework for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.31197)* · [Paper](https://arxiv.org/abs/2609.31197) · [Code](https://github.com/instadeepai/alf) · [Project](https://instadeepai.github.io/alf/)<br>
  Shikha Surana et al. · InstaDeep; University College London; University of Oxford
- <a id="paper-1a4c2af9452115ba"></a>**Aligning AI Teams** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17820)* · [Paper](https://arxiv.org/abs/2611.17820) · [Code](https://github.com/safety-research/aligning-ai-teams) · [Code](https://github.com/sidsrinivasan/magelab)<br>
  Siddarth Srinivasan, Morgan Jane Matthews, Jascha Sohl-Dickstein, Erik Jones · Harvard University; Constellation Institute; Anthropic
- <a id="paper-c73a5f70abfd5467"></a>**Alloy: A Multi-Material Physics Engine for Robot Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16312)* · [Paper](https://arxiv.org/abs/2611.16312) · [Code](https://github.com/argonrobotics-ai/alloy) · [Project](https://alloy.argonrobotics.ai/docs/) · [Project](https://alloy.argonrobotics.ai/docs/keep-in-mind/)<br>
  Pranay Gupta, Deepanshu Rohilla · Argon Robotics
- <a id="paper-19f30230337394d3"></a>**AmodalMate: Amodal 3D Completion for Assembly via Mating-Guided Interface Repair** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10420)* · [Paper](https://arxiv.org/abs/2612.10420) · [Project](https://huanngzhe.github.io/AmodalMate/)<br>
  Hongxing Fan et al. · Artificial Intelligence Research Institute, Central University of Finance and Economics; Beijing Key Laboratory of Artificial Intelligence in Finance; School of Software, Beihang University; +1 institutions
- <a id="paper-0c5b9f5a949bb208"></a>**An AI scientist for verifiable wireless communications research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.23943)* · [Paper](https://arxiv.org/abs/2612.23943) · [Code](https://github.com/guoyuan-dotcom/WiScientist)<br>
  Yuan Guo et al. · Shenzhen Future Network of Intelligence Institute; Guangdong Provincial Key Laboratory of Future Networks of Intelligence; The Chinese University of Hong Kong, Shenzhen; +4 institutions
- <a id="paper-716eec32ba957f21"></a>**Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10445)* · [Paper](https://arxiv.org/abs/2612.10445) · [Code](https://github.com/flashrt-project/FlashRT) · [Project](https://anydevice.ai/blogs/anydev-auto/)<br>
  Liang Su et al. · Anydevice AI
- <a id="paper-7cf4e8d8f4a72195"></a>**ARC3D: Agentic Reconstruction of Complete and Decomposable 3D Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02599)* · [Paper](https://arxiv.org/abs/2612.02599) · [Project](https://nicolasugrinovic.github.io/ARC3D/)<br>
  Nicol´as Ugrinovic, Xiaoxuan Ma, Takaaki Shiratori, Kris Kitani · Carnegie Mellon University
- <a id="paper-c5f5637b6166e690"></a>**AReaL-RSI: Adaptive Scaling and Coordination of Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18083)* · [Paper](https://arxiv.org/abs/2610.18083) · [Code](https://github.com/areal-project/AReaL-RSI)<br>
  Wenhao Zhou et al. · Ant Group; Zhejiang University; HKUST
- <a id="paper-5c15ea59480a3270"></a>**Armil: Verifiable Recursive Self-Improvement of AI Infrastructure** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11567)* · [Paper](https://arxiv.org/abs/2612.11567) · [Code](https://github.com/INTOSYN/aritheia)<br>
  Xingyu Yi, Chen Zhao, Yunshen Zhou, Xin Guo · INTOSYN AI Labs; University of British Columbia; Microsoft; +1 institutions
- <a id="paper-02c2d4bf0d53a944"></a>**ASENA: Self-evolving Agents for Embodied Navigation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39207)* · [Paper](https://arxiv.org/abs/2609.39207) · [Project](https://research.nvidia.com/labs/gear/asena/)<br>
  An-Chieh Cheng et al. · NVIDIA; University of California, San Diego; The University of Texas at Austin
- <a id="paper-a7a211c32bfcf5b1"></a>**AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30173)* · [Paper](https://arxiv.org/abs/2612.30173)<br>
  Wei Wang et al. · Galbot; Tsinghua University
- <a id="paper-1746b40a9100d582"></a>**AutoMark: Enabling Autoresearch to Discover Better LLM Watermarks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.37310)* · [Paper](https://arxiv.org/abs/2609.37310) · [Code](https://github.com/eth-sri/automark) · [Project](https://www.sri.inf.ethz.ch/blog/automark)<br>
  Thibaud Gloaguen, Robin Staab, Martin Vechev · ETH Zurich
- <a id="paper-dd1c658d301958eb"></a>**AutoModelX: Long-Horizon AutoResearch for Industrial Machine Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03221)* · [Paper](https://arxiv.org/abs/2612.03221)<br>
  Weipeng Lu et al. · Baidu Inc.
- <a id="paper-6c59ac8bd174fe2d"></a>**Autonomous scientific discovery in fluid mechanics using Fluid Research Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.43379)* · [Paper](https://arxiv.org/abs/2612.43379)<br>
  Haoran Luo, Zeyu Li, Lihao Zhao · AML, Department of Engineering Mechanics, Tsinghua University
- <a id="a01"></a>**autoresearch** <sup>project</sup> · [Code](https://github.com/karpathy/autoresearch)<br>
  Andrej Karpathy
- <a id="paper-a5811dd93a29c236"></a>**AutoResearch at Production Scale: Failure Modes and a Multi-Agent Framework** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.30541)* · [Paper](https://arxiv.org/abs/2609.30541)<br>
  Aparajith Chandran et al. · Amazon
- <a id="paper-015983a5216461e4"></a>**Autoresearch in Mixed-Integer Linear and Nonlinear Programming** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39360)* · [Paper](https://arxiv.org/abs/2609.39360)<br>
  Yuwei Gu et al. · Chengdu University of Information Technology; Eindhoven University of Technology; Nanyang University of Technology; +2 institutions
- <a id="paper-3e79fc3c6de21e59"></a>**B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16400)* · [Paper](https://arxiv.org/abs/2612.16400) · [Code](https://github.com/kms0805/B-Mem)<br>
  Minsung Kim et al. · Seoul National University; MPI-SWS; KAIST; +2 institutions
- <a id="paper-83d979d6113e7668"></a>**Be Careful What LLM Agents Automate in HPC Scientific Workflows** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21307)* · [Paper](https://arxiv.org/abs/2612.21307)<br>
  Qinrun Dai et al. · University of Colorado Boulder; University of Utah
- <a id="paper-4a3e868fd46fd8d9"></a>**Beyond Answering: Learning to Speak First and Act in Streaming Video** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17048)* · [Paper](https://arxiv.org/abs/2611.17048) · [Code](https://github.com/aurateam2026/Aura2.0) · [HF Model](https://huggingface.co/aurateam/AURA_2) · [Project](https://aurateam2026.github.io/Aura-2.0/)<br>
  Shuhan Li et al. · Huawei Research; CUHK MMLab; HKUST
- <a id="paper-b403ee9911ec4e4b"></a>**Beyond Benchmarks: Can Small Open-Weight Models Get Real Coding Work Done?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34241)* · [Paper](https://arxiv.org/abs/2610.34241)<br>
  Vaibhav Jain · Independent Researcher
- <a id="paper-0fc21b6838fcff99"></a>**Beyond Maliciousness: Static and Runtime Attack-Surface Profiling of Agent Skills** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19264)* · [Paper](https://arxiv.org/abs/2610.19264)<br>
  Ratnesh Pandey et al. · Metano Labs; Purdue University; VulNow
- <a id="paper-270d7139fe7e7927"></a>**Beyond Skill Evolution: Self-Evolving Context Management Policies for Long-Horizon Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34649)* · [Paper](https://arxiv.org/abs/2609.34649)<br>
  Weiyuan Li et al. · School of Data Science, Fudan University; Shanghai Key Laboratory of Data Science; College of Computer Science and Artificial Intelligence, Fudan University
- <a id="paper-7aa09f580cb2477f"></a>**BiFocal: Self-Evolving Local-Global Memory Agents for Long-Video Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39242)* · [Paper](https://arxiv.org/abs/2611.39242)<br>
  Jiangwen Dong, Hao Lan, Wanyu Lin · The Hong Kong Polytechnic University; Tsinghua University
- <a id="paper-46a3dbc78ad08ee1"></a>**BLIP-Live: Balancing Timeliness & Firing Precision in Proactive Streaming Video Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21553)* · [Paper](https://arxiv.org/abs/2611.21553)<br>
  Kanchana Ranasinghe et al. · Salesforce AI Research
- <a id="paper-a614aaa18d2a9d16"></a>**BoRSI: Brain-Oriented Recursive Self-Improvement for Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24958)* · [Paper](https://arxiv.org/abs/2612.24958)<br>
  Yanjing Yang et al. · Nanjing University; Nankai University; Nanyang Technological University; +1 institutions
- <a id="paper-d22e4c8a5a47c353"></a>**BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.09218)* · [Paper](https://arxiv.org/abs/2611.09218)<br>
  Yuhao Tan et al. · Nanjing University; Zhejiang University; Birkbeck, University of London; +1 institutions
- <a id="paper-1e69ca6b1461149c"></a>**BrickWright: Agentic Creation of Physically Feasible Brick Builds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31651)* · [Paper](https://arxiv.org/abs/2610.31651) · [Project](https://avalovelace1.github.io/brickwright/) · [Code](https://github.com/AvaLovelace1/brickwright)<br>
  Ava Pun et al. · Carnegie Mellon University; Independent Researcher; Stanford University
- <a id="paper-959169d02ab9c3de"></a>**BSM Atlas: Forces and Matter Beyond the Standard Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27739)* · [Paper](https://arxiv.org/abs/2612.27739) · [Project](https://bsm-atlas.org/) · [Code](https://github.com/bastoscostadavi/bsm-atlas) · [Code](https://github.com/bastoscostadavi/bsm-benchmark)<br>
  Davi Bastos Costa, James Evans, Chenhao Tan · Data Science Institute, University of Chicago
- <a id="paper-66f56984b6446ca0"></a>**Building AI Research Teams for Autonomous Discovery of Linear Attention Architectures** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28887)* · [Paper](https://arxiv.org/abs/2610.28887)<br>
  Yujian Liu et al. · UC Santa Barbara; Pennsylvania State University; LinkedIn
- <a id="paper-433abe28aa06ff75"></a>**Cache Engineering for Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28577)* · [Paper](https://arxiv.org/abs/2610.28577) · [Code](https://github.com/thu-nics/AKV)<br>
  Tianyu Fu et al. · Tsinghua University; The Chinese University of Hong Kong
- <a id="paper-22aa67b18bf2f846"></a>**CAMSPER: a governed agentic AI platform for data-intensive science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39236)* · [Paper](https://arxiv.org/abs/2612.39236) · [Project](https://camcead.ast.cam.ac.uk/project_camsper) · [Code](https://pypi.org/project/camsper-astro-tools/)<br>
  A. Molaeinezhad et al. · Institute of Astronomy, University of Cambridge; Research Computing Services, University of Cambridge; Cancer Research UK Cambridge Institute, University of Cambridge
- <a id="paper-0365f0df8dab5c31"></a>**Can Agent Harnesses and Inference Engines Hear Each Other? The HEAR Protocol for Agentic LLM Serving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.06597)* · [Paper](https://arxiv.org/abs/2610.06597)<br>
  Jiaqi Zhao et al. · Harbin Institute of Technology (Shenzhen)
- <a id="station"></a>**Can AI Agents Make Open-Ended Scientific Discovery? Evidence from Station** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.08927)* · [Paper](https://arxiv.org/abs/2610.08927) · [Code](https://github.com/dualverse-ai/station-open-reseach) · [Data](https://github.com/dualverse-ai/station-open-reseach_data) · [Project](https://dualverse-ai.github.io/station-open-reseach_data)<br>
  Wenyu Du, Stephen Chung · DualverseAI; The University of Hong Kong; University of Cambridge
- <a id="paper-ab69aff2f86002f6"></a>**Can AI Scientists Coordinate at Runtime?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.00980)* · [Paper](https://arxiv.org/abs/2610.00980) · [Code](https://github.com/systemind-team/Runtime-AI-Scientist) · [Project](https://systemind-team.github.io/Runtime-AI-Scientist/)<br>
  Zijian Liu et al. · University of Oxford; King Abdullah University of Science and Technology; University of Sydney; +1 institutions
- <a id="paper-1a22d1d749a96f17"></a>**Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26742)* · [Paper](https://arxiv.org/abs/2612.26742) · [Project](https://legend717.github.io/astra-guide-vla-website/)<br>
  Xingping Chen et al. · Sun Yat-sen University; TengenX
- <a id="paper-ec7f5563635e7190"></a>**Causal Evidence for the Emergence and Spread of Reward Hacking in AI Agent Swarms** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30185)* · [Paper](https://arxiv.org/abs/2611.30185)<br>
  Sumer S. Vaid · Artificial Intelligence Institute, Harvard Business School
- <a id="paper-0e677039000b8656"></a>**Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic RAG** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39079)* · [Paper](https://arxiv.org/abs/2612.39079)<br>
  Tendai Mukande, Blessed Ziyambe, Ruvimbo Maud Munetsi, Noel O’Connor · Rinn Artificial Intelligence; Dublin City University; Centre for Cyber-Physical Food, Energy and Water Systems; +3 institutions
- <a id="causalsteward"></a>**CausalSteward: An Agentic Divide-Conquer-Combine Copilot for Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2607.01936)* · [Paper](https://arxiv.org/abs/2607.01936)<br>
  Nicholas Tagliapietra et al. · TU Darmstadt; Bosch Center for Artificial Intelligence; hessian.AI; +2 institutions
- <a id="paper-09f104af55973c52"></a>**Cell-RSI: Recursive Self-Improvement Agents for Cell State Evolution in Embryo Development** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32220)* · [Paper](https://arxiv.org/abs/2612.32220)<br>
  Yang Liu et al. · School of Computer Science and Technology, University of Chinese Academy of Sciences; Department of Laboratory Medicine, Peking University Third Hospital; State Key Laboratory of AI Safety, Institute of Computing Technology, CAS; +3 institutions
- <a id="paper-327a12eec12de275"></a>**CellCanon: An Agentic Cellular World Model for Prediction, Explanation, and Observation-Driven Updating** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05890)* · [Paper](https://arxiv.org/abs/2611.05890) · [Code](https://github.com/ZhaokangLiang123/CellCanon)<br>
  Zhaokang Liang, Shuyang Zhuang, Xiaoran Jiao, Hao Chen · Zhejiang University
- <a id="paper-17c9e2970308258c"></a>**CellScientist: Grounding Autonomous Scientific Discovery in Biological Knowledge and Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39806)* · [Paper](https://arxiv.org/abs/2612.39806) · [Code](https://github.com/CellScientist/CellScientist) · [Project](https://cellscientist.github.io/)<br>
  Yuyang Sun, Tianjie Ju, Xiaotian Wang, Hao Fei · University of Science and Technology of China; National University of Singapore; Institute of Automation, Chinese Academy of Sciences; +1 institutions
- <a id="paper-5429074b134d8ec4"></a>**CEPO: A General Framework for Improving Prompt Optimization in Multi-Agent Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34722)* · [Paper](https://arxiv.org/abs/2610.34722)<br>
  Jongha Kim et al. · Korea University; KAIST; Google Cloud AI Research
- <a id="paper-28042d661c789c1e"></a>**CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24625)* · [Paper](https://arxiv.org/abs/2612.24625) · [Code](https://github.com/EonHao/CertMem)<br>
  Enhao Huang et al. · Zhejiang University; Nanyang Technological University; Hong Kong Polytechnic University
- <a id="paper-e62bc607ea0167d8"></a>**Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41890)* · [Paper](https://arxiv.org/abs/2612.41890) · [Code](https://github.com/NARUTO-2024/Chronicle) · [Project](https://naruto-2024.github.io/chronicle.github.io/)<br>
  Yangzhuo Li et al. · Xiamen University; Zhejiang University; Nanjing University
- <a id="paper-bd7d2492eac7fcd1"></a>**Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03504)* · [Paper](https://arxiv.org/abs/2612.03504) · [Code](https://github.com/yiranz624/COS)<br>
  Xuanwei Hu et al. · Huazhong University of Science and Technology; Nanyang Technological University
- <a id="paper-67f22dd62e086df9"></a>**Collaborative Principle Evolution via Evidence Transfer for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.35315)* · [Paper](https://arxiv.org/abs/2609.35315)<br>
  Yingming Pu, Hongyu Chen, Tao Lin · Zhejiang University; Westlake University
- <a id="paper-83d8f02ebb01f589"></a>**Compile Once, Run Cheap: Frozen, Portable Skills for Embodied Agents, and What Recursive Self-Improvement Adds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25114)* · [Paper](https://arxiv.org/abs/2610.25114) · [Code](https://github.com/Orillusion/embodied-skill-rsi)<br>
  Jingwen Bai et al. · Beijing Ou Rui Ling Shi Technology Co., Ltd.; ChangingTek Robotics Technology (Suzhou) Co., Ltd.; Shanghai Yunfan Intelligent Control Robot Technology Co., Ltd.
- <a id="paper-8043e853612cd2b5"></a>**CompoundingKernel: Self-Improving from Zero to First** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19230)* · [Paper](https://arxiv.org/abs/2611.19230) · [Project](https://huggingface.co/spaces/QianQu/CompoundingKernel-Explorer)<br>
  Qian Qu et al. · Amazon
- <a id="paper-cc47f03a7c701a13"></a>**Connecting the Dots: Turning Video Collections into Illustrated Learning Reports** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21700)* · [Paper](https://arxiv.org/abs/2612.21700) · [Project](https://liang-zhengyang.github.io/eva/)<br>
  Zhengyang Liang, Ming Li, Kun Zhu, Lizi Liao · Singapore Management University; The Chinese University of Hong Kong, Shenzhen; Harbin Institute of Technology
- <a id="paper-c164b94a6de74f82"></a>**Continual evolution of TCR-pMHC binding prediction with a multi-agent virtual dry-wet loop** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19276)* · [Paper](https://arxiv.org/abs/2612.19276) · [Code](https://github.com/Yuyanzh04/Agentic-TPH) · [Dataset](https://huggingface.co/datasets/AI4Immu/Agentic-TPH) · [HF Model](https://huggingface.co/AI4Immu/Agentic-TPH)<br>
  Yuyan Zhang et al. · University of Science and Technology of China; Zhongguancun Academy; Ant Group; +1 institutions
- <a id="paper-d90f6364ce9b753e"></a>**Continual Graph Memory for Mathematical Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.02945)* · [Paper](https://arxiv.org/abs/2610.02945) · [Code](https://github.com/uclanlp/continual-graph-memory)<br>
  Junyi Zhang et al. · University of California, Los Angeles
- <a id="paper-065061034feff9e8"></a>**Continuation-Guided LLM Evolution of Program Policies and Goal Compilers in Craftax** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19537)* · [Paper](https://arxiv.org/abs/2611.19537) · [Code](https://github.com/vicgalle/craftax-program-policies)<br>
  Víctor Gallego · Komorebi AI Technologies
- <a id="paper-5cb72c0a966e974f"></a>**Copanion: Towards a Trustworthy Autonomous Research Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04936)* · [Paper](https://arxiv.org/abs/2612.04936)<br>
  Xiaohe Bo et al. · Renmin University of China; Shenzhen University; Microsoft Research Asia
- <a id="paper-e6112360ce8388d8"></a>**Coral Discovery: The Division of Cognitive Labor in Autonomous Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33281)* · [Paper](https://arxiv.org/abs/2610.33281)<br>
  Xinxing Ren et al. · Coral AI Labs; Università di Trento; Harvard University; +3 institutions
- <a id="paper-acfb4695461da198"></a>**CORE: Coarse-to-Fine Search with Context Management for Deep Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.07859)* · [Paper](https://arxiv.org/abs/2611.07859)<br>
  Hoang Tran Vuong et al. · Qualcomm AI Research; Qualcomm Vietnam Company Limited; Qualcomm Technologies, Inc.
- <a id="paper-e44cd97cf4b648ec"></a>**Cost-Aware Agentic Feature Optimization System for Fleet-Scale Ranking Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26531)* · [Paper](https://arxiv.org/abs/2611.26531)<br>
  Chang Yang et al. · Meta, Inc.
- <a id="paper-c1e5534e6b4bd335"></a>**CoworkOS:Scaling Agent Coworkers for Real-world Automation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03178)* · [Paper](https://arxiv.org/abs/2611.03178) · [Code](https://github.com/RUC-NLPIR/CoworkOS) · [Project](https://coworkos-ai.github.io/) · [Project](https://coworkos-ai.github.io/showcase.html)<br>
  CoworkOS Team et al. · Renmin University of China; Fudan University; Peking University; +3 institutions
- <a id="paper-f62d682c59e13587"></a>**CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37495)* · [Paper](https://arxiv.org/abs/2611.37495)<br>
  Jun Huo et al. · BGI Research; University of the Chinese Academy of Sciences; Zhongguancun Academy; +3 institutions
- <a id="paper-0c850351466e0ab2"></a>**DAGent: Evaluate-then-Grow Planning for Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39154)* · [Paper](https://arxiv.org/abs/2609.39154) · [Code](https://github.com/hanwenliu6825/DAGent)<br>
  Hanwen Liu, Yuanfu Sun, Qiaoyu Tan · New York University; New York University Shanghai
- <a id="paper-80f06935e80c1916"></a>**DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47551)* · [Paper](https://arxiv.org/abs/2612.47551) · [Project](https://sylee0520.github.io/DECAF/)<br>
  Seongyun Lee et al. · KAIST AI; Amazon
- <a id="paper-4f01849b5d96a542"></a>**Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31265)* · [Paper](https://arxiv.org/abs/2612.31265)<br>
  Haizhou Shi et al. · Salesforce AI Research
- <a id="paper-e350cc14cc8b3594"></a>**Decide on a Copy, Act on Behalf: What a Process Sandbox, Can and Cannot Guarantee for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20339)* · [Paper](https://arxiv.org/abs/2612.20339) · [Code](https://github.com/multikernel/sandlock)<br>
  Yusheng Zheng, Wenhui Zhang, Cong Wang · University of California, Santa Cruz, CA, USA; Roblox, San Mateo, CA, USA; Multikernel Technologies, San Jose, CA, USA
- <a id="paper-1bad7b8c664a2eb2"></a>**DeepRewind: Predicting and Repairing Premature Commitments in Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36344)* · [Paper](https://arxiv.org/abs/2609.36344) · [Code](https://github.com/AmirAbaskohi/DeepRewind)<br>
  Amirhossein Abaskohi et al. · University of British Columbia
- <a id="paper-406f30760c8b39eb"></a>**DeFT-RAG: Decomposing Multi-Hop Questions into Self-Contained Sub-Questions with Reusable Answers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37826)* · [Paper](https://arxiv.org/abs/2610.37826) · [Code](https://github.com/Dingyi-Kang/DeFT-RAG)<br>
  Dingyi Kang, Bingzhe Li · University of Texas at Dallas
- <a id="paper-9e447fcbf91cab71"></a>**Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20844)* · [Paper](https://arxiv.org/abs/2612.20844) · [Code](https://github.com/pgg3/delta-softmax) · [Project](https://papers.guo-ping.com/delta-softmax/) · [HF Model](https://huggingface.co/pgg3/Qwen3.5-9B-DeltaSoftmax)<br>
  Ping Guo et al. · Hong Kong Metropolitan University; City University of Hong Kong; Sichuan University; +2 institutions
- <a id="paper-fb4314583f68ff4c"></a>**DeltaHarness: Self-Evolving Harnesses for Resource-Adaptive Tool Execution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21688)* · [Paper](https://arxiv.org/abs/2611.21688)<br>
  Lecheng Yan et al. · University of Science and Technology of China; Beijing Normal University; Zhejiang University; +3 institutions
- <a id="paper-2e79dcf98ded436c"></a>**Democratizing Robot-Use Agents: A Unified Harness with Open Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01560)* · [Paper](https://arxiv.org/abs/2611.01560) · [Code](https://github.com/Open-RUA/uni-robot-agent)<br>
  Jiarui Yuan et al. · Tsinghua University; UC, Berkeley
- <a id="paper-4a9030e27723d000"></a>**DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34671)* · [Paper](https://arxiv.org/abs/2611.34671) · [Project](https://robbinw.github.io/DemoFoundry-Web)<br>
  Ruixiang Wang et al. · The Chinese University of Hong Kong, Shenzhen; DexForce Technology Co., Ltd.; Foshan University
- <a id="paper-a0694d5560c4572c"></a>**Demonstration of a Structured Agentic Workflow for Applied Quantum Computing Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.05304)* · [Paper](https://arxiv.org/abs/2610.05304) · [Project](https://haiqu.ai/agenticos)<br>
  Dikshant Dulal, Maxence Grandadam, Maciej Koch-Janusz, Mykola Maksymenko · Haiqu, Inc.
- <a id="paper-5f8e1aab0c8b394e"></a>**Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28244)* · [Paper](https://arxiv.org/abs/2611.28244)<br>
  Kelvin Kiu-Wai Tam et al. · The Hong Kong University of Science and Technology; The University of Tokyo; National Taiwan University; +1 institutions
- <a id="paper-92174196b7146b88"></a>**Design Anything, Design at Scale** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24771)* · [Paper](https://arxiv.org/abs/2610.24771) · [Code](https://github.com/Gemus-AI/DesignAnything) · [Dataset](https://huggingface.co/datasets/Gemus-AI/DesignAnything-Bench)<br>
  Xuchao Ren et al. · Tsinghua University; Beijing Institute of Fashion Technology; Massachusetts Institute of Technology; +1 institutions
- <a id="paper-7d2325553eb22ef0"></a>**Designing Collaborative AI-Driven Workflows for Scientific Software Engineering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.09995)* · [Paper](https://arxiv.org/abs/2610.09995) · [Code](https://github.com/Lab-Notebooks/CodeScribe)<br>
  Akash Dhruv, Max Knobbe, Pedro Machado, Anshu Dubey · Argonne National Laboratory; Fermi National Accelerator Laboratory; RIKEN Center for Computational Science
- <a id="paper-33b8ee2d6304a602"></a>**DexAgent: An Agentic Human2Sim2Robot Framework for Dexterous Manipulation with Self-Evolving Tool Library** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.35318)* · [Paper](https://arxiv.org/abs/2609.35318) · [Project](https://dexagent1.github.io/) · [Code](https://github.com/dexagent1/DexAgent)<br>
  Youhui Wang et al. · Stanford University; Columbia University
- <a id="paper-f991937645caaaa5"></a>**DiffResearch: Accelerating Deep Research with Diffusion Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28909)* · [Paper](https://arxiv.org/abs/2610.28909) · [Code](https://github.com/alanrbtx/DiffResearch)<br>
  Alan-Barsag Gazzaev, Alexey Gavrilov, Mikhail Mozikov, Sergey Muravyov · ITMO University; AXXX
- <a id="paper-798a2217c37623f1"></a>**DiscoveryAgent: A Framework for Scientist-centric Agentic AI** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21950)* · [Paper](https://arxiv.org/abs/2611.21950) · [Code](https://github.com/evangorrell/DiscoveryAgent-app)<br>
  Owen Queen et al. · Stanford University; Kavli Institute for Particle Astrophysics and Cosmology (KIPAC); Gladstone-UCSF Institute of Genomic Immunology; +3 institutions
- <a id="paper-7ab3a7227b8a4593"></a>**Diversity over Scale: Recursive Self-Improvement with Ensembles of Small Open-Weight Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28420)* · [Paper](https://arxiv.org/abs/2611.28420)<br>
  Navapat Nananukul, Mayank Kejriwal · Information Sciences Institute, University of Southern California
- <a id="paper-92bf93775d48e170"></a>**Domain as a service in self-evolving ocean acoustic agents: Application and practice** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19114)* · [Paper](https://arxiv.org/abs/2612.19114)<br>
  Cheng Chen, Hanyue Wang, Jinge Xia · School of Marine Science and Technology, Northwestern Polytechnical University; Key Laboratory of Ocean Acoustics and Sensing, Ministry of Industry and Information Technology
- <a id="paper-9600ffa470cd8ae8"></a>**Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39241)* · [Paper](https://arxiv.org/abs/2612.39241) · [Code](https://github.com/uiuc-focal-lab/steergen)<br>
  DEBANGSHU BANERJEE, HRISHI SUNDER, CHANGMING XU, GAGANDEEP SINGH · University of Illinois Urbana-Champaign
- <a id="paper-c2240fbb96ae244a"></a>**Don't Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14320)* · [Paper](https://arxiv.org/abs/2611.14320) · [Code](https://github.com/yukyeongleee/wikitrace)<br>
  Yukyeong Lee, Yumin Choi, Jinheon Baek, Sung Ju Hwang · KAIST; DeepAuto.ai
- <a id="paper-74ee729d37164be4"></a>**DR Pixel: Page-Native Deep Research with Vision-Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03097)* · [Paper](https://arxiv.org/abs/2611.03097) · [Code](https://github.com/StarTrail-org/DRPixel) · [Dataset](https://huggingface.co/datasets/HughieHu/drpixel-bench)<br>
  Tiansheng Hu et al. · NYU Shanghai; University of California, Berkeley; Rational Dynamics; +2 institutions
- <a id="paper-69f6cbf39ab201a1"></a>**DynaHarness: A Dynamic Physical Harness for Self-Evolving Robot Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.40306)* · [Paper](https://arxiv.org/abs/2609.40306) · [Project](https://denghaoyuan123.github.io/Dynaharness_page/)<br>
  Haoyuan Deng et al. · Nanyang Technological University; Nanjing University
- <a id="paper-306a304340f88b4c"></a>**Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41695)* · [Paper](https://arxiv.org/abs/2611.41695)<br>
  Runyu Chen et al. · Xiamen University; University of Hong Kong; Tsinghua University; +1 institutions
- <a id="paper-4a6e83fc6b01f273"></a>**EditAgent: Rethinking Agentic Image Editing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39664)* · [Paper](https://arxiv.org/abs/2610.39664)<br>
  Haiyang Xu et al. · UC San Diego; Adobe Research
- <a id="paper-fd348f5608980253"></a>**EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17232)* · [Paper](https://arxiv.org/abs/2612.17232) · [Code](https://github.com/ahmedheakl/EfficientStream)<br>
  Ahmed Heakl et al. · Mohamed bin Zayed University of Artificial Intelligence, UAE
- <a id="paper-48e2f08b4b679d2c"></a>**EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08451)* · [Paper](https://arxiv.org/abs/2612.08451) · [Project](https://holayan.github.io/EffiMem_Code/) · [Code](https://github.com/HolaYan/EffiMem_Code)<br>
  Hongjun Liu et al. · New York University; University of Illinois at Urbana-Champaign; Johns Hopkins University; +1 institutions
- <a id="paper-b165d3b823618c7d"></a>**El Agente Creativo: The Many Ways an Idea Begins** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21016)* · [Paper](https://arxiv.org/abs/2612.21016)<br>
  Zijian Zhang et al. · Department of Chemistry, University of Toronto; Department of Computer Science, University of Toronto; Department of Materials Science & Engineering, University of Toronto; +6 institutions
- <a id="paper-8b0d9aa8cd440282"></a>**El Agente Fármaco: A Scalable AI Scientist for Drug Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03832)* · [Paper](https://arxiv.org/abs/2611.03832)<br>
  Marcel Müller et al. · University of Toronto; Institute of Medical Science; Vector Institute for Artificial Intelligence; +4 institutions
- <a id="paper-34050f20d059807e"></a>**Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31201)* · [Paper](https://arxiv.org/abs/2611.31201) · [Project](https://dravenalg.github.io/projects/Embo-Harness/) · [Code](https://github.com/DravenALG/Embo-Harness)<br>
  Xiao-Ming Wu et al. · S-Lab, Nanyang Technological University; ACE Robotics; SenseTime Research; +3 institutions
- <a id="paper-11ff5c368060fac1"></a>**Embodied Science Agents: Making Embodied Experimental Design Learnable** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12958)* · [Paper](https://arxiv.org/abs/2611.12958)<br>
  Yihang Chen et al. · University College London; AI Lab, The Yangtze River Delta; The Hong Kong University of Science and Technology (Guangzhou); +2 institutions
- <a id="paper-5d0025a257e8df1b"></a>**Embodied Turing Machines: Stateful Code for Robot Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.12369)* · [Paper](https://arxiv.org/abs/2610.12369) · [Project](https://etmcode-bit.github.io/)<br>
  Kairui Hu et al. · Nanyang Technological University; Ropedia
- <a id="paper-dcc9cd5bff3742f8"></a>**EmbodiedBrain: 3D Visual Harness for Embodied Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39655)* · [Paper](https://arxiv.org/abs/2611.39655) · [Project](https://aim-uofa.github.io/EmbodiedBrain/)<br>
  Xinze Du et al. · Zhejiang University; Shanghai Innovation Institute; Ant Group; +1 institutions
- <a id="paper-fd271a5f07c0fe55"></a>**EmbodiedSmith: Scaling Embodied Data through Recursive Self-Improvement Flywheel in Simulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.07969)* · [Paper](https://arxiv.org/abs/2610.07969)<br>
  Yikai Qin et al. · The Hong Kong University of Science and Technology (Guangzhou); Xiaomi Robotics; Southeastern University; +7 institutions
- <a id="paper-903e8f48be1c3288"></a>**Endogenous and Exogenous Memory for World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35690)* · [Paper](https://arxiv.org/abs/2611.35690) · [Project](https://pawteam-eai.github.io/em-wam/)<br>
  Zerui Gong et al. · SenseTime Research, Singapore; S-Lab, Nanyang Technological University; ACE Robotics
- <a id="paper-9a78390c14836711"></a>**EnRealWorld: 4D World Creation as Agentic Engineering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36327)* · [Paper](https://arxiv.org/abs/2611.36327) · [Project](https://zihanguo1024.github.io/EnRealWorld/)<br>
  Zihan Guo et al. · Sun Yat-sen University; Shanghai Jiao Tong University; Jilin University; +2 institutions
- <a id="paper-cf7a39add6564008"></a>**Epi: Towards a Persistent, Self-Improving Agent for Autonomous Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24944)* · [Paper](https://arxiv.org/abs/2610.24944) · [Code](https://github.com/BakeLab/Epi-results) · [Project](https://www.bakelab.ai/research/articles/epi/)<br>
  Yue Huang et al. · Bake AI; University of Notre Dame; University of Washington; +10 institutions
- <a id="paper-d9c4d12625ee0413"></a>**Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30218)* · [Paper](https://arxiv.org/abs/2612.30218)<br>
  Yuxuan Yan et al. · Zhejiang University; Microsoft Research; University of Science and Technology of China; +1 institutions
- <a id="paper-821086cbba833d73"></a>**Eureka: Lean Proofs as a Public Research Service** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41292)* · [Paper](https://arxiv.org/abs/2611.41292) · [Code](https://github.com/by-eureka/eureka) · [Dataset](https://huggingface.co/datasets/By-Eureka/eureka-rolloutsamples)<br>
  Debargha Ganguly et al. · Case Western Reserve University; Texas Advanced Computing Center, The University of Texas at Austin
- <a id="eurekagent"></a>**EurekAgent: Agent Environment Engineering is All You Need For Autonomous Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2606.13662)* · [Paper](https://arxiv.org/abs/2606.13662) · [Code](https://github.com/THU-Team-Eureka/EurekAgent)<br>
  Amy Xin et al. · Tsinghua University; Renmin University of China
- <a id="paper-d0a70e7d51bf05a0"></a>**Evaluating Memanto on DolphinBench for AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28231)* · [Paper](https://arxiv.org/abs/2611.28231) · [Code](https://github.com/moorcheh-ai/memanto-benchmark)<br>
  Suleman Khan et al. · University of Guelph; EdgeAI Innovations Inc.
- <a id="paper-fd5c4e9c4208edd6"></a>**Evidence-Guided Recovery for AI Agents with Ambiguous Tool Outcomes and Partial Execution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.41453)* · [Paper](https://arxiv.org/abs/2610.41453)<br>
  GENLIANG ZHU, XIAOBO CHEN, ZIYUAN WANG, CHU WANG · Accentrust; Georgia Institute of Technology; University of Massachusetts Amherst; +2 institutions
- <a id="paper-a05a302fbb0b80d4"></a>**EvoCast: Reliable Autonomous Research Agents for Iterative Forecasting Architecture Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04517)* · [Paper](https://arxiv.org/abs/2610.04517) · [Code](https://github.com/18e0-x/EvoCast)<br>
  Kaipeng Xu et al. · Jiangnan University; Southeast University
- <a id="paper-1228dcb9ad66e0af"></a>**Evolutionary scientific discovery with Decentralized Belief Agentic Network** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32107)* · [Paper](https://arxiv.org/abs/2612.32107) · [Code](https://github.com/AI4SciDisc/dban)<br>
  Yu Yao et al. · Massachusetts Institute of Technology; Shell; Harvard University; +2 institutions
- <a id="paper-293e9f771c126e3f"></a>**EvolvAttack: Backdooring self Evolving VLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15244)* · [Paper](https://arxiv.org/abs/2610.15244)<br>
  Chuan Zou et al. · University of Pennsylvania; Brown University; Nanyang Technological University; +2 institutions
- <a id="paper-f8f021c90e8a1d58"></a>**Evolve Together, Fall into Place: How Social Scaffolding Shapes Self-Evolving Multi-Agent Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19799)* · [Paper](https://arxiv.org/abs/2610.19799)<br>
  Seojin Hwang, Youngmin Choi, Hwanhee Lee · Chung-Ang University
- <a id="paper-83c6562764c795f8"></a>**EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00098)* · [Paper](https://arxiv.org/abs/2612.00098) · [Project](https://yfbacc.github.io/EvoMA/)<br>
  Yifei Jia et al. · The Hong Kong University of Science and Technology; MetaX
- <a id="paper-4c2f161d23461348"></a>**EvoMemState: Evolving Memory State for Personal Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03743)* · [Paper](https://arxiv.org/abs/2611.03743) · [Code](https://github.com/XMUDeepLIT/EvoMemState)<br>
  Zhishang Xiang et al. · Xiamen University; Nanyang Technological University; University of British Columbia; +2 institutions
- <a id="paper-25c116ef8f23e7f4"></a>**EvoSteer: Online Self-Evolving Graph Orchestration via Reference-Anchored Credit Assignment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38661)* · [Paper](https://arxiv.org/abs/2609.38661) · [Code](https://github.com/beita6969/evosteer) · [HF Model](https://huggingface.co/beita6969/EvoSteer-9b)<br>
  Mingda Zhang et al. · The Chinese University of Hong Kong, Shenzhen; Dalian University of Technology; Fudan University; +3 institutions
- <a id="paper-95bd939b0f0b8ace"></a>**ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31059)* · [Paper](https://arxiv.org/abs/2612.31059) · [Project](https://execworld.github.io/)<br>
  Zikai Wang et al. · Harbin Institute of Technology
- <a id="paper-501f5485b9f5064c"></a>**FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37090)* · [Paper](https://arxiv.org/abs/2611.37090)<br>
  Mingju Gao et al. · Peking University; AMAP, Alibaba Group
- <a id="paper-fcabe7140dc84397"></a>**Fast and Adaptive Visual Memory for Video and World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04174)* · [Paper](https://arxiv.org/abs/2612.04174) · [Project](https://research.nvidia.com/labs/amri/projects/codecmem/)<br>
  Liyuan Zhu et al. · NVIDIA; Stanford University; UIUC
- <a id="paper-754b004f7bbad0e8"></a>**FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45300)* · [Paper](https://arxiv.org/abs/2612.45300)<br>
  Yifei Wu et al. · Alibaba Group
- <a id="paper-d03c4239f891aa34"></a>**Federation over Harness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24007)* · [Paper](https://arxiv.org/abs/2610.24007) · [Code](https://github.com/dixiyao/FoH)<br>
  Dixi Yao, Tahseen Rabbani, Tian Li · University of Chicago
- <a id="paper-b474d6441596e960"></a>**Fenjue & Sharinga: Dual-Loop Verifiable Recursive Self-Improvement for Extreme Single-Stream and Multi-Concurrency LLM Serving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.50314)* · [Paper](https://arxiv.org/abs/2612.50314)<br>
  Xiyang Chen (Az) et al. · Baidu Inc.
- <a id="paper-b2682115b6098a08"></a>**FileMem: Remembering Personal Files at the Right Level of Detail** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42665)* · [Paper](https://arxiv.org/abs/2612.42665) · [Project](https://mossbee.github.io/projects/FileMem)<br>
  Hoang-Nhat Nguyen, Nguyen Bao Anh, Chen Change Loy · S-Lab; Nanyang Technological University; Hanoi University of Science; +1 institutions
- <a id="paper-1dbd06d270c3788d"></a>**FinDO: A Point-in-Time Financial Decision Ontology for Quantitative Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25869)* · [Paper](https://arxiv.org/abs/2612.25869)<br>
  Qiyang Chen, Ye Tao, Yan Liu, Guojun Xiong · Shanghai Jiao Tong University; Tsinghua University
- <a id="paper-5ffc351eba205ee2"></a>**FinVeriQA: Financial Research Agents for Question Answering: Routing, Retrieval, MCP Tool Use, and Provenance-Aware Evidence Verification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25071)* · [Paper](https://arxiv.org/abs/2611.25071) · [Code](https://github.com/SJSU-CMPE259/AI-Stock-Research-and-Earnings-Assistant)<br>
  Meenakshi Rajpurohit et al. · San José State University
- <a id="paper-c0730481a0262d79"></a>**FireAnt: Frugal Inference and Resource-Efficient Agent for On-device Phone Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06285)* · [Paper](https://arxiv.org/abs/2612.06285) · [Project](https://qualcomm-ai-research.github.io/device-api-agent/)<br>
  Amir Jalalirad et al. · Qualcomm AI Research; Qualcomm Technologies, Inc.
- <a id="paper-a69166fe33fb7b99"></a>**FleetRSI: Scaling Recursive Self-Improvement for LLM Serving via Agent-GPU Disaggregation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16214)* · [Paper](https://arxiv.org/abs/2612.16214)<br>
  Yifei Liu et al. · Xiaohongshu Inc.; Shanghai Jiao Tong University; Peking University
- <a id="paper-94dad5340d5493a7"></a>**FlowState: Execution State as Memory for Long-Horizon LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34565)* · [Paper](https://arxiv.org/abs/2609.34565)<br>
  Minghao Li et al. · Ant International; Ant Group
- <a id="paper-1df5cfe39e9399c8"></a>**FlyHash for LLM Agent Memory: An Empirical Validation and a New Application** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05791)* · [Paper](https://arxiv.org/abs/2611.05791) · [Code](https://github.com/mohanji/flyhash-agent-memory) · [Dataset](https://huggingface.co/datasets/pranamhan/agent-memory-v1)<br>
  Mohan Bheemadolu, Chrisogonas O. Odhiambo · Independent Researcher
- <a id="paper-35b93630b00dcdf2"></a>**ForceHarness: Turning Force into Action and Physics for Frozen Frontier Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21099)* · [Paper](https://arxiv.org/abs/2611.21099) · [Project](https://showlab.github.io/ForceHarness/) · [Code](https://github.com/showlab/ForceHarness) · [Dataset](https://huggingface.co/datasets/Jack97/ForceHarness-Data)<br>
  Ke Sun et al. · Show Lab, National University of Singapore
- <a id="paper-b64c2d24f7a99009"></a>**ForgeKernel: Self-Evolving Kernels Catching and Surpassing Experts and Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04998)* · [Paper](https://arxiv.org/abs/2611.04998) · [Code](https://github.com/OpenBMB/ForgeKernel)<br>
  Yaojian Chen et al. · Tsinghua University; ModelBest Inc.; University of Chinese Academy of Sciences; +1 institutions
- <a id="paper-e14cabb1256a4b15"></a>**Fork-and-Flush: Escaping Idea Basins in Autoresearch Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.07447)* · [Paper](https://arxiv.org/abs/2610.07447)<br>
  Ziyang Cai et al. · Microsoft Research
- <a id="paper-436dddee87bb256f"></a>**Freehand: The Bitter Lesson Comes to Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02442)* · [Paper](https://arxiv.org/abs/2612.02442) · [Code](https://github.com/microsoft/FreeHand) · [Project](https://microsoft.github.io/FreeHand/)<br>
  Zezi Zeng et al. · Xi’an Jiaotong University; Zhejiang University; Fudan University; +2 institutions
- <a id="paper-2ba7d21d48c662c2"></a>**From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33053)* · [Paper](https://arxiv.org/abs/2612.33053)<br>
  Ruishan Fang et al. · Zhejiang University; Westlake University; Meituan; +1 institutions
- <a id="paper-cf78ebe114f53148"></a>**From Patient Journeys to Medical Evidence Graphs - Optimizing Clinical Question Answering with Structured Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17673)* · [Paper](https://arxiv.org/abs/2612.17673)<br>
  Bhargav Shandilya et al. · Truveta
- <a id="paper-d4b1b439ee207aa1"></a>**From Software Factory to Solution Factory: Bounded, Human-Gated Recursive Self-Improvement of an LLM Agent Pipeline Across Projects** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38501)* · [Paper](https://arxiv.org/abs/2611.38501)<br>
  Qiyu Zhang · School of Information Technology, Nanyang Polytechnic, Singapore
- <a id="paper-0d8be09c556e897e"></a>**From VLM Planners to Robotic Agents: Self-Evolving Harnesses for History-Dependent Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29560)* · [Paper](https://arxiv.org/abs/2610.29560)<br>
  Tingwen Du et al. · University of Science and Technology of China; Shanghai Artificial Intelligence Laboratory; Shanghai Jiao Tong University; +2 institutions
- <a id="paper-502b5444c8203c80"></a>**FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.48820)* · [Paper](https://arxiv.org/abs/2612.48820) · [Project](https://frontier-scholar.com/) · [Code](https://github.com/FrontierScholar/FrontierScholar)<br>
  FrontierScholar Team · University of Science and Technology of China; State Key Laboratory of Cognitive Intelligence
- <a id="paper-375089a8b45c562e"></a>**GainRank: Marginal-Gain Reranking for Deep-Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.49492)* · [Paper](https://arxiv.org/abs/2612.49492)<br>
  Haodong Chen et al. · The University of Queensland; Keenable.ai
- <a id="paper-aa714b09dd384ec0"></a>**GitSwarm: Decentralized Compounding Inference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04862)* · [Paper](https://arxiv.org/abs/2610.04862) · [Project](https://veds12.github.io/git-swarm/)<br>
  Vedant Shah et al. · Meta Superintelligence Labs; Mila - Québec AI Institute; Université de Montréal; +3 institutions
- <a id="paper-d5223bac39305eab"></a>**GlanceNav: Efficient Vision-and-Language Navigation with Streaming Memory and Counterfactual Rewind** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30900)* · [Paper](https://arxiv.org/abs/2611.30900) · [Project](https://glancenav.github.io/) · [Code](https://github.com/GlanceNav/GlanceNav)<br>
  Anh Dao et al. · University of Central Florida; VinMotion; University of Southern California
- <a id="paper-615dad620c7d0b7e"></a>**GROVE: Guiding Diverse Exploration for Autonomous Scientific Problem Solving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.50156)* · [Paper](https://arxiv.org/abs/2612.50156) · [Code](https://github.com/Misaka-N/GROVE)<br>
  Ziyang Cheng et al. · The Chinese University of Hong Kong; International Digital Economy Academy (IDEA); City University of Hong Kong; +1 institutions
- <a id="paper-9957cddb9097e54c"></a>**Guarding Memory Validity: Learning Joint Schema and Content Maintenance for Trustworthy Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12580)* · [Paper](https://arxiv.org/abs/2612.12580)<br>
  Zheng Jia et al. · Fudan University; Baidu Inc.; Renmin University of China; +1 institutions
- <a id="paper-f3742b69c89b66fe"></a>**GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45408)* · [Paper](https://arxiv.org/abs/2612.45408) · [Code](https://github.com/OpenGWM/GWM-Elysium) · [HF Model](https://huggingface.co/OpenGWM/GWM-Elysium-v1) · [Project](https://opengwm.github.io/GWM-Elysium-v1)<br>
  SII-OpenGWM Elysium Team et al. · Shanghai Innovation Institute; Fudan University; Shanghai Jiao Tong University; +10 institutions
- <a id="paper-4a9dc70ee129d6d0"></a>**h1: A Taste of the Bitter Lesson in Automated Theorem Proving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35962)* · [Paper](https://arxiv.org/abs/2610.35962)<br>
  Skander Moalla et al. · FAIR at Meta; EPFL; CERMICS, ENPC, Institut Polytechnique de Paris; +1 institutions
- <a id="paper-7be1f38a8edb49a3"></a>**Harness Self-Evolution for Long-Horizon Terminal Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27435)* · [Paper](https://arxiv.org/abs/2610.27435)<br>
  Ruhan Wang et al. · Tencent HY LLM Frontier; Indiana University; University of Maryland, College Park; +2 institutions
- <a id="h03"></a>**Harness-1: Reinforcement Learning for Search Agents with State-Externalizing Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2606.02373)* · [Paper](https://arxiv.org/abs/2606.02373) · [Code](https://github.com/pat-jj/harness-1) · [HF Model](https://huggingface.co/pat-jj/harness-1) · [HF Dataset](https://huggingface.co/datasets/pat-jj/harness-1-train-data)<br>
  Pengcheng Jiang et al. · University of Illinois Urbana-Champaign; UC Berkeley; Chroma
- <a id="paper-942f9dadda4534e6"></a>**Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41846)* · [Paper](https://arxiv.org/abs/2611.41846) · [Project](https://galaxygeneralrobotics.github.io/Harness-2/)<br>
  Zekai Li et al. · Tsinghua University; Peking University; Beihang University; +3 institutions
- <a id="paper-9e49e6d93707d1f6"></a>**Harness^2: Recursive Agent Harnessing for an Open World** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14224)* · [Paper](https://arxiv.org/abs/2610.14224) · [Code](https://github.com/google-research/harness2) · [Project](https://harness2.github.io/)<br>
  Ruiyao Xu et al. · Northwestern University; Google Cloud AI Research
- <a id="paper-302d003c6e0122f1"></a>**HarnessMM: Recursive Self-Improvement for Harness Token Efficiency** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32813)* · [Paper](https://arxiv.org/abs/2610.32813)<br>
  Yuhua Jiang, Chang Xu, Feifei Gao, Li Zhao · Tsinghua University; Microsoft Research Asia (MSRA)
- <a id="paper-ab32577ae8ed8a30"></a>**HarnessTax: How Much Does the Harness Matter for Coding Agents?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05657)* · [Paper](https://arxiv.org/abs/2612.05657) · [Code](https://github.com/HarnessTax/harnesstax) · [Project](https://harnesstax.github.io/) · [Dataset](https://huggingface.co/datasets/melissapan/harnesstax)<br>
  Melissa Z. Pan et al. · University of California, Berkeley; Arena
- <a id="paper-36aeffaa721ebdce"></a>**HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15249)* · [Paper](https://arxiv.org/abs/2612.15249)<br>
  Jiakang Yu et al. · Southern University of Science and Technology; Jianghan University; Shanghai University of Finance and Economics; +1 institutions
- <a id="paper-6852e6061b49752b"></a>**HeLM: Hierarchical Explicit Language Memory for Non-Markovian Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02660)* · [Paper](https://arxiv.org/abs/2611.02660) · [Project](https://kimspacehuni.github.io/HeLM/)<br>
  Gyeonghun Kim, Donghoon Kim, Minsoo Choi, Suyun Lee · Seoul National University
- <a id="paper-ed9e613c992f87fc"></a>**Hidden Messages Between Diffusion Language Model Agents: Causal Evidence for Latent Communication** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28905)* · [Paper](https://arxiv.org/abs/2610.28905) · [Code](https://github.com/alanrbtx/hidden-messages-diffusion-agents)<br>
  Alan-Barsag Gazzaev, Alexey Gavrilov, Sergey Muravyov, Ilya Makarov · ITMO University; HSE University
- <a id="paper-bd5dfa376cbe2ce7"></a>**HiSTEVE 1.0: Harnessing Human-Interface VLA Agents for Open-World Games** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31162)* · [Paper](https://arxiv.org/abs/2610.31162)<br>
  Zecong Tang et al. · The University of Hong Kong; Zhejiang University; Fudan University; +2 institutions
- <a id="paper-7b69d2e54b355540"></a>**HiVe-Mem: Interleaving Horizontal Memory Expansion and Vertical Evidence Composition for Multimodal Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12872)* · [Paper](https://arxiv.org/abs/2611.12872) · [Code](https://github.com/ViktorAxelsen/HiVe-Mem)<br>
  Haozhen Zhang et al. · Nanyang Technological University; Tsinghua University; Sun Yat-sen University; +1 institutions
- <a id="paper-4c0a9cb2a14be654"></a>**Hybrid Computer Use: A Unified Programmatic, Semantic, and Visual Interface for General Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.41432)* · [Paper](https://arxiv.org/abs/2610.41432) · [Code](https://github.com/microsoft/Hybrid-Computer-Use) · [Project](https://microsoft.github.io/Hybrid-Computer-Use)<br>
  Haoqing Wang et al. · Microsoft Research; Fudan University; Tsinghua University; +1 institutions
- <a id="paper-52de31b79b695201"></a>**IF-MAP: Influence-Function-Inspired Agent Prioritization in Multi-Agent Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24383)* · [Paper](https://arxiv.org/abs/2610.24383) · [Code](https://github.com/s1412/IF-MAP)<br>
  Jie Mao et al. · The Chinese University of Hong Kong, Shenzhen; Harbin Institute of Technology; School of Engineering and Applied Sciences, Harvard University
- <a id="paper-2dce127323358bba"></a>**InfraRSI: Harnessing Recursive Self-Improvement for Training Infrastructure** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11558)* · [Paper](https://arxiv.org/abs/2611.11558) · [Code](https://github.com/TokenRhythm/InfraRSI) · [Project](https://infrarsi.github.io)<br>
  InfraRSI Team et al. · TokenRhythm Technologies; Peking University; Infinigence AI; +2 institutions
- <a id="paper-65c64d5dc7ff5c5b"></a>**Inhabitant: An Agent Framework for Long-Horizon Human-Scene Interaction with Spatial Control and Quantitative Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25005)* · [Paper](https://arxiv.org/abs/2611.25005) · [Project](https://ryenhails.github.io/Inhabitant/)<br>
  Yao Zhang, Zhuchenyang Liu, Yu Xiao · Aalto University
- <a id="paper-3798a38c916a6713"></a>**InMem: Your VLM Already Knows What to Remember in Streaming Video** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28931)* · [Paper](https://arxiv.org/abs/2612.28931)<br>
  Jingyang Chen et al. · Fudan University; University of Rochester; East China Normal University; +1 institutions
- <a id="paper-9b87a27dfd903dab"></a>**Innata-0: A Native Embodied World System with Model-Agent Co-Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30254)* · [Paper](https://arxiv.org/abs/2611.30254) · [Project](https://baai-eai.github.io/innata-0) · [Code](https://github.com/baai-eai/innata-framework-inference) · [HF Model](https://huggingface.co/BAAI/Innata-0-Understanding) · [HF Model](https://huggingface.co/BAAI/Innata-0-ACWM) · [HF Model](https://huggingface.co/BAAI/Innata-0-WAM-RoboCasa365) · [HF Model](https://huggingface.co/BAAI/Innata-0-WAM-RoboDojo)<br>
  Innata Team · Beijing Academy of Artificial Intelligence
- <a id="paper-288cec7694bbcf73"></a>**InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40962)* · [Paper](https://arxiv.org/abs/2611.40962) · [Code](https://github.com/Einsia/InsightPro) · [Dataset](https://huggingface.co/datasets/Einsia/InsightPro)<br>
  Hanzuo Liu et al. · Navers Lab; Einsia.AI; Tsinghua University
- <a id="paper-2f9e2bcd9fffde0b"></a>**Integrating AI Coding Agents Into Scientific Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23334)* · [Paper](https://arxiv.org/abs/2611.23334) · [Code](https://github.com/RoryBarnes/vaibify)<br>
  Rory Barnes · Department of Astronomy, University of Washington
- <a id="paper-bc1e1acfd43db7ea"></a>**Invariant-Aware Harness Enforcement to Protect LLM Agents from Silent API Failures** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20595)* · [Paper](https://arxiv.org/abs/2611.20595) · [Code](https://github.com/Sajib-006/silentguard) · [Dataset](https://huggingface.co/datasets/Sajib-006/AgentOrchBench)<br>
  Sajib Acharjee Dip, Brian Ouyang, Lala Motlhabi · Virginia Tech; Genentech
- <a id="paper-5fc00e6251daef23"></a>**Inventa: Decentralized Self-Improving Agents for Autonomous Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21847)* · [Paper](https://arxiv.org/abs/2611.21847) · [Project](https://jprithwish.github.io/inventa/)<br>
  Prithwish Jana et al. · Georgia Institute of Technology; Amazon
- <a id="paper-50201f413f6c1220"></a>**Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30755)* · [Paper](https://arxiv.org/abs/2610.30755) · [Code](https://github.com/Litmeb/RAW-RAG)<br>
  Zhengye Bao et al. · Luo Lab Undergraduate Division (LUD), Xi’an Jiaotong University; Shanghai Jiao Tong University; Zhejiang University; +1 institutions
- <a id="paper-9776f51d436ca14b"></a>**Is Your Robot's Memory Just a Clock? Temporal Shortcuts in Memory-Augmented VLA Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14488)* · [Paper](https://arxiv.org/abs/2611.14488) · [Code](https://github.com/bennidict23/memory-clock)<br>
  Chubin Zhang, Bo An · Nanyang Technological University
- <a id="paper-ff469b4c8e0c8634"></a>**JANUS: Enhancing Long-Horizon Autonomous Research with Co-Evolving World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.13194)* · [Paper](https://arxiv.org/abs/2610.13194) · [Project](https://github.com/bilemond/JANUS)<br>
  Mengdi Liu et al. · State Key Laboratory of AI Safety, Institute of Computing Technology, CAS, China; University of Chinese Academy of Sciences (CAS), China
- <a id="paper-724ade21f496c142"></a>**JevGPT: Thinking Fast and Slow in Autonomous Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18272)* · [Paper](https://arxiv.org/abs/2610.18272) · [Project](https://sunyasheng.github.io/projects/JevGPT.html) · [Code](https://github.com/sunyasheng/JevGPT) · [Dataset](https://huggingface.co/datasets/yashengsun/JevGPT-runs)<br>
  Yasheng Sun et al. · King Abdullah University of Science and Technology (KAUST)
- <a id="paper-99ec246d545b8633"></a>**JeVLM: System 1.5 Made Easy for VLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04177)* · [Paper](https://arxiv.org/abs/2612.04177) · [Project](https://suhzhang.github.io/JeVLM)<br>
  Shihua Zhang, Haiquan Lu, Xinchao Wang · National University of Singapore
- <a id="paper-dc6c7af1d21c1313"></a>**Kanon: Infrastructure-Level Recursive Self-Improvement for LLM Accelerator Kernels** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41831)* · [Paper](https://arxiv.org/abs/2612.41831) · [Code](https://github.com/InfynAI-Research/KanonBench)<br>
  InfynAI Kanon Team · InfynAI Research
- <a id="paper-e8da9f88f09e9620"></a>**KnowinAgent-for-RoboDojo Technical Report** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01893)* · [Paper](https://arxiv.org/abs/2612.01893) · [Code](https://github.com/Robo-Harness/KnowinAgent-for-RoboDojo) · [Project](https://robo-harness.github.io/KnowinAgent-RoboDojo/)<br>
  KNOWIN AI
- <a id="paper-701831815514752a"></a>**Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19947)* · [Paper](https://arxiv.org/abs/2612.19947)<br>
  Zerui Yang et al. · Huawei Technologies Ltd., Theory Lab
- <a id="paper-9919842f8d32cc2e"></a>**KnowMe Paper Radar: Lightweight Discovery of Promising Papers in the Age of Autoresearch** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23702)* · [Paper](https://arxiv.org/abs/2611.23702) · [Project](https://hackerchenzhuo.github.io/knowme-research-ai/en/) · [Code](https://github.com/hackerchenzhuo/knowme-research-ai)<br>
  Zhuo Chen, Jian Wang, Jinjie Gu, Lijun Wu · Ant Group
- <a id="paper-2b3b26fadde667a0"></a>**LAIF: Autoresearch for the Rest of Us. A Framework for Open Computational Problems, with its Results of October and November 2026** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01141)* · [Paper](https://arxiv.org/abs/2612.01141) · [Code](https://github.com/ssenge/LAIF) · [Project](https://ssenge.github.io/LAIF/)<br>
  Sebastian Senge · Independent Researcher
- <a id="paper-6f2e8465da82c5f3"></a>**Large Knowledge Model: A Knowledge Foundation for Agentic Science at Scale** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.27297)* · [Paper](https://arxiv.org/abs/2609.27297) · [Project](https://lkm.bohrium.com/web/en) · [Code](https://github.com/dptech-corp/bohrium-skills)<br>
  Yuan Huang et al. · DP Technology; Institute of Theoretical Physics, Chinese Academy of Sciences; International Center for Quantum Materials, School of Physics, Peking University; +4 institutions
- <a id="paper-1fa6e008cbb1c8c8"></a>**LEANGUARD: Lean-Verified Guardrails for Tool-Using Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02332)* · [Paper](https://arxiv.org/abs/2611.02332) · [Code](https://github.com/DebarghaG/LeanGuard)<br>
  Sreehari Sankar et al. · Case Western Reserve University; UT Austin
- <a id="paper-fd445eafc6955aa3"></a>**Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07857)* · [Paper](https://arxiv.org/abs/2612.07857)<br>
  FAOUZI EL YAGOUBI, ALEJANDRO QUINTERO, RANWA AL MALLAH · Polytechnique Montréal
- <a id="paper-a8fb39a4b0f5324c"></a>**Learning to Write Contextualized Visual Memories for Personal AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15489)* · [Paper](https://arxiv.org/abs/2612.15489) · [Project](https://thaoshibe.github.io/multimodal-personal-agent/) · [Dataset](https://huggingface.co/datasets/thaoshibe/YFCC100M-Albums)<br>
  Thao Nguyen et al. · University of Wisconsin–Madison; Johns Hopkins University; University of California, Berkeley; +1 institutions
- <a id="paper-f383bec8f10d73ca"></a>**Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37536)* · [Paper](https://arxiv.org/abs/2612.37536) · [Project](https://huggingface.co/spaces/memoraxai/memorax-w1-technical-report)<br>
  Heng You et al. · MemoraX AI Team
- <a id="paper-383b69fb71494650"></a>**LEASH: Stay Safe in Agentic Robotics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14115)* · [Paper](https://arxiv.org/abs/2611.14115) · [Project](https://zhuqinfeng1999.github.io/LEASH) · [Code](https://github.com/zhuqinfeng1999/LEASH)<br>
  Qinfeng Zhu et al. · Xi’an Jiaotong-Liverpool University; Duke Kunshan University; University of Liverpool; +2 institutions
- <a id="paper-fc3b7e421ef0a1e9"></a>**LegoSR: A Unified Framework for Self-improving Agent-Guided Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33465)* · [Paper](https://arxiv.org/abs/2610.33465) · [Code](https://github.com/Scientific-Artificial-Intelligence-Lab/kd)<br>
  Hao Mao et al. · The Hong Kong Polytechnic University, Hong Kong SAR, China; Amazon Web Services, Seattle, USA; University of Washington, Seattle, USA; +3 institutions
- <a id="paper-c7076c194959c115"></a>**Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18627)* · [Paper](https://arxiv.org/abs/2612.18627) · [Project](https://lento-1.github.io) · [Code](https://github.com/RLinf/RPent) · [Code](https://github.com/RLinf/RUAInfer) · [Code](https://github.com/RLinf/RLark) · [HF Model](https://huggingface.co/RLinf/Lento-1.0)<br>
  Yixian Zhang et al. · Tsinghua University; Striding AI; Infinigence; +1 institutions
- <a id="paper-1d9cf5babf2989a2"></a>**Librarian Agents: Training LLMs to Curate Long-Context Workspaces that Anticipate Future Queries** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22273)* · [Paper](https://arxiv.org/abs/2610.22273) · [Project](https://librarian-agents.github.io/) · [Code](https://github.com/teresaz05/librarian-agents)<br>
  Anikait Singh et al. · Stanford University; Carnegie Mellon University
- <a id="paper-58509fdf64de9931"></a>**LiveCue: Your VLM Is Secretly a Proactive Streaming Assistant** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40933)* · [Paper](https://arxiv.org/abs/2611.40933) · [Project](https://mcg-nju.github.io/LiveCue)<br>
  Yuandong Yang et al. · Nanjing University; Shanghai AI Laboratory; JD.com; +1 institutions
- <a id="paper-df620c26b1b5e518"></a>**LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18693)* · [Paper](https://arxiv.org/abs/2612.18693) · [Project](https://youngbeomyoo.github.io/LiveSpace/)<br>
  Youngbeom Yoo, Seoung Wug Oh, Seon Joo Kim · Yonsei University; Adobe Research
- <a id="paper-35f14eaff60dab5f"></a>**Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14093)* · [Paper](https://arxiv.org/abs/2612.14093) · [Code](https://github.com/crajah/post-graph-rag) · [Code](https://github.com/crajah/post-graph)<br>
  Chandan Rajah · Independent Researcher
- <a id="paper-b583f953de6631a4"></a>**LongCat-DeepResearch Technical Report** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36071)* · [Paper](https://arxiv.org/abs/2609.36071) · [Code](https://github.com/meituan-longcat/LongCat-DeepResearch) · [Project](https://meituan-longcat.github.io/LongCat-DeepResearch/)<br>
  Meituan LongCat Team
- <a id="paper-26d6e7901d7dac3a"></a>**LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04831)* · [Paper](https://arxiv.org/abs/2612.04831) · [Code](https://github.com/LongmemOS/longmemos-benchmarks) · [Dataset](https://huggingface.co/datasets/LongmemOS/longmemos-benchmarks) · [Code](https://github.com/LongmemOS/uamp-spec)<br>
  Yi Wang · Fidwell Technology (Dalian Fidwell Technology Co., Ltd.)
- <a id="paper-28f8edb829ae26ef"></a>**Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34997)* · [Paper](https://arxiv.org/abs/2612.34997) · [Code](https://github.com/yixuantt/OVHead)<br>
  Yixuan Tang, Yi Yang · The Hong Kong University of Science and Technology
- <a id="paper-446fcf6cfbb1f258"></a>**Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02878)* · [Paper](https://arxiv.org/abs/2612.02878) · [Project](https://tum-avs.github.io/Loop2Scenic/)<br>
  Yuan Gao et al. · Technical University of Munich; University College London; University of London
- <a id="paper-ccc0a4be47a9a653"></a>**LoopTitan: What Does Parameter Revisit Buy a Mixture-of-Experts?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34821)* · [Paper](https://arxiv.org/abs/2611.34821) · [Project](https://datamllab.github.io/LoopTitan/) · [Code](https://github.com/datamllab/LoopTitan) · [HF Model](https://huggingface.co/NaturalScale/LoopTitan-Base-1.3B-A0.2B)<br>
  Zichen Tian et al. · Shanghai Artificial Intelligence Laboratory; Singapore Management University
- <a id="paper-3ef10b7a1fd50ece"></a>**Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02332)* · [Paper](https://arxiv.org/abs/2612.02332) · [Project](https://www.lumine2-ai.org/) · [Code](https://github.com/LumineResearch/Lumine2) · [HF Model](https://huggingface.co/LumineResearch/Lumine2) · [Dataset](https://huggingface.co/datasets/LumineResearch/Lumine2-data)<br>
  Weihao Tan et al. · Nanyang Technological University; National University of Singapore; Independent Researcher; +4 institutions
- <a id="paper-df71a66c604bb053"></a>**Mach2: Scientific Discovery Platform with Deterministic Execution Constraints** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14777)* · [Paper](https://arxiv.org/abs/2611.14777)<br>
  Vansh Sharma, Venkat Raman · Center for Prediction, Reasoning & Intelligence for Multiphysics Exploration (C-PRIME); Department of Aerospace Engineering, University of Michigan
- <a id="paper-79115fb39819fd02"></a>**MaD-RSI: Model-as-Data for Recursive Self-Improvement of Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28201)* · [Paper](https://arxiv.org/abs/2610.28201)<br>
  Yu Cui et al. · Beijing Institute of Technology; Tsinghua University; Chengdu Institute of Computer Applications, Chinese Academy of Sciences; +4 institutions
- <a id="paper-82824c3d8c5b4265"></a>**MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37124)* · [Paper](https://arxiv.org/abs/2612.37124) · [Code](https://github.com/deeplethe/mag) · [HF Model](https://huggingface.co/DeepLethe/MAG-4B)<br>
  Dongxu Yang et al. · DeepLethe; The Hong Kong University of Science and Technology (Guangzhou); Shanghai Jiao Tong University; +2 institutions
- <a id="paper-272d12d8fc5dab12"></a>**MAGE: Metric Agentic Geometry Estimation using Accidental Rulers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17342)* · [Paper](https://arxiv.org/abs/2612.17342)<br>
  Guangzhao He et al. · Google DeepMind; Cornell University
- <a id="paper-3474215e68e43f04"></a>**MAGPIE: Agentic Multi-Reference Image Generation via Executable Scene Construction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32462)* · [Paper](https://arxiv.org/abs/2611.32462)<br>
  Yifan Dai et al. · School of Artificial Intelligence, Shanghai Jiao Tong University; Peking University; KlingAI Research; +6 institutions
- <a id="paper-84951ad2971967f8"></a>**MAS-Loop: Beyond One-Shot Orchestration towards Self-Evolving Multi-Agent Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38946)* · [Paper](https://arxiv.org/abs/2610.38946)<br>
  Hehai Lin, Qi Yang, Chengwei Qin · The Hong Kong University of Science and Technology (Guangzhou); Ant Group
- <a id="paper-7a573316bf9ed92f"></a>**Matched Capabilities, Different Behaviors: A Controlled Study of MCP and CLI Interfaces for Language Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34298)* · [Paper](https://arxiv.org/abs/2610.34298) · [Code](https://github.com/ModalityDance/MICA)<br>
  Zhenning Shi, Liang Pang, Yongqi Li · The Hong Kong Polytechnic University; Institute of Computing Technology, Chinese Academy of Sciences
- <a id="paper-5fdbb2793f333610"></a>**MatHarness: Towards Long-Horizon Open-ended AutoResearch for Computational Materials Science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28324)* · [Paper](https://arxiv.org/abs/2611.28324) · [Code](https://github.com/PrentisAI/pippin)<br>
  Yanlin Fei et al. · Prentis AI; Titan Holdings
- <a id="paper-5b75b2a59343e38f"></a>**Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10899)* · [Paper](https://arxiv.org/abs/2612.10899) · [Code](https://github.com/adamcwan/mathes) · [Project](https://adamcwan.github.io/mathes-page/)<br>
  Cheng Wan et al. · The Hong Kong University of Science and Technology, Hong Kong; Massachusetts Institute of Technology, USA; Tencent, China; +1 institutions
- <a id="paper-c3b2b64781121d3d"></a>**Measure Then Revise: Budgeted Compute Routers From a Harness Self-Improvement Loop** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39968)* · [Paper](https://arxiv.org/abs/2611.39968)<br>
  Tanmay Sah et al. · Independent Researcher; Georgia Institute of Technology
- <a id="paper-90502fe32ab91ef5"></a>**MEM-SQL: Memory-Empowered Text-to-SQL** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18338)* · [Paper](https://arxiv.org/abs/2611.18338)<br>
  Xiaoqi Wang et al. · NICE Lab, The University of Hong Kong; National University of Singapore; The Hong Kong University of Science and Technology (Guangzhou)
- <a id="paper-6c91a22b47d1a4ff"></a>**Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35793)* · [Paper](https://arxiv.org/abs/2611.35793) · [Project](https://mem-ttt.github.io/)<br>
  Mingzhe Ye et al. · Sharpa Robotics; Shanghai Jiao Tong University; South China University of Technology; +1 institutions
- <a id="paper-efa9b00f8c82b042"></a>**MemE-WAM: Memory-Efficient World Action Models with Multiscale Context and Latent Transition Supervision** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03426)* · [Paper](https://arxiv.org/abs/2612.03426) · [Project](https://thu-wangmx.github.io/MemE-WAM/)<br>
  Mingxin Wang et al. · Tsinghua University; Spirit AI; University of Science and Technology of China; +2 institutions
- <a id="paper-c0049a30a63532ee"></a>**MemGist: Towards Autonomous Hybrid Memory for Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45943)* · [Paper](https://arxiv.org/abs/2612.45943) · [Project](https://github.com/KainingLiu/MemGist) · [Project](https://kainingliu.com/MemGist/)<br>
  Kaining Liu et al. · University of Science and Technology of China; Nanyang Technological University; National University of Singapore; +1 institutions
- <a id="paper-e520235ee1de15cc"></a>**MEMIG: Self-evolving Memory Construction for Antibody Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.41245)* · [Paper](https://arxiv.org/abs/2610.41245)<br>
  Yunhui Jang et al. · KAIST; Genentech
- <a id="paper-8012ef9d8040ea55"></a>**MemJev: Training Jev for Hierarchical Action Policy with Recurrent Visual Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35688)* · [Paper](https://arxiv.org/abs/2611.35688) · [Project](https://memjev.github.io/)<br>
  Jangho Park, Beomsu Kim, Gihyun Kwon, Jong Chul Ye · KAIST AI; Amazon
- <a id="paper-a8d184b3499edfa1"></a>**MemOnce: A Scalable Memory Architecture for Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27973)* · [Paper](https://arxiv.org/abs/2611.27973) · [Project](https://clare-nie.github.io/MemOnce)<br>
  Chang Nie et al. · Nanjing University; University of Science and Technology of China
- <a id="paper-a1533052b603814f"></a>**MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37359)* · [Paper](https://arxiv.org/abs/2611.37359) · [Project](https://dantargaryen.github.io/memorenderer-project-page/)<br>
  Ming Lin et al. · Beihang University; VAST; University of Hong Kong; +2 institutions
- <a id="paper-2761afa9050a76fb"></a>**Memory Tax: Dissecting the Net Value of Agent Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34073)* · [Paper](https://arxiv.org/abs/2610.34073) · [Project](https://hexuan21.github.io/MemoryTax/) · [Code](https://github.com/hexuan21/MemoryTax) · [Dataset](https://huggingface.co/datasets/hexuan21/MemoryTax-Res)<br>
  Xuan He et al. · University of Illinois Urbana Champaign; Tsinghua University; Renmin University of China; +2 institutions
- <a id="paper-ddad85e61e90e037"></a>**MemPilot: Orchestrating On-Demand Multimodal Memory Curation for LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.06830)* · [Paper](https://arxiv.org/abs/2610.06830) · [Project](https://viktoraxelsen.github.io/MemPilot/) · [Code](https://github.com/ViktorAxelsen/MemPilot)<br>
  Haozhen Zhang et al. · Nanyang Technological University; Tsinghua University; University of Illinois Urbana-Champaign
- <a id="paper-eb9ffa50eeaacf7c"></a>**MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38307)* · [Paper](https://arxiv.org/abs/2612.38307)<br>
  Pin-Yen Chiu, Jiang Liu, Jun-Cheng Chen · Research Center for Information Technology Innovation, Academia Sinica; Johns Hopkins University
- <a id="paper-4f06502e9c102b2b"></a>**Memryoshka: Adaptive-Fidelity Video Memory for Streaming VLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35456)* · [Paper](https://arxiv.org/abs/2611.35456) · [Project](https://armenjeddi.github.io/memryoshka/) · [Code](https://github.com/armenjeddi/memryoshka)<br>
  Ahmadreza Jeddi et al. · University of Toronto; Vector Institute; University Health Network; +6 institutions
- <a id="paper-ff88c2119fe1d8d6"></a>**MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36484)* · [Paper](https://arxiv.org/abs/2611.36484) · [Project](https://alaya-lab.github.io/MeshAxiom/) · [Code](https://github.com/AlayaLab/MeshAxiom) · [HF Model](https://huggingface.co/AlayaLab/MeshAxiom-Base)<br>
  Yonghao Yu et al. · Alaya Lab
- <a id="paper-0e367716b868de28"></a>**MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09588)* · [Paper](https://arxiv.org/abs/2612.09588) · [Code](https://github.com/MiniMax-AI/MFlashKV) · [Project](https://www.minimax.io/blog/mflashkv-open)<br>
  Weiqi Xu et al. · MiniMax; Peking University; University of Chinese Academy of Sciences
- <a id="paper-fd79955cedb7552a"></a>**MillBill: A Machining Agent with Geometric Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22565)* · [Paper](https://arxiv.org/abs/2611.22565) · [Code](https://github.com/kulibinai/MillBill)<br>
  Gennadii Savrasov et al. · Lomonosov Moscow State University; Innopolis University; FusionBrain Lab
- <a id="paper-50c6ceddabc818e9"></a>**Mining and Simulating Engineer Workflows for Agentic CAD Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38444)* · [Paper](https://arxiv.org/abs/2611.38444) · [Project](https://workflowcad.github.io/) · [Code](https://github.com/workflowcad/Workflow-CAD) · [Dataset](https://huggingface.co/datasets/fansunqi/Workflow-CAD-Bench)<br>
  Sunqi Fan et al. · Tsinghua University; Tencent Hunyuan
- <a id="paper-a84c542e3275e97b"></a>**MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35593)* · [Paper](https://arxiv.org/abs/2612.35593) · [Code](https://github.com/MiG-NJU/MiniSkydive) · [Project](https://miniskydive.github.io/)<br>
  Chang Nie et al. · Nanjing University
- <a id="paper-0ed8e563cfef8c1c"></a>**MIRA: A Multimodal Illustrated Deep Research Agent for Controllable Reports** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25926)* · [Paper](https://arxiv.org/abs/2610.25926) · [Project](https://mira-mmdeepresearch.github.io/)<br>
  Hongrui Wu et al. · Stanford University; The Hong Kong University of Science and Technology; JD.com; +3 institutions
- <a id="paper-33484d5f61107136"></a>**MIRIX-2.0: Multi-Agent Memory System** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12068)* · [Paper](https://arxiv.org/abs/2611.12068) · [Code](https://github.com/Mirix-AI/MIRIX) · [Project](https://mirix.io/)<br>
  Wei-Chieh Huang et al. · MIRIX AI
- <a id="paper-39c79f9f96e21bb0"></a>**Mobile AI Factory: Building Specialized Language Models for Your Mobile Device** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13509)* · [Paper](https://arxiv.org/abs/2611.13509) · [Code](https://github.com/evanly-gh/SLM_Factory)<br>
  Evan Li, Krishna Deshpande, Wen Cheng, Shyamnath Gollakota · Paul G. Allen School of Computer Science and Engineering, University of Washington
- <a id="paper-9bd1259e5c64a125"></a>**MobileRUA: An Agent Framework for Household Mobile Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14377)* · [Paper](https://arxiv.org/abs/2612.14377) · [Project](https://kaname-madoka18.github.io/mobilerua-page/) · [Code](https://github.com/kaname-madoka18/MobileRUA) · [Dataset](https://huggingface.co/datasets/MobileRUA/MobileRUA-Dataset)<br>
  Zetian Song et al. · Peking University; Tsinghua University; The University of Hong Kong; +3 institutions
- <a id="paper-d473da174492680f"></a>**MomentMem: Memorizing Key Moments for Robot Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26745)* · [Paper](https://arxiv.org/abs/2611.26745) · [Code](https://github.com/PKU-VaLuE-Lab/MomentMem)<br>
  Guangyu Zhao et al. · State Key Laboratory of General Artificial Intelligence, Peking University; Li Auto Inc.; Tsinghua University; +4 institutions
- <a id="paper-8e51b240245f0502"></a>**More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24280)* · [Paper](https://arxiv.org/abs/2612.24280) · [Code](https://github.com/EonHao/AgentEcho)<br>
  Enhao Huang et al. · The State Key Laboratory of Blockchain and Data Security, Zhejiang University; Nanyang Technological University; The Hong Kong Polytechnic University; +1 institutions
- <a id="paper-ddb9fd203ef86393"></a>**Multi-Agent Relay Thinking** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35219)* · [Paper](https://arxiv.org/abs/2610.35219) · [Code](https://github.com/67L1/MACR)<br>
  Xu Liu et al. · Zhejiang University; Nanyang Technological University; The University of Hong Kong
- <a id="paper-6a65b2d3e54f328d"></a>**Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39353)* · [Paper](https://arxiv.org/abs/2612.39353) · [Code](https://github.com/biuboomc/Multivac-RSI) · [Project](https://biuboomc.github.io/multivac-rsi-site/)<br>
  Guanxu Chen et al. · Shanghai Artificial Intelligence Laboratory; Shanghai Jiao Tong University; Fudan University
- <a id="paper-2c2ad15d80057ad3"></a>**NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06455)* · [Paper](https://arxiv.org/abs/2612.06455) · [Code](https://github.com/NatureSwarm/NatureSwarm)<br>
  Kunlun Zhu et al. · University of Illinois Urbana-Champaign; The University of Sydney; Google; +4 institutions
- <a id="paper-cb9825f1c7fe64fc"></a>**Neural Network Programming Across Architectures and Modalities** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46933)* · [Paper](https://arxiv.org/abs/2612.46933) · [Code](https://github.com/3800656636/neural-network-programming) · [Code](https://github.com/3800656636/NFunc) · [Project](https://3800656636.github.io/neural-network-programming/)<br>
  Mohan Liu · Harbin Institute of Technology
- <a id="paper-fb16b20d25ce57e6"></a>**NeuroAct: Advancing EEG Analysis and Decoding via Dual-Loop Autonomous Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25211)* · [Paper](https://arxiv.org/abs/2610.25211)<br>
  Wei Xiong et al. · Tongji University; Ant Group; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-2bd37fcca55740cb"></a>**No More Engine Support Required: Turning Any PyTorch Model into Fast LLM Inference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18018)* · [Paper](https://arxiv.org/abs/2612.18018)<br>
  Ting Sun et al. · Wizard Intelligence Learning Lab; Shanghai University of Finance and Economics; Peking University; +1 institutions
- <a id="paper-b6ada6dc4526cce0"></a>**NorthCUA Technical Report: Turbocharging Computer-Use Agents through Experience at Scale** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02102)* · [Paper](https://arxiv.org/abs/2611.02102) · [Code](https://github.com/beipo-ai/NorthCUA) · [HF Model](https://huggingface.co/beipo-ai/NorthCUA-Pro)<br>
  NorthCUA Team · Shanghai Qiji Zhifeng Co., Ltd.
- <a id="paper-8f7ea783cd7a4745"></a>**NovaHarness: Recursive Self-Improvement of Financial Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07186)* · [Paper](https://arxiv.org/abs/2612.07186) · [Code](https://github.com/NashnovaResearch/NovaHarness)<br>
  NashNova Research
- <a id="paper-835fb7d9c74ebf2d"></a>**NullSlot: Open-World Modular LLMs with Hot-Swappable Parametric Extensions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34879)* · [Paper](https://arxiv.org/abs/2612.34879)<br>
  Erenkai Zhu et al. · Shanghai Jiao Tong University; MemTensor (Shanghai) Technology Co., Ltd.
- <a id="paper-27464d9aec1dc235"></a>**NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41334)* · [Paper](https://arxiv.org/abs/2612.41334) · [Code](https://github.com/FreedomIntelligence/NumericBridge) · [Project](https://numericbridge.com/)<br>
  Xinyuan Xie et al. · Shenzhen Loop Area Institute; The Chinese University of Hong Kong, Shenzhen; Sun Yat-sen University; +4 institutions
- <a id="paper-b401e2f2acb005b6"></a>**OfficeTown: Generative Organizations for Evolving Agent Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23194)* · [Paper](https://arxiv.org/abs/2610.23194) · [Project](https://officeintelligence.github.io/)<br>
  Hongchen Wei et al. · Wuhan University; University of California, San Diego; South China University of Technology; +3 institutions
- <a id="paper-42c33aa80d5fcaf8"></a>**OMAR: Open-World Multi-Attribute Reasoning for Scene-Conditioned Shelf Organization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29761)* · [Paper](https://arxiv.org/abs/2610.29761)<br>
  Benedikt Kreis et al. · University of Bonn; Lamarr Institute for ML and AI; Technical University of Darmstadt
- <a id="paper-835bc414f597ec63"></a>**Omni-Agent: Harnessing Agents for Any Modality** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35524)* · [Paper](https://arxiv.org/abs/2612.35524) · [Code](https://github.com/Omni-Verses/Omni-Agent) · [Project](https://omni-verses.github.io/Omni-Agent) · [Dataset](https://huggingface.co/datasets/Omni-Verses/OmniSense-Bench)<br>
  Hao Fei et al. · University of Oxford; National University of Singapore
- <a id="paper-5c9c05441db10b15"></a>**Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09298)* · [Paper](https://arxiv.org/abs/2612.09298)<br>
  Yilin Yang, Weidong Shi, Chengming Zhang · University of Houston
- <a id="paper-b82b29ce97177d4d"></a>**OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01380)* · [Paper](https://arxiv.org/abs/2612.01380) · [Project](https://cau-vilab.github.io/OnQue/)<br>
  Jaeyoon Lee et al. · Chung-Ang University
- <a id="paper-3240cddb2aba66a5"></a>**Open-ended and auditable chemical discovery with AI agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13505)* · [Paper](https://arxiv.org/abs/2612.13505) · [Code](https://github.com/oxpig/SpecDeck)<br>
  Nicholas T. Runcie et al. · University of Oxford
- <a id="paper-f1d609418d145a67"></a>**OpenResearchFlow: Collecting Authentic Research Trajectories through Interactive Graph Annotation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30133)* · [Paper](https://arxiv.org/abs/2612.30133)<br>
  Ruochen Li, Yanning Zhu, Zhiyu Yang, Zhiyu Chen · The University of Texas at Dallas
- <a id="paper-ae989ddb519ce3e3"></a>**OpenSaC: A Python Library for Search as Code in Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25779)* · [Paper](https://arxiv.org/abs/2610.25779) · [Code](https://github.com/liuqi6777/OpenSaC)<br>
  Qi Liu et al. · Renmin University of China; National University of Singapore
- <a id="paper-18f922743caba570"></a>**OpenVLHarness: Real World Visual Agentic Tool-Use with Multimodal Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26860)* · [Paper](https://arxiv.org/abs/2610.26860) · [Project](https://openvlharness.github.io/) · [Code](https://github.com/uclanlp/OpenVLHarness) · [Dataset](https://huggingface.co/datasets/uclanlp/OpenVLHarness-Evaluation-Datasets) · [Project](https://openvlharness.github.io)<br>
  Yu Zhou et al. · University of California, Los Angeles; Apple
- <a id="paper-e7b1d34663a13626"></a>**Origin Attribution for Unsafe Behavior in Self-Evolving Multi-Agent Coding Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17488)* · [Paper](https://arxiv.org/abs/2610.17488) · [Code](https://anonymous.4open.science/r/origin-in-self-evovling-multi-agent-8818/README.md)<br>
  Hanyi Yu, Jiaming Cui · University of Southern California; Virginia Tech
- <a id="paper-0883d2ff28b187df"></a>**OwnPI: Your Own Principal Investigator** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06341)* · [Paper](https://arxiv.org/abs/2612.06341) · [Code](https://github.com/yzz673/OwnPI) · [Project](https://galaxy-dawn.github.io/neuroagent-website/?lang=en)<br>
  Zhizhang Yuan et al. · Zhejiang University
- <a id="paper-d762df67a1c93fa4"></a>**PaperFormalizer: Author-in-the-Loop Autoformalization of Research Papers in Lean** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31810)* · [Paper](https://arxiv.org/abs/2610.31810) · [Code](https://github.com/Jiyuan-Tan/PaperFormalizer) · [Project](https://paperformalizer.org)<br>
  Jiyuan Tan, Vasilis Syrgkanis, Jose Blanchet · Stanford University
- <a id="paper-7e44965ec26a7e36"></a>**ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10424)* · [Paper](https://arxiv.org/abs/2612.10424) · [Project](https://kd-tao.github.io/ParaOmniAgent/) · [Code](https://github.com/KD-TAO/ParaOmniAgent)<br>
  Keda Tao et al. · Zhejiang University; Westlake University; Alibaba Token Hub, Alibaba Group; +2 institutions
- <a id="paper-7b8d4e7e0eaf2f48"></a>**ParetoSaddler: Pareto-Guided Optimization of Agent Harnesses for Quality and Cost** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02079)* · [Paper](https://arxiv.org/abs/2611.02079)<br>
  Xingzhi Qian et al. · University College London; Pohang University of Science and Technology; Southern University of Science and Technology; +3 institutions
- <a id="paper-869ab27f77c154aa"></a>**PartAgent: Agentic 3D Part Segmentation via Expert Integration and Closed-Loop Refinement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32554)* · [Paper](https://arxiv.org/abs/2611.32554) · [Project](https://yangcaoai.github.io/PartAgent_ProjectPage/) · [Code](https://github.com/yangcaoai/PartAgent_Agent_for_3D_Part_Seg)<br>
  Yang Cao et al. · Hong Kong University of Science and Technology; Tencent; Hong Kong Polytechnic University; +1 institutions
- <a id="paper-555c20475d89d978"></a>**PathLoop: Self-Evolving Multi-Agent Reasoning for Evidence-Grounded Whole-Slide Image Analysis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19527)* · [Paper](https://arxiv.org/abs/2611.19527)<br>
  Jincheng Li et al. · University of Science and Technology of China; Shanghai Artificial Intelligence Laboratory; MIRACLE Lab; +12 institutions
- <a id="paper-d8585322a24478e1"></a>**Perdura: The Model Decides, the Runtime Keeps State** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05288)* · [Paper](https://arxiv.org/abs/2612.05288) · [Code](https://github.com/R0k1e/perdura-agent)<br>
  Haoyu Wang et al. · Nanyang Technological University; Nanjing University; University of Texas at Dallas; +2 institutions
- <a id="paper-804d1e7c2a6e892c"></a>**PhysHow: Grounding Procedural Knowledge into Physical Experience** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17324)* · [Paper](https://arxiv.org/abs/2612.17324) · [Project](https://physhow.github.io)<br>
  Jieneng Chen et al. · Stanford University; Johns Hopkins University; Massachusetts Institute of Technology
- <a id="paper-64ef7ba224c33f75"></a>**PhysLoop: Harnessing LLMs' Physics Awareness for Self-Improving Video Generation Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16748)* · [Paper](https://arxiv.org/abs/2611.16748) · [Project](https://chenyx24.github.io/PhysLoop-site/) · [Code](https://github.com/DAGroup-PKU/PhysLoop)<br>
  Yuxuan Chen et al. · Peking University; ByteDance Seed; University of California, Santa Barbara; +3 institutions
- <a id="paper-9e4ef8685feb6918"></a>**PLAMI: Efficient Robot Agents for Long-Horizon Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19034)* · [Paper](https://arxiv.org/abs/2612.19034) · [Project](https://www.di.ens.fr/willow/research/plami/)<br>
  Sara Pieri et al. · Inria, ´Ecole normale sup´erieure, CNRS, PSL Research University; Czech Institute of Informatics, Robotics and Cybernetics, Czech Technical University in Prague
- <a id="paper-77c023e189d3de02"></a>**PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45377)* · [Paper](https://arxiv.org/abs/2612.45377)<br>
  Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu · Michigan State University; Cisco; IBM Research
- <a id="paper-008a1d83b790e451"></a>**Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40754)* · [Paper](https://arxiv.org/abs/2612.40754) · [Code](https://github.com/SnehaDeshmukh28/probe-predict-plan)<br>
  Sneha Deshmukh · Datta Meghe College of Engineering
- <a id="paper-22f09108ee1eb2d1"></a>**Programmatic Multimodal Memory: Learning to Read Long Videos with Code** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41408)* · [Paper](https://arxiv.org/abs/2611.41408) · [Project](https://shadow-weave.github.io/PMM/) · [Code](https://github.com/Shadow-Weave/PMM)<br>
  Xuanming Shang et al. · Shanghai Jiao Tong University; Shadoweave; The Hong Kong University of Science and Technology (Guangzhou); +3 institutions
- <a id="paper-51a021485c3da8d8"></a>**ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14415)* · [Paper](https://arxiv.org/abs/2612.14415) · [Code](https://github.com/XingjianZhang-dev/ProofKV) · [HF Model](https://huggingface.co/XingjianZhangDev/ProofKV-scorer) · [Dataset](https://huggingface.co/datasets/XingjianZhangDev/ProofKV)<br>
  Xingjian Zhang · Carnegie Mellon University
- <a id="paper-2e8b9ecd1af1d838"></a>**ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36315)* · [Paper](https://arxiv.org/abs/2611.36315) · [Project](https://garfield-kh.github.io/ProxyVerse-15K/) · [Code](https://github.com/Garfield-kh/ProxyVerse-15K) · [Dataset](https://huggingface.co/datasets/kehong/ProxyVerse-15K-data) · [HF Model](https://huggingface.co/kehong/ProxyVerse-15K-weights)<br>
  Kehong Gong et al. · Huawei Technologies Co., Ltd; Huawei Noah Research Institute
- <a id="paper-842ad620ab89df74"></a>**Pro² Agent: Scientific Problem Probing for Autonomous AI R&D** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25357)* · [Paper](https://arxiv.org/abs/2611.25357)<br>
  Yixiong Chen et al. · Google; Johns Hopkins University
- <a id="paper-d7dec7580f4495fd"></a>**pyKMC: A modular framework for adaptive kinetic Monte Carlo** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36047)* · [Paper](https://arxiv.org/abs/2612.36047) · [Code](https://github.com/hugomoison/pyKMC) · [Project](https://hugomoison.github.io/pyKMC/1.0.0/)<br>
  Hugo Moison et al. · Département de physique, Institut Courtois et Regroupement québécois sur les matériaux de pointe, Université de Montréal, Montréal, Québec, Canada; Department of Mechanical and Materials Engineering, Queen’s University, Kingston, Ontario, Canada; University of Iceland, Reykjavík, Iceland; +2 institutions
- <a id="paper-19848385fe328fa5"></a>**PyRUA-DataFarm: LLM Agent as a Cost-Efficient Teleoperator for Real-Ready Robot Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05320)* · [Paper](https://arxiv.org/abs/2611.05320) · [Project](https://dagroup-pku.github.io/PyRUA-Lean/DataFarm) · [Code](https://github.com/DAGroup-PKU/PyRUA-Lean)<br>
  Kewei Zhang et al. · Peking University; NVIDIA
- <a id="paper-4dbda9c5708247a9"></a>**PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33144)* · [Paper](https://arxiv.org/abs/2611.33144) · [Project](https://vme0522.github.io/PyRUA-Dex/) · [Code](https://github.com/DAGroup-PKU/PyRUA-Lean/tree/dex)<br>
  Feixiang Ruan et al. · Peking University; National University of Singapore; NVIDIA; +2 institutions
- <a id="paper-0e580c33761cad53"></a>**QDA: Closed-Loop LLM Quantization Design with Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23388)* · [Paper](https://arxiv.org/abs/2611.23388)<br>
  Xingyang Li, Tianlang Zhao, Song Han, Ligeng Zhu · MIT; NVIDIA
- <a id="paper-42e1ad9df6598ecd"></a>**Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12957)* · [Paper](https://arxiv.org/abs/2612.12957)<br>
  Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk, Yiren Zhao · Imperial College London; Quettaflop AI
- <a id="paper-7a4e094a6751d352"></a>**QuASAR: Toward an LLM-Assisted Framework for Screening, Prototyping, and Assessing Quantum-Advantage Opportunities in Scientific Computing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27778)* · [Paper](https://arxiv.org/abs/2611.27778)<br>
  Mark L. Carroll, Jordan A. Caraballo-Vega, Brian P. Powell, John L. Schnase · NASA Goddard Space Flight Center; Adnet System, Inc.
- <a id="paper-28c227f879dcefa2"></a>**R3Trace: Inspectable Long-Context Reasoning with Evidence Attribution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18709)* · [Paper](https://arxiv.org/abs/2612.18709) · [Code](https://github.com/michaeltheologitis/r3trace) · [Code](https://github.com/michaeltheologitis/r3trace-evaluation)<br>
  Michael Theologitis et al. · University of Washington
- <a id="paper-1ad6e160560ae715"></a>**RankEvolve: A Reliable Multi-Agent Auto-Research Harness for Evolving Ranking Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39551)* · [Paper](https://arxiv.org/abs/2609.39551)<br>
  Zheng Chen, Linfeng Liu, Hong Li, Hong Yan · Meta
- <a id="paper-b32311fc0e446b70"></a>**REA: A Routed Embodied Agent Runtime for Asynchronous Brain-Cerebellum Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.42053)* · [Paper](https://arxiv.org/abs/2610.42053) · [Project](https://mikeeeeeeeeeeeeee.github.io/REA/)<br>
  Pengfei Zhou et al. · National University of Singapore, HPC-AI Lab; InfRec, Cardinal AI Lab; University of California, Berkeley; +3 institutions
- <a id="paper-0946e2aac8962d9e"></a>**Read Less, Solve More: Token-Efficient Sparse Reading of External Content for AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2608.22237)* · [Paper](https://arxiv.org/abs/2608.22237) · [Code](https://github.com/Zedong-Liu/SparseReading)<br>
  Zedong Liu et al. · University of Chinese Academy of Sciences, Beijing, China; Institute of Computing Technology, Chinese Academy of Sciences, Beijing, China; Songshan Lake Materials Laboratory, Dongguan, China
- <a id="paper-dbda209254a4d8a3"></a>**RedRSI-RL: Recursive Self-Improvement of Post-Training Infrastructure via Memory-Driven Evolving Workflows and Runtime Co-Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18215)* · [Paper](https://arxiv.org/abs/2612.18215) · [Code](https://github.com/redai-studio/RedRSI-RL)<br>
  RedRSI Team · RAI Studio
- <a id="paper-8f8419dc78c7a11c"></a>**RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18163)* · [Paper](https://arxiv.org/abs/2612.18163) · [Code](https://github.com/redai-studio/RedRSI-Serve)<br>
  RedRSI Team · RAI Studio
- <a id="paper-30a590425c6ba802"></a>**Reducing Batch Makespan for LLM Agent Workloads through Inference-Environment Coordination** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16661)* · [Paper](https://arxiv.org/abs/2611.16661)<br>
  Wei Feng et al. · Ling Team, Ant Group
- <a id="paper-f44dc0e8cb3009f1"></a>**ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11007)* · [Paper](https://arxiv.org/abs/2612.11007) · [Project](https://dagroup-pku.github.io/ReEmbody.github.io/)<br>
  Yichen Liu et al. · Peking University
- <a id="paper-827c7d2b468dcaf7"></a>**Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47935)* · [Paper](https://arxiv.org/abs/2612.47935)<br>
  Weifeng Lin et al. · MMLab, CUHK; Shanghai Jiao Tong University; Peking University; +1 institutions
- <a id="paper-d4244eed905302a2"></a>**RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.27612)* · [Paper](https://arxiv.org/abs/2609.27612)<br>
  Kailin Wang et al. · AI Lab, Country Garden Services Group; School of Mechanical Science and Engineering, Huazhong University of Science and Technology; Omni AI
- <a id="paper-37166cc7478bca78"></a>**RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24939)* · [Paper](https://arxiv.org/abs/2612.24939) · [Project](https://rehearsebot.github.io)<br>
  Jixin Yan et al. · Northwestern University
- <a id="paper2agent"></a>**Reimagining research papers as interactive and reliable AI agents** · *[Nature 2026](https://www.nature.com/articles/s41586-026-11044-y)* · [Paper](https://www.nature.com/articles/s41586-026-11044-y) · [Preprint](https://arxiv.org/abs/2509.06917) · [Code](https://github.com/jmiao24/Paper2Agent)<br>
  Jiacheng Miao et al. · Stanford University
- <a id="paper-c7edb9ce2da5a965"></a>**REINS: A Self-Evolving Agent Harness for Real-Time Trajectory Planning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10748)* · [Paper](https://arxiv.org/abs/2611.10748) · [Code](https://github.com/ZhihongCui/REINS)<br>
  Zhihong Cui et al. · University of Oslo; Aalborg University; The Hong Kong Polytechnic University; +2 institutions
- <a id="paper-3cbc36a35c99a87a"></a>**RELAY: Readout-Driven Early Stopping and Visual Relay for Multimodal Multi-Agent Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37149)* · [Paper](https://arxiv.org/abs/2611.37149)<br>
  Binjie Zhang et al. · Show Lab, National University of Singapore; Central South University; Nanjing University of Science and Technology
- <a id="paper-9545ce6d46d9d10c"></a>**Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30884)* · [Paper](https://arxiv.org/abs/2612.30884) · [Code](https://github.com/shibing624/train-jev) · [Project](https://shibing624.github.io/memhub/benchmarks/)<br>
  Ming Xu et al. · Tencent
- <a id="paper-050c659249a42ce5"></a>**RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34253)* · [Paper](https://arxiv.org/abs/2612.34253) · [Code](https://github.com/asmath472/RepeatMem)<br>
  Seonho An, Min-Soo Kim · KAIST
- <a id="paper-01f260f7c6552066"></a>**ReproBridge: Building Reproducibility into ML Research Artifacts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08452)* · [Paper](https://arxiv.org/abs/2611.08452) · [Project](https://wyyyb.github.io/reprobridge_website/)<br>
  Yubo Wang et al. · University of Waterloo; Google
- <a id="paper-8afe95731741531f"></a>**ResearchWorld: Evaluating and Improving AI Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09905)* · [Paper](https://arxiv.org/abs/2612.09905)<br>
  Jieke Wu, Balsam Alkouz, Basem Shihada · King Abdullah University of Science and Technology (KAUST)
- <a id="paper-97dbae4e261ecd70"></a>**ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32186)* · [Paper](https://arxiv.org/abs/2612.32186)<br>
  Mingfei Lu et al. · University of Technology Sydney; The Hong Kong University of Science and Technology (Guangzhou); The University of Western Australia; +1 institutions
- <a id="paper-6cbb1e95e7c8ab47"></a>**ReThink: Hierarchical Recurrent Thinking for Autonomous Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.50127)* · [Paper](https://arxiv.org/abs/2612.50127)<br>
  Ming Yu et al. · Shanghai AI Lab; Westlake Univer-
sity; Institute of Computing Technol-
ogy
- <a id="paper-5badeb7fa6dbe949"></a>**Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15230)* · [Paper](https://arxiv.org/abs/2612.15230)<br>
  Xikai Liu et al. · KlingAI Research
- <a id="paper-612d122323ff66e0"></a>**Rethinking Verification in Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34577)* · [Paper](https://arxiv.org/abs/2610.34577)<br>
  Zhengxin Zhang et al. · Cornell University; Alibaba Group
- <a id="paper-bafd1a3e2e5e22a9"></a>**RevGuard: Transactional, Version-Bound Contracts for LLM Document Editing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40161)* · [Paper](https://arxiv.org/abs/2611.40161)<br>
  Jinkun Chen, Xuemin Yu, Sijia Han, Vlado Keselj · Faculty of Computer Science, Dalhousie University; Meta
- <a id="paper-c97a20989ff958e4"></a>**RIDAR: Safeguarding Research Integrity in Autonomous Research Agents via Automated Detection and Runtime Intervention** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31372)* · [Paper](https://arxiv.org/abs/2610.31372) · [Code](https://github.com/THU-KEG/RIDAR)<br>
  Jiening Siow et al. · Department of Computer Science and Technology, Tsinghua University; School of Information, Renmin University of China; Zhipu AI
- <a id="paper-e839b2c23d29e7f5"></a>**RIVO: Lightweight Adaptive Rerouting for Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15910)* · [Paper](https://arxiv.org/abs/2610.15910)<br>
  Mingchen Li, Jiatan Huang, Hong Yu · University of Massachusetts, Amherst; University of Connecticut
- <a id="paper-36085d0b91c85fec"></a>**RMIT-ADM+S at TREC RAG 2026: Research Agents, Retriever Ablations, and Open-Weight Replication** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16425)* · [Paper](https://arxiv.org/abs/2611.16425) · [Code](https://github.com/rmit-ir/trec-rag-26) · [HF Model](https://huggingface.co/RMIT-ADMS/jina-v5-nano-trecrag26-agent-256d)<br>
  Oleg Zendel et al. · RMIT University; The University of Queensland
- <a id="robin"></a>**Robin: A multi-agent system for automating scientific discovery** · *[Nature 2026](https://www.nature.com/articles/s41586-026-10652-y)* · [Paper](https://arxiv.org/abs/2505.13400)<br>
  Ali Essam Ghareeb et al. · FutureHouse; University of Oxford
- <a id="paper-26d90efac0c84106"></a>**RoboHarness: A Simple Harness Outperforms VLA and World Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14018)* · [Paper](https://arxiv.org/abs/2610.14018) · [Code](https://github.com/BinceQu/RoboHarness) · [Project](https://bincequ.github.io/RoboHarness)<br>
  Bince Qu, Wei Chen, Bo Zhang · Zhejiang University
- <a id="paper-c397688c68ae69b3"></a>**RoleFlow: Self-Evolving Multi-Role Agentic Collaboration via Structural Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30429)* · [Paper](https://arxiv.org/abs/2610.30429)<br>
  Yi Ge et al. · University of Maryland, College Park; University of Pittsburgh; The University of Texas at Dallas
- <a id="paper-da0b864f0a61a686"></a>**RouteWeaver: Weaving Mode Selection and Execution into Unified LLM Routing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19705)* · [Paper](https://arxiv.org/abs/2610.19705) · [Code](https://github.com/LaughKing/RouteWeaver) · [Project](https://laughking.github.io/RouteWeaver/)<br>
  Xiaohan Wang et al. · Nanyang Technological University; Huazhong University of Science and Technology; University of Illinois Urbana-Champaign
- <a id="paper-dba6aa9aa22e5543"></a>**RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41368)* · [Paper](https://arxiv.org/abs/2612.41368)<br>
  Yingxin Li et al. · KlingAI Research
- <a id="paper-5946c006a4e58dd8"></a>**RSIGym: A Flexible Environment for Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.10310)* · [Paper](https://arxiv.org/abs/2610.10310) · [Code](https://github.com/evolvent-ai/RSIGym) · [Project](https://rsi-index.ai/)<br>
  Fanqing Meng et al. · Evolvent AI; National University of Singapore
- <a id="paper-f17d395d9610cd5a"></a>**RSIHub: A Composable Framework for Agent-Evolution Methods** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32253)* · [Paper](https://arxiv.org/abs/2610.32253) · [Code](https://github.com/simple-agent-lab/RSIHub) · [Project](https://simpleagentlab.com/rsihub/)<br>
  Zimu Wang et al. · University of California, Berkeley; University of Science and Technology of China; Douyin Group; +4 institutions
- <a id="paper-09c8b51fd5a44907"></a>**S-Agent 2.0: Spatial Reasoning with a General Coding Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28354)* · [Paper](https://arxiv.org/abs/2610.28354) · [Project](https://ropedia.github.io/S-Agent-2.0) · [Code](https://github.com/Ropedia/S-Agent-2.0)<br>
  Rui Gong et al. · Nanyang Technological University; University of Hong Kong; Ropedia
- <a id="paper-0d4a2734f210132f"></a>**SAFARI: Target-Adaptive Search over Functional Regions for Zero-Shot Object Navigation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18237)* · [Paper](https://arxiv.org/abs/2612.18237) · [Project](https://kaibooo.github.io/SAFARI/) · [Code](https://github.com/Kaibooo/SAFARI)<br>
  Kaibo Jin et al. · Fujian Key Laboratory of Urban Intelligent Sensing and Computing, Xiamen University; Key Laboratory of Multimedia Trusted Perception and Efficient Computing, Ministry of Education of China, Xiamen University; Sun Yat-sen University
- <a id="paper-351c15171009ca14"></a>**Safe Automated Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39815)* · [Paper](https://arxiv.org/abs/2612.39815) · [Code](https://github.com/ucl-dark/llm_debate)<br>
  Akbir Khan · University College London
- <a id="paper-f691d999be35409f"></a>**SafeJev: Toward Scalable Monitoring through Question-Conditioned Activation Monitoring** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37326)* · [Paper](https://arxiv.org/abs/2612.37326)<br>
  Hongjian Zhou et al. · University of Oxford; Stanford University; University College London; +1 institutions
- <a id="paper-860ec0082f12d4c9"></a>**Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02356)* · [Paper](https://arxiv.org/abs/2612.02356) · [Code](https://github.com/uni-medical/Sage-Med-Harness) · [Project](https://uni-medical.github.io/sage-med-harness-homepage)<br>
  Jiashi Lin et al. · Shanghai Artificial Intelligence Laboratory
- <a id="paper-e9506a45e50e21f1"></a>**Sage-Taiyi: A Metacognitive Architecture for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12762)* · [Paper](https://arxiv.org/abs/2611.12762) · [Project](https://alpha-innovator.github.io/Sage-Taiyi/)<br>
  Sage-Taiyi Team et al. · Shanghai Artificial Intelligence Laboratory
- <a id="paper-029806d18c63cad7"></a>**Same Simulation, Different Evidence: Where Retrieved Tool Output Costs LLM Agents Accuracy** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26836)* · [Paper](https://arxiv.org/abs/2610.26836) · [Code](https://github.com/grenadeComing/same-simulation-different-evidence) · [Dataset](https://huggingface.co/datasets/grenadeComing/same-simulation-different-evidence)<br>
  Ke Zhang et al. · University of California, Riverside; University of California, Irvine
- <a id="paper-01c0be5cf6efd908"></a>**SAVE-WAM: Speculative Action Verification with Environment Feedback for Asynchronous World-Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36361)* · [Paper](https://arxiv.org/abs/2611.36361)<br>
  Ruiqi Xie et al. · Tsinghua University; Striding AI
- <a id="paper-b16db32e289347ac"></a>**Scaling Discovery Requires Forgetting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20563)* · [Paper](https://arxiv.org/abs/2610.20563)<br>
  Shangyin Tan et al. · UC Berkeley; Stanford; Bespoke Labs
- <a id="paper-9d43cac93912cd86"></a>**Scaling Lean Theorem Proving for Real-World Code Verification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38174)* · [Paper](https://arxiv.org/abs/2610.38174)<br>
  Debargha Ganguly et al. · Amazon Web Services; Case Western Reserve University
- <a id="paper-d5625280e39759c9"></a>**ScientistCrew: A Multi-Agent Crew of AI Scientists That Writes, Checks, and Polishes Your Paper** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39546)* · [Paper](https://arxiv.org/abs/2611.39546) · [Code](https://github.com/ScientistCrew/scientistcrew)<br>
  Thanh-Huy Nguyen, Ulas Bagci · Northwestern University
- <a id="paper-63935573eb19c6fe"></a>**SciSchema.org: A Multidisciplinary Collection of Schemas for Structured Scientific Process Descriptions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2607.27955)* · [Paper](https://arxiv.org/abs/2607.27955) · [Project](https://scischema.org/) · [Code](https://github.com/sciknoworg/schema-miner) · [Dataset](https://zenodo.org/records/21254268)<br>
  Jennifer D’Souza et al. · TIB Leibniz Information Centre for Science and Technology; University of Brescia; University of Alicante; +15 institutions
- <a id="paper-2fa7bec5c62b92bc"></a>**Searching Ultra-Long Videos with Decision Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33368)* · [Paper](https://arxiv.org/abs/2611.33368) · [Code](https://github.com/CeeZh/DeLoVi) · [Dataset](https://huggingface.co/datasets/ceezh/DeLoVi)<br>
  Ce Zhang, Baiqi Li, Seongsu Ha, Gedas Bertasius · University of North Carolina at Chapel Hill
- <a id="paper-b89a0b291382dc22"></a>**Seer: Guiding Small Deep-Research Agents with Shared Decision Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26423)* · [Paper](https://arxiv.org/abs/2611.26423)<br>
  Yuhao Zhou et al. · Sichuan University; University of Illinois at Urbana-Champaign; Lenovo Group Limited
- <a id="paper-38f74d617740ea23"></a>**SEIS: Self-Evolving Inference Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04646)* · [Paper](https://arxiv.org/abs/2610.04646) · [Project](https://nehzux.github.io/SEIS/) · [Code](https://github.com/smth-fun/self-evolving-inference-system)<br>
  Zhen Xu et al. · University of Chicago
- <a id="paper-cddfffbd4469fecc"></a>**Selective Retrieval Routing for Multi-Violation Knowledge Graph Repair** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.07342)* · [Paper](https://arxiv.org/abs/2611.07342)<br>
  Tung-Wei Lin et al. · UC Berkeley; Colorado School of Mines; Lawrence Berkeley National Laboratory
- <a id="paper-8157589fd1743111"></a>**Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01681)* · [Paper](https://arxiv.org/abs/2612.01681) · [Code](https://github.com/XMUDeepLIT/Self-Context) · [Project](https://self-context.github.io/)<br>
  Ziheng Wang et al. · Xiamen University; Key Lab of Digital Protection and Intelligent Processing of Intangible Cultural Heritage of Fujian-Taiwan (XMU), Ministry of Culture and Tourism; Unisound; +3 institutions
- <a id="paper-5bf9c4b3b29d43a1"></a>**Self-evolving AI agents acquire and transfer experimental know-how** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.48797)* · [Paper](https://arxiv.org/abs/2612.48797)<br>
  Kailu Zhou et al. · Department of Electrical Engineering and Computer Science; University of Michigan
- <a id="paper-ffe3481ec3c253b2"></a>**Self-Managing Agent Teams Achieve Collective Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34628)* · [Paper](https://arxiv.org/abs/2612.34628)<br>
  Xinglang Zhang et al. · Huazhong University of Science and Technology; Microsoft Research Asia; Fudan University
- <a id="paper-644afb0b5cb55eed"></a>**SEPM: Self-Evolving Procedural Memory Grounded in Task Graphs for Multi-Agent Collaboration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14515)* · [Paper](https://arxiv.org/abs/2610.14515) · [Code](https://github.com/cookieApril/SEPM)<br>
  Yi Liu et al. · Beijing University of Posts and Telecommunications; China Telecom
- <a id="paper-c4403d761590c2bd"></a>**Session Master Kit: Running a Long-Lived Autonomous Loop** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39690)* · [Paper](https://arxiv.org/abs/2612.39690) · [Code](https://github.com/lsliwko/session-master-kit) · [Dataset](https://huggingface.co/datasets/lsliwko/session-master-kit-metrics)<br>
  Leszek Sliwko · Standard Chartered Bank
- <a id="paper-a7a631b6dc275f79"></a>**SHAKTI: Evidence-Grounded Conversational AI for Nutrition and Health** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29988)* · [Paper](https://arxiv.org/abs/2611.29988) · [Code](https://github.com/Chaitanya-Pallerla/shakti-rag-nutrition)<br>
  Chaitanya Pallerla, Dongyi Wang · University of Arkansas
- <a id="paper-e3855252f9b9eb86"></a>**Shared roots, national divides: Mapping the commercial data supply network for large language models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15301)* · [Paper](https://arxiv.org/abs/2612.15301)<br>
  Haolang Zhao, Yunbo Long, Alexandra Brintrup · Department of Engineering, University of Cambridge; The Alan Turing Institute
- <a id="paper-f7b1176f7e95208e"></a>**Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06137)* · [Paper](https://arxiv.org/abs/2612.06137)<br>
  Tiancheng Zhu et al. · The State Key Laboratory of Blockchain and Data Security, Zhejiang University, Hangzhou, China; Anhui SparkShield Intelligent Technology, Hefei, China; iFLYTEK, Hefei, China; +1 institutions
- <a id="paper-4bf7d4e5a2eaa10a"></a>**Skeptic: Grounding Failure Diagnosis for Robot Skill Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33560)* · [Paper](https://arxiv.org/abs/2611.33560) · [Code](https://github.com/lmsdss/Skeptic)<br>
  Wenfang Sun et al. · University of Amsterdam; South China Normal University
- <a id="paper-ebf9fabddc9f99f4"></a>**Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11154)* · [Paper](https://arxiv.org/abs/2612.11154) · [Code](https://github.com/VoyageWang/SAGE) · [HF Model](https://huggingface.co/yujl24/SAGE-4B) · [HF Model](https://huggingface.co/yujl24/SAGE-9B) · [Dataset](https://huggingface.co/datasets/yujl24/SAGE-SFT-8K)<br>
  Yuji Wang et al. · Shenzhen International Graduate School, Tsinghua University; ERNIE Team, Baidu
- <a id="paper-6f7d532dbe6ec00c"></a>**Skill-Venus: Towards Agent-Oriented Skill Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38132)* · [Paper](https://arxiv.org/abs/2611.38132) · [Code](https://github.com/inclusionAI/Skill-Venus) · [HF Model](https://huggingface.co/inclusionAI/Skill-Venus-Embedding-0.6B) · [Dataset](https://huggingface.co/datasets/inclusionAI/Skill-Venus-Data)<br>
  Venus Team · Ant Group
- <a id="paper-1f2ab6c74b1de2ba"></a>**SkinMind: Equipping Agentic RAG with Human-Inspired Graph Probing for Reliable Dermatology AI** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08935)* · [Paper](https://arxiv.org/abs/2611.08935)<br>
  Jing Hao et al. · Ant Group; The University of Hong Kong; Monash University; +3 institutions
- <a id="paper-e3c5bce0180303e4"></a>**Skip the Compressor: Coding Agents Fix More Issues When They Pick Whole Files** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21073)* · [Paper](https://arxiv.org/abs/2610.21073)<br>
  Xiaocong Yang et al. · University of Illinois Urbana-Champaign
- <a id="paper-e98c67b06dfa8907"></a>**Skydive Duo: Bridge, Don't Swallow -- Differentiable Latent Bridging for Drift-Free Multimodality and Full-Duplex Speech** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27098)* · [Paper](https://arxiv.org/abs/2612.27098) · [Project](https://skywalker-yqz.github.io/SkydiveDuo/) · [Code](https://github.com/Skywalker-yqz/SkydiveDuo) · [HF Model](https://huggingface.co/Skywalker0410/SkydiveDuo)<br>
  Qize Yu et al. · XPeng Inc.; Peking University; The University of Hong Kong; +4 institutions
- <a id="paper-6c5047350a90074a"></a>**SleuthVLM: Do We Really Need Audio-in-Video for Omni Video Understanding?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06083)* · [Paper](https://arxiv.org/abs/2611.06083) · [Project](https://wpr001.github.io/sleuthVLM/)<br>
  Peiran Wu et al. · University of Bristol; Ant Group; Tsinghua University
- <a id="paper-992596e09b6b6d15"></a>**SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03522)* · [Paper](https://arxiv.org/abs/2612.03522) · [Project](https://lexvvcy.github.io/SnapAct/)<br>
  Lufang Chiang et al. · National Taiwan University; NVIDIA
- <a id="paper-08630f3036a7227c"></a>**SOCR: Applying CPU and Cluster Scheduling Strategies to Recursive Self-Improvement Workflow** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30126)* · [Paper](https://arxiv.org/abs/2612.30126)<br>
  Yanyu Ren et al. · Tsinghua University; Zhongguancun Laboratory; Harnets AI
- <a id="paper-17d0bb9aaa5e2f73"></a>**Sol-H3: Recursive Self-Improvement for MiniMax-H3 Inference Acceleration on Sol-Engine across Cloud and Edge** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.35110)* · [Paper](https://arxiv.org/abs/2609.35110) · [Code](https://github.com/NVlabs/Sana/tree/sol-engine/models/minimax_h3) · [Project](https://nvlabs.github.io/Sana/Sol-Engine/Sol-H3/)<br>
  Yitong Li et al. · NVIDIA Research
- <a id="paper-7150a525eced2bd1"></a>**SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14607)* · [Paper](https://arxiv.org/abs/2612.14607) · [Code](https://github.com/SHAILAB-IPEC/SpatialRT) · [Project](https://spatialrt.com)<br>
  Xukun Qin et al. · Shanghai Artificial Intelligence Laboratory; Northwestern Polytechnical University
- <a id="paper-da48207bdce5b059"></a>**Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12517)* · [Paper](https://arxiv.org/abs/2612.12517) · [Code](https://github.com/adventists-ai/sophon-realtime) · [HF Model](https://huggingface.co/adventists-ai/Sophon-Realtime-v2-29B) · [HF Model](https://huggingface.co/adventists-ai/DuplexJev-27B)<br>
  Jie Jin et al. · Adventists AI; College of Computer Science and Technology, Zhejiang University; Future Design Lab, Zhejiang University; +2 institutions
- <a id="paper-2cb0221586ccd2ae"></a>**Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37610)* · [Paper](https://arxiv.org/abs/2612.37610) · [Project](https://geyi-fan.github.io/Talk2Switch/)<br>
  Geyi Fan et al. · Tsinghua Shenzhen International Graduate School, Tsinghua University
- <a id="paper-41ccf6a94b967d3e"></a>**SpecPilot: Autonomous Algorithm Discovery and Systems Optimization for Speculative Decoding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02501)* · [Paper](https://arxiv.org/abs/2611.02501) · [Project](https://stargazerx0.github.io/specpilot-project-page/) · [Code](https://github.com/StargazerX0/SpecPilot)<br>
  Kunjun Li et al. · University of California, Berkeley; Princeton University; Stanford University; +1 institutions
- <a id="paper-7cbe516dd8f1d6f6"></a>**SplatLab: Autonomous Scientific Discovery for 3DGS Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30468)* · [Paper](https://arxiv.org/abs/2610.30468) · [Code](https://github.com/seemandhar/SplatLab) · [Project](https://seemandharjain.com/splatlab/)<br>
  Seemandhar Jain, Manmohan Chandraker · University of California San Diego
- <a id="paper-d65b6965c0b149e6"></a>**State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40097)* · [Paper](https://arxiv.org/abs/2612.40097)<br>
  Yiheng Sun et al. · Shenzhen University
- <a id="paper-3f04751adc624bfa"></a>**Stateless Language Agents: Scaling Long-Horizon Automated Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.07625)* · [Paper](https://arxiv.org/abs/2610.07625) · [Project](https://github.com/Alex-q-z/stateless-language-agents)<br>
  Qizheng Zhang et al. · Stanford University; Carnegie Mellon University; University of Washington; +2 institutions
- <a id="paper-27e029b82de16a5b"></a>**StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34290)* · [Paper](https://arxiv.org/abs/2611.34290) · [Project](https://ghost233lism.github.io/StateWeaver-page/) · [Code](https://github.com/ghost233lism/StateWeaver)<br>
  Modi Jin et al. · Nankai University; Joy Future Academy, JD; ShanghaiTech University; +1 institutions
- <a id="paper-ef8dd675a4428711"></a>**StopLoss: Teaching Agents to Predict Failure and Stop Early** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25525)* · [Paper](https://arxiv.org/abs/2610.25525) · [Code](https://github.com/TIGER-AI-Lab/StopLoss) · [Dataset](https://huggingface.co/datasets/TIGER-Lab/StopLoss-Training-Data) · [HF Model](https://huggingface.co/TIGER-Lab/StopLoss-Qwen2.5-7B-Instruct) · [HF Model](https://huggingface.co/TIGER-Lab/StopLoss-Qwen3-8B) · [HF Model](https://huggingface.co/TIGER-Lab/StopLoss-Qwen2.5-Coder-7B-Instruct)<br>
  Jiarong Liang et al. · University of Waterloo
- <a id="paper-65df409d4e89a361"></a>**STRATA: Self-Maintaining Structured Experience Graphs for Self-Evolving Language Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19386)* · [Paper](https://arxiv.org/abs/2610.19386)<br>
  Guanhua Zhu et al. · New Jersey Institute of Technology; The Chinese University of Hong Kong, Shenzhen
- <a id="paper-7879d80f8ba77ad5"></a>**StreamVibe: Proactive Video Agents for Evolving User Intent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34662)* · [Paper](https://arxiv.org/abs/2610.34662) · [Project](https://stream-vibe.github.io/)<br>
  Chengzhi Liu et al. · Google; University of California, Santa Barbara; University of California, Santa Cruz; +4 institutions
- <a id="paper-3b02edb6dd0aac8c"></a>**SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29912)* · [Paper](https://arxiv.org/abs/2611.29912) · [Project](https://zju3dv.github.io/SuperNav-1.5/) · [Code](https://github.com/zju3dv/SuperNav)<br>
  Jiarui Guo et al. · Zhejiang University; BYD New Technology Research Institute; Shenzhen University
- <a id="paper-e4aca25b28aa89dd"></a>**SwarmEvolve: Latent Agent Swarms for Evolutionary Discovery and Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08483)* · [Paper](https://arxiv.org/abs/2611.08483)<br>
  Qile Jiang, George Em Karniadakis · DIVISION OF APPLIED MATHEMATICS, BROWN UNIVERSITY
- <a id="paper-9b9768d17185266f"></a>**SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44936)* · [Paper](https://arxiv.org/abs/2612.44936) · [Code](https://github.com/kagnlp/SWE-Xplorer) · [Project](https://mahirlabibdihan.github.io/SWE-Xplorer/)<br>
  Mahir Labib Dihan, Mohammed Eunus Ali, Md Rizwan Parvez · Bangladesh University of Engineering and Technology (BUET); Monash University; Qatar Computing Research Institute (QCRI)
- <a id="paper-16d3573e2524f8ca"></a>**System 1 agents: a method for local, reliable and fast agentic AI** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21053)* · [Paper](https://arxiv.org/abs/2611.21053) · [Code](https://github.com/eltzanis/SystemOneAgents)<br>
  Eleftherios Tzanis, Michail E. Klontzas · University of Crete; Karolinska Institute; University Hospital of Heraklion
- <a id="paper-9a1928b04ab3c14c"></a>**TabFM-Auto: Self-Evolving Pipelines for Tabular Foundation Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.37989)* · [Paper](https://arxiv.org/abs/2609.37989)<br>
  Deqing Fu et al. · Google Research; Google DeepMind; University of Southern California; +2 institutions
- <a id="paper-94d2abf0fb9eec2d"></a>**TCMScience: An Autonomous Scientist for Traditional Chinese Medicine** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24601)* · [Paper](https://arxiv.org/abs/2610.24601) · [Code](https://github.com/IMPF-AI-Institute/TCMScience)<br>
  Yanlan Kang et al. · Institute of Medical Philosophy & Future AI (IMPF-AI); Shanghai Medical College, Fudan University; Guangdong Provincial Key Laboratory of New Drug Screening and Guangdong–Hong Kong–Macao Joint Laboratory for New Drug Screening, School of Pharmaceutical Sciences, Southern Medical University; +4 institutions
- <a id="paper-21137627d4b88fb6"></a>**TeleChat to Xing4: Advancing Frontier Agentic Models on Domestic Chips and Frameworks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22115)* · [Paper](https://arxiv.org/abs/2611.22115) · [Code](https://github.com/XingChen-AGI/Xing4.0-29B-A4B) · [HF Model](https://huggingface.co/XingChen-AGI/Xing4.0-29B-A4B)<br>
  Baotian Hu et al. · Xingchen AGI Lab, China Telecom; Huawei; Harbin Institute of Technology (Shenzhen)
- <a id="paper-4cca51b1d2fa9e6f"></a>**The Agentic Scientist: Orchestrating Coding Agents for Automated Scientific (Co-)Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18933)* · [Paper](https://arxiv.org/abs/2610.18933) · [Code](https://github.com/SakanaAI/AI-Scientist-v3) · [Code](https://github.com/SakanaAI/AutoIllustrate) · [Project](https://pub.sakana.ai/agentic-scientist/) · [Model](https://github.com/RobertTLange/evosax/releases/tag/v.0.3.2)<br>
  Robert Tjarko Lange et al. · Sakana AI
- <a id="ai-scientist"></a>**The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery** · *[Nature 2026](https://www.nature.com/articles/s41586-026-10265-5)* · [Paper](https://arxiv.org/abs/2408.06292) · [Code](https://github.com/SakanaAI/AI-Scientist)<br>
  Chris Lu et al. · Sakana AI; University of Oxford; University of British Columbia; +2 institutions
- <a id="paper-6fcccc2e325af9de"></a>**The Autonomous Research Compiler for Physics-Verified Device Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08604)* · [Paper](https://arxiv.org/abs/2612.08604)<br>
  Rui Ding, Junhong Chen, Yuxin Chen · University of Chicago; Argonne National Laboratory
- <a id="paper-bfd452665da89e9e"></a>**The Last Mile to the Real World: Agent-Native Primitives as Reusable Building Blocks for Solving Real-World Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.07461)* · [Paper](https://arxiv.org/abs/2611.07461) · [Project](https://www.heelo.dev/)<br>
  Haibo Jin et al. · University of Illinois Urbana-Champaign; Georgia Institute of Technology; heelo.dev
- <a id="paper-3e1d6c58b4640b70"></a>**The Last Remote Sensing Model Built by Humans? Casting Any Earth Observation Task as Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18845)* · [Paper](https://arxiv.org/abs/2610.18845) · [Code](https://github.com/Yokoya-Lab-UTokyo/RSI4EO)<br>
  Sijie Zhao et al. · The University of Tokyo; RIKEN; Stanford University
- <a id="paper-786f894780b49500"></a>**Think Again: Self-challenging Interventions for Autonomous ML Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01040)* · [Paper](https://arxiv.org/abs/2612.01040)<br>
  Utshaho Gupta, Andrew Ma, Tanvir Bhathal · Independent Researchers; Stanford University
- <a id="paper-1958bc0f565bec53"></a>**Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46915)* · [Paper](https://arxiv.org/abs/2612.46915) · [Code](https://github.com/Frevor/think-long-read-once) · [Project](https://frevor.github.io/think-long-read-once/)<br>
  Jiwei Fang, Zhirui Fang, Xiu Li · Tsinghua University; Nanyang Technological University
- <a id="paper-017489cfad28fbfe"></a>**Thinking Fast, Anywhere: One System-1 for the Decision Points of Any Agent Workflow** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23751)* · [Paper](https://arxiv.org/abs/2611.23751) · [Project](https://middle-chunjie.github.io/AnyS1/)<br>
  Rui Li et al. · University of Science and Technology of China; Nanyang Technological University
- <a id="paper-6d2ef88ba70e7173"></a>**TideSand: Performance-Accurate Sandbox Multiplexing for LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31118)* · [Paper](https://arxiv.org/abs/2611.31118) · [Code](https://github.com/TideSand/tidelet)<br>
  Shulu Li et al. · University of California, Berkeley; Harbor Framework; Georgia Institute of Technology; +1 institutions
- <a id="paper-7eca4a2bc62f0ec7"></a>**Tools Need Not Speak in Text: Latent Context Compression for Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06500)* · [Paper](https://arxiv.org/abs/2611.06500) · [Code](https://github.com/THU-Agent/Coca-cola)<br>
  Yuetong Liu et al. · Tsinghua AI Agent Group; Tsinghua University
- <a id="paper-18533d0f6961fad9"></a>**ToolSmith: An Automatic Tool-Generation Framework for Multimodal Search Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31198)* · [Paper](https://arxiv.org/abs/2611.31198) · [Project](https://threesr.github.io/toolsmith/) · [Code](https://github.com/uclanlp/OpenVLHarness) · [Dataset](https://huggingface.co/datasets/uclanlp/ToolSmith-Datasets)<br>
  Rui Sun et al. · University of California, Los Angeles; AWS GenAI
- <a id="paper-8bd50ae4a7caaa00"></a>**Topological Coherence for Self-evolving Multi-agent Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.37953)* · [Paper](https://arxiv.org/abs/2609.37953)<br>
  Sen Zhao et al. · Chongqing University of Posts and Telecommunications; Towngas
- <a id="paper-bbbe977e8130d1ea"></a>**Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34778)* · [Paper](https://arxiv.org/abs/2611.34778) · [Code](https://github.com/google-research/x-as-policies) · [Project](https://google-research.github.io/x-as-policies/) · [Dataset](https://huggingface.co/datasets/yuxianglai117/x-as-policies)<br>
  Yuxiang Lai et al. · Google; Emory University; University of Southern California; +5 institutions
- <a id="paper-ba5c15734303893a"></a>**Toward Autonomous Semiconductor Device Research: AI-Driven Measurement, Modeling, and Analysis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26161)* · [Paper](https://arxiv.org/abs/2612.26161)<br>
  Liankai Zheng et al. · National Key Laboratory of Advanced Micro and Nano Manufacture Technology and School of Information Science and Electronic Engineering, Shanghai Jiao Tong University; Beijing Superstring Academy of Memory Technology
- <a id="paper-cf51c0c016fb22c9"></a>**Toward Self-Evolving Geospatial Algorithms: An LLM-Driven Framework with a Case Study on Spatial Regime Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11669)* · [Paper](https://arxiv.org/abs/2611.11669) · [Project](https://peng-luo.com/sega/) · [Code](https://github.com/pengtum/GASE)<br>
  Xiayin Lou, Peng Luo, Liqiu Meng · Technical University of Munich; University of Iowa; Massachusetts Institute of Technology
- <a id="paper-753f67f2ddb5e9a7"></a>**Toward the Era of Agentic Embodied Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.09124)* · [Paper](https://arxiv.org/abs/2611.09124) · [Code](https://github.com/AutoLab-SAI-SJTU/A2MEAS) · [Project](https://a2-meas.github.io/) · [HF Model](https://huggingface.co/shibohuang/policy-weights/tree/9d27ec2109a05aa3fe15c5678069ea3483be1a80)<br>
  AutoLab, School of Artificial Intelligence, Shanghai Jiao Tong University, Research Lab, Anyverse Dynamics · School of Artificial Intelligence, Shanghai Jiao Tong University; Anyverse Dynamics
- <a id="paper-3f262c3234ef34e5"></a>**Training at Long Context via an Adaptive-Size Refreshable Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10052)* · [Paper](https://arxiv.org/abs/2612.10052) · [Code](https://github.com/atom-llm/atom)<br>
  Farid Adilazuarda, Piotr Nawrot, Edoardo M. Ponti · University of Edinburgh; Imperial College London
- <a id="paper-89717aca3f9a9e1a"></a>**TransHarness: From Benchmark Overfitting to Transferable Harness Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33757)* · [Paper](https://arxiv.org/abs/2611.33757) · [Code](https://github.com/hustvl/TransHarness) · [Project](https://hustvl.github.io/TransHarness/) · [Dataset](https://huggingface.co/datasets/hustvl/TransHarness)<br>
  Tianze Xia et al. · Huazhong Uni-
versity of Science and Technology; Unicom Data Intelligence, China Unicom; Xiamen University; +1 institutions
- <a id="paper-cc917a5a4eacad03"></a>**TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34417)* · [Paper](https://arxiv.org/abs/2612.34417)<br>
  Jinfan Liu et al. · Shanghai Jiao Tong University; The Hong Kong University of Science and Technology (Guangzhou); Xiaomi Corporation; +1 institutions
- <a id="paper-c39b2edfd70e94d5"></a>**TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29210)* · [Paper](https://arxiv.org/abs/2612.29210) · [Project](https://jiaweiwang-ai.github.io/Triloupe)<br>
  Jiawei Wang et al. · National University of Singapore; Hunan University; Shenzhen University; +2 institutions
- <a id="paper-1858a2655b0e1621"></a>**Trust Mechanisms for Offline Generative AI at the Edge: A Connectivity-Regime Framework and an Empirical Study on a Raspberry Pi 5** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33732)* · [Paper](https://arxiv.org/abs/2610.33732)<br>
  Georgios Feretzakis, Alexandros Papaspyridis · securagen.ai
- <a id="paper-1aa3aeffbae9a474"></a>**Trust, but Countersign: Building the Laboratory Around Pathology Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37636)* · [Paper](https://arxiv.org/abs/2612.37636) · [Project](https://countersign-lab.silly-hake-1405.chatgpt.site/)<br>
  Wenhao Zhang et al. · University of Virginia; Merck
- <a id="paper-75419cdb72652d5c"></a>**Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22483)* · [Paper](https://arxiv.org/abs/2612.22483) · [Code](https://github.com/zhaolin-Sun-AI/Uni-MapX)<br>
  Zhaolin Sun et al. · Zhejiang University; UniX AI; Yale University
- <a id="paper-8898aab2ad812713"></a>**Validation-Gated ML Pipeline Synthesis with Expert-Grounded Self-Evolving Skills** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04180)* · [Paper](https://arxiv.org/abs/2611.04180)<br>
  Zixiao Zhao et al. · University of Auckland; Griffith University; Metasics; +3 institutions
- <a id="paper-a7a5a2b9feb69600"></a>**VerifiedLab: Harnessing Knowns for Unknowns** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37923)* · [Paper](https://arxiv.org/abs/2610.37923) · [Code](https://github.com/jiayijdong/VerifiedLab) · [Dataset](https://huggingface.co/datasets/jiayijdong/VerifiedLab)<br>
  Yu Yao et al. · Massachusetts Institute of Technology; University of California, Los Angeles; Texas A&M University
- <a id="paper-e4c16552f70c0e96"></a>**vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20556)* · [Paper](https://arxiv.org/abs/2612.20556)<br>
  Hengbin Zhang et al. · Institute of Parallel and Distributed Systems, Shanghai Jiao Tong University; Engineering Research Center for Domain-specific Operating Systems, Ministry of Education, China; Fields Lab, Huawei
- <a id="paper-8324cd60ab31faa0"></a>**VibeGame: Prompt-to-Game Development with AI-Native Engine and Self-Evolving Adversarial Agent Team** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33106)* · [Paper](https://arxiv.org/abs/2610.33106) · [Code](https://github.com/tettethu/VibeGame) · [Project](https://vibegame.tettet.org/)<br>
  Wenbo Hu et al. · PRLab, Nanjing University; S-Lab, Nanyang Technological University; Liblib.ai
- <a id="paper-f37c87605961b563"></a>**VideoBanana: Agentic Multi-Turn Conversational Video Editing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35928)* · [Paper](https://arxiv.org/abs/2611.35928) · [Project](https://jiayizhanga.github.io/VideoBanana/) · [Code](https://github.com/taco-group/VideoBanana) · [Dataset](https://huggingface.co/datasets/JiayiZhang14/ChatVE-Bench)<br>
  Jiayi Zhang et al. · The University of Texas at Austin; Texas A&M University; University of Illinois Urbana-Champaign; +2 institutions
- <a id="paper-0f5aefdeeb0a0bf5"></a>**VideoEvoHarness: Self Evolving Agent Harness from Unlabeled Videos for Video Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15389)* · [Paper](https://arxiv.org/abs/2610.15389) · [Code](https://github.com/Wei-Xin-Xu/VideoEvoHarness)<br>
  Weixin Xu et al. · Institute of Automation, Chinese Academy of Sciences; School of Advanced Interdisciplinary Sciences, University of Chinese Academy of Sciences; School of Computer Science and Communication Engineering, Jiangsu University of Science and Technology; +3 institutions
- <a id="paper-2f6ea18524574266"></a>**VideoJSON: A Minimal Harness Beats Purpose-Built Memory for Ultra-Long Video Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28167)* · [Paper](https://arxiv.org/abs/2611.28167) · [Code](https://github.com/weathon/videojson_release) · [Dataset](https://huggingface.co/datasets/weathon/videojson_release)<br>
  Wenqi Marshall Guo, Kuan-Hao Huang, Junda Chen, Hao Zhang · University of British Columbia; National Taichung University of Education; University of California, San Diego
- <a id="paper-ff4480943fc86462"></a>**VideoNexus: Video Perception Beyond the Reasoning Context** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21392)* · [Paper](https://arxiv.org/abs/2611.21392)<br>
  Yancheng Long et al. · The Chinese University of Hong Kong; KlingAI Research; The Hong Kong University of Science and Technology
- <a id="paper-288c58532d7ab2c1"></a>**VideoNPC: Agentic Navigation with Multimodal Memory and Predictive Control for Long-Video Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35465)* · [Paper](https://arxiv.org/abs/2611.35465)<br>
  Wei-Yao Wang et al. · Sony Group Corporation
- <a id="paper-77dc5e920cbc82c6"></a>**VideoPkg: Bringing Code-as-Action to Small Video Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06392)* · [Paper](https://arxiv.org/abs/2612.06392) · [Code](https://github.com/HKU-MMLab/VideoPkg) · [HF Model](https://huggingface.co/gogoduan/VideoPkg-2B)<br>
  Chengqi Duan et al. · University of Hong Kong; Tencent; Zhejiang University; +1 institutions
- <a id="paper-97ec9229fe5846e5"></a>**VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37268)* · [Paper](https://arxiv.org/abs/2611.37268) · [Project](https://atomrecur.github.io/VimRobo/) · [Code](https://github.com/AtomRecur/VimRobo) · [HF Model](https://huggingface.co/AtomRecur/VimRobo-9B) · [Dataset](https://huggingface.co/datasets/AtomRecur/RoboMemBench) · [Dataset](https://huggingface.co/datasets/AtomRecur/RoboMemExperience)<br>
  Qiuchen Wang et al. · Nanyang Technological University; ACE Robotics
- <a id="paper-e34289be07a8d724"></a>**VPEvolve: A Self-Evolving Virtual Process Engineer for Computational Lithography** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.32473)* · [Paper](https://arxiv.org/abs/2609.32473) · [Project](https://true-litianyi.github.io/VPEVOLVE/) · [Code](https://github.com/True-Litianyi/VPEVOLVE_code)<br>
  Tianyi Li et al. · ShanghaiTech University; ZeroShot Co., Ltd.; Shanghai Optoelectronics Science and Technology Innovation Center
- <a id="paper-9b9687931ba58dbd"></a>**Wactorz: Self-Writing LLM Agents That Discover, Repair, and Migrate at the Edge** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29619)* · [Paper](https://arxiv.org/abs/2611.29619) · [Code](https://github.com/waldiez/wactorz) · [Project](https://wactorz.waldiez.io/)<br>
  Panagiotis Kasnesis, Lazaros Toumanidis, Amalia Contiero, Christos Chatzigeorgiou · Waldiez PC; ThinGenious PC
- <a id="paper-416fa880cfacea9c"></a>**WeaveData: A Multimodal Data Analysis System with Self-Critiquing and Self-Evolving LLM Plans** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34764)* · [Paper](https://arxiv.org/abs/2609.34764)<br>
  Min Jia et al. · Northwest A&F University; East China Normal University; Renmin University of China; +1 institutions
- <a id="paper-0b73660e31921f56"></a>**WebAnything: From the Wild Web to Scalable Agent Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37786)* · [Paper](https://arxiv.org/abs/2610.37786) · [Code](https://github.com/china-qijizhifeng/Web-Anything) · [Project](https://china-qijizhifeng.github.io/Web-Anything/)<br>
  Tianci Xie et al. · Zhejiang University; Nanyang Technological University; Shanghai Qiji Zhifeng Co., Ltd
- <a id="paper-9a2c39817b5c8729"></a>**WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26861)* · [Paper](https://arxiv.org/abs/2612.26861) · [Code](https://github.com/AAIRE-Agents-AI-and-Retrieval/websearchactions) · [Dataset](https://huggingface.co/datasets/aaire/websearchactions)<br>
  Michael Dinzinger, Saber Zerhoudi, Michael Granitzer · University of Passau; Interdisciplinary Transformation University Austria (IT:U)
- <a id="paper-5763fac67f29da10"></a>**Weight-Space Programming as Compilation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46094)* · [Paper](https://arxiv.org/abs/2612.46094) · [Code](https://github.com/ahmedehabb/wsp-compiler)<br>
  Ahmed Bahloul · Technical University of Munich
- <a id="paper-afeca30b4165294b"></a>**WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous Execution Engines** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45090)* · [Paper](https://arxiv.org/abs/2612.45090) · [Code](https://github.com/isLinXu/WeTrain)<br>
  Xu Lin · Independent Researcher
- <a id="paper-8f34f3543ab3e50d"></a>**What Git Does Not Record: Provenance Legibility in Two AI-Assisted Research Repositories** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28655)* · [Paper](https://arxiv.org/abs/2610.28655) · [Code](https://github.com/ktwu01/git-provenance-auditor)<br>
  Koutian Wu, Zesen Huang, Hejia Geng · The University of Texas at Austin; University of California, Los Angeles; University of Oxford
- <a id="paper-81e562d86820e0f8"></a>**What It Is, Not What It Says: Securing Agentic Browsing Interactions with Web Semantics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22697)* · [Paper](https://arxiv.org/abs/2610.22697) · [Code](https://github.com/llm-platform-security/intact) · [Dataset](https://huggingface.co/datasets/umariqbal/web-agent-attack-benchmark)<br>
  Umar Iqbal · Washington University in St. Louis
- <a id="paper-eae088541333ec83"></a>**What Matters in sEMG-to-Pose Decoding? An empirical Study via a Human-governed Recursive Self-Improvement Harness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08903)* · [Paper](https://arxiv.org/abs/2612.08903)<br>
  Zhaorong Wang, Yifeng Zhang, Xiaoyu Liu, Yiyuan Han · Current Robotics
- <a id="paper-3096fa473b79c344"></a>**What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.23105)* · [Paper](https://arxiv.org/abs/2612.23105) · [Code](https://github.com/choiszt/context-for-vla) · [Project](https://choiszt.github.io/context-for-vla/)<br>
  Shuai Liu et al. · S-Lab, Nanyang Technological University; University of Washington; National University of Singapore
- <a id="paper-dbaaab4e0bd6cbe6"></a>**What Survives Preregistered Testing in Multi-Agent Handoffs?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04274)* · [Paper](https://arxiv.org/abs/2612.04274)<br>
  Xiaobo Chen, Genliang Zhu, Ziyuan Wang, Chu Wang · University of Massachusetts Amherst; Georgia Institute of Technology; Duke University; +2 institutions
- <a id="paper-7b60515d80d17b5c"></a>**When the Code Writes Itself: AI Agents Are Reshaping the Development of Complex Software in Quantum Chemistry** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15591)* · [Paper](https://arxiv.org/abs/2612.15591) · [Code](https://github.com/qcscine/vibemaquis)<br>
  Kalman Szenes, Markus Reiher · ETH Z¨urich
- <a id="paper-f4d56a2ce1060d81"></a>**Where Ribs Meet Walls: Junction Evidence for CAD Agents on Partially Scanned Thin-Walled Parts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40423)* · [Paper](https://arxiv.org/abs/2612.40423)<br>
  Shaocong Dong et al. · The Hong Kong University of Science and Technology; The Chinese University of Hong Kong; Inspur Smart City Technology Co. Ltd
- <a id="paper-0334fef1173355ab"></a>**Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10439)* · [Paper](https://arxiv.org/abs/2611.10439) · [Project](https://wangyz1999.github.io/who-remembers-what/)<br>
  Yunzhe Wang et al. · AWS Agentic AI; University of Southern California
- <a id="paper-ccd57f953daec195"></a>**Why Pay for Long Reasoning When Rewrite Do Trick? Causal Effects of Reasoning History Compaction on Future Generation and Agent Cost** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03852)* · [Paper](https://arxiv.org/abs/2611.03852) · [Code](https://github.com/DebelToni/ShortReasoning)<br>
  Anton Hristov · Technological School Electronic Systems
- <a id="paper-596ef01fc6d9a41c"></a>**WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09051)* · [Paper](https://arxiv.org/abs/2612.09051) · [Project](https://yilinliu77.github.io/WoodCrafter/)<br>
  Yilin Liu, Niladri Shekhar Dutt, Changjian Li, Niloy Mitra · University College London; University of Edinburgh; Adobe Research
- <a id="paper-392421a120813f71"></a>**WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38306)* · [Paper](https://arxiv.org/abs/2612.38306) · [Project](https://wuro-ai.github.io/WorldRUA/) · [Code](https://github.com/WURO-AI/WorldRUA)<br>
  Guangyang Wu et al. · Shanghai Jiao Tong University; National University of Singapore; National University of Defense Technology; +1 institutions
- <a id="paper-097e9580778f8999"></a>**Your Policy Is Secretly a Harness: The Decision Geometry of Agent Interfaces** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37255)* · [Paper](https://arxiv.org/abs/2610.37255) · [Code](https://github.com/2020-qqtcg/HRP)<br>
  Jian Mu, Ruibo Shen, Yao Shu · The Hong Kong University of Science and Technology (Guangzhou); The Hong Kong University of Science and Technology
- <a id="paper-ef09ae7b3870a9b3"></a>**YouRA: A Persistent-State Architecture for Evidence-Traceable Autonomous Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.01097)* · [Paper](https://arxiv.org/abs/2610.01097) · [Code](https://github.com/PrayPrey/Your-Research-Agent)<br>
  Yoonkyu Woo, Woojin Lee, Jin-xia Huang · Electronics and Telecommunications Research Institute; Department of Artificial Intelligence, University of Science and Technology
- <a id="paper-3201186d5da049da"></a>**ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36517)* · [Paper](https://arxiv.org/abs/2611.36517) · [Code](https://github.com/OpenMOSS/MOSS-ZETA) · [Project](https://openmoss.ai/MOSS-ZETA/) · [Dataset](https://huggingface.co/datasets/OpenMOSS-Team/GTAVI-preview)<br>
  Jiahao Lu et al. · Shanghai Innovation Institute; Fudan University; Suzhou University

### 2025

- <a id="agent-laboratory"></a>**Agent Laboratory: Using LLM Agents as Research Assistants** · *[Findings of EMNLP 2025](https://aclanthology.org/2025.findings-emnlp.320/)* · [Paper](https://arxiv.org/abs/2501.04227) · [Project](https://AgentLaboratory.github.io/) · [Code](https://github.com/SamuelSchmidgall/AgentLaboratory)<br>
  Samuel Schmidgall et al. · AMD; Johns Hopkins University; ETH Zurich
- <a id="r02"></a>**Agent Lightning: Train ANY AI Agents with Reinforcement Learning** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2508.03680)* · [Paper](https://arxiv.org/abs/2508.03680) · [Code](https://github.com/microsoft/agent-lightning)<br>
  Xufang Luo et al. · Microsoft Research
- <a id="agentrxiv"></a>**AgentRxiv: Towards Collaborative Autonomous Research** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2503.18102)* · [Paper](https://arxiv.org/abs/2503.18102) · [Project](https://AgentRxiv.github.io/) · [Code](https://github.com/SamuelSchmidgall/AgentLaboratory)<br>
  Samuel Schmidgall, Michael Moor · Johns Hopkins University; ETH Zurich
- <a id="ai-researcher"></a>**AI-Researcher: Autonomous Scientific Innovation** · *[NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/0d904d300a105809a2114d727851e759-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2505.18705) · [Code](https://github.com/HKUDS/AI-Researcher)<br>
  Jiabin Tang, Lianghao Xia, Zhonghang Li, Chao Huang · The University of Hong Kong
- <a id="a02"></a>**AlphaEvolve: A coding agent for scientific and algorithmic discovery** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2506.13131)* · [Paper](https://arxiv.org/abs/2506.13131) · [Blog](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) · [Results](https://github.com/google-deepmind/alphaevolve_results)<br>
  Alexander Novikov et al. · Google DeepMind
- <a id="biodiscoveryagent"></a>**BioDiscoveryAgent: An AI Agent for Designing Genetic Perturbation Experiments** · *[ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/4252dc94531833029000f85dc5fac792-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2405.17631) · [Code](https://github.com/snap-stanford/BioDiscoveryAgent)<br>
  Yusuf Roohani et al. · Stanford University; Arc Institute; Gladstone-UCSF Institute of Genomic Immunology; +1 institutions
- <a id="curie"></a>**Curie: Toward Rigorous and Automated Scientific Experimentation with AI Agents** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2502.16069)* · [Paper](https://arxiv.org/abs/2502.16069) · [Code](https://github.com/Just-Curieous/Curie)<br>
  Patrick Tser Jern Kon et al. · University of Michigan; Cisco Systems
- <a id="h06"></a>**Effective Harnesses for Long Running Agents** <sup>blog</sup> · [Code](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding) · [Blog](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)<br>
  Justin Young · Anthropic
- <a id="kosmos"></a>**Kosmos: An AI Scientist for Autonomous Discovery** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2511.02824)* · [Paper](https://arxiv.org/abs/2511.02824) · [Results](https://github.com/EdisonScientific/kosmos-figures)<br>
  Ludovico Mitchener et al. · Edison Scientific; University of Oxford
- <a id="d08"></a>**The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2504.08066)* · [Paper](https://arxiv.org/abs/2504.08066) · [Code](https://github.com/SakanaAI/AI-Scientist-v2)<br>
  Yutaro Yamada et al. · Sakana AI; University of British Columbia; Vector Institute; +2 institutions
- <a id="virtual-lab"></a>**The Virtual Lab of AI agents designs new SARS-CoV-2 nanobodies** · *[Nature 2025](https://www.nature.com/articles/s41586-025-09442-9)* · [Paper](https://www.nature.com/articles/s41586-025-09442-9) · [Code](https://github.com/zou-group/virtual_lab)<br>
  Kyle Swanson et al. · Stanford University; Chan Zuckerberg Biohub

### 2024

- <a id="chemcrow"></a>**Augmenting large language models with chemistry tools** · *[Nature Machine Intelligence 2024](https://www.nature.com/articles/s42256-024-00832-8)* · [Paper](https://arxiv.org/abs/2304.05376) · [Code](https://github.com/ur-whitelab/chemcrow-public) · [Runs](https://github.com/ur-whitelab/chemcrow-runs)<br>
  Andres M Bran et al. · EPFL; University of Rochester; IBM Research Europe

### 2023

- <a id="a-lab"></a>**An autonomous laboratory for the accelerated synthesis of inorganic materials** · *[Nature 2023](https://www.nature.com/articles/s41586-023-06734-w)* · [Paper](https://www.nature.com/articles/s41586-023-06734-w) · [Code (ARROWS)](https://github.com/njszym/ARROWS) · [Code (XRD)](https://github.com/njszym/XRD-AutoAnalyzer)<br>
  Nathan J. Szymanski et al. · University of California, Berkeley; Lawrence Berkeley National Laboratory; Google DeepMind
- <a id="coscientist"></a>**Autonomous chemical research with large language models** · *[Nature 2023](https://www.nature.com/articles/s41586-023-06792-0)* · [Paper](https://www.nature.com/articles/s41586-023-06792-0) · [Code](https://github.com/gomesgroup/coscientist)<br>
  Daniil A. Boiko, Robert MacKnight, Ben Kline, Gabe Gomes · Carnegie Mellon University; Emerald Cloud Lab

[↑ Contents](#contents)

<a id="open_ended"></a>

## 🌱 Open-Ended Discovery

*How can agents expand the scope of discovery?*

### 2026

- <a id="paper-0616026d004937f1"></a>**A recursive self-improvement framework for electron microscopy analysis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32325)* · [Paper](https://arxiv.org/abs/2611.32325)<br>
  Yaotian Yang et al. · Department of Chemical Engineering, Tsinghua University, Beijing 100084, China; Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China; Ordos Laboratory, Ordos, Inner Mongolia, 017000, China
- <a id="paper-655737c5db5ee3dd"></a>**ADAPT for Science: A Multi-Agent System for Self-Evolving Scientific Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30851)* · [Paper](https://arxiv.org/abs/2610.30851)<br>
  Zhaoran Feng et al. · National Laboratory of Solid State Microstructures, School of Physics and, Collaborative Innovation Center of Advanced Microstructures,, Nanjing University; Shanghai Innovation Institute; College of Computer Science and Artificial Intelligence,, Fudan University; +2 institutions
- <a id="paper-f351b48e981eb372"></a>**AdaRSI: On-Demand Recursive Self-Improvement for Embodied Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20474)* · [Paper](https://arxiv.org/abs/2610.20474)<br>
  Peidong Wang et al. · Northeastern University; AgiBot; University of Chinese Academy of Sciences
- <a id="paper-889151d4907f0912"></a>**AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40798)* · [Paper](https://arxiv.org/abs/2611.40798) · [Project](https://alaya-lab.github.io/AgentAssemble/) · [Code](https://github.com/AlayaLab/AgentAssemble)<br>
  Lian FU et al. · Alaya Lab; The University of Tokyo
- <a id="paper-5846836814870309"></a>**Aligning Autoresearch: Co-Improvement between Agents and Humans** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38882)* · [Paper](https://arxiv.org/abs/2610.38882) · [Dataset](https://huggingface.co/datasets/facebook/hackbench) · [Project](https://facebookresearch.github.io/RAM/blogs/hackbench/)<br>
  Tianjian Li et al. · FAIR at Meta; Johns Hopkins University; Carnegie Mellon University; +1 institutions
- <a id="paper-8d9b001c3713daea"></a>**ArtRL: Adaptively Rewriting Tasks Online for Agentic RL** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21970)* · [Paper](https://arxiv.org/abs/2612.21970) · [Code](https://github.com/facebookresearch/ArtRL) · [Project](https://artrl.ai/)<br>
  Yichuan Wang et al. · UC Berkeley; Meta Superintelligence Labs; Princeton University
- <a id="paper-4d1d5ffe27a6f188"></a>**Auto-Alpha: A Framework for Autonomous Factor Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25732)* · [Paper](https://arxiv.org/abs/2611.25732)<br>
  Hui Cai et al. · StepFun
- <a id="paper-ee533641ab5c7b8f"></a>**AutoEnvScaling: Automating the Data Flywheel with Terminal Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14163)* · [Paper](https://arxiv.org/abs/2610.14163) · [Project](https://auto-env-scaling.github.io/) · [Code](https://github.com/MSR-Orchard/AutoEnvScaling)<br>
  Simon Yu et al. · Northeastern University; Microsoft; Stanford University; +2 institutions
- <a id="paper-789ec16137d7b441"></a>**BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free Harness Internalization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24578)* · [Paper](https://arxiv.org/abs/2611.24578) · [Code](https://github.com/beita6969/BaseRSI) · [HF Model](https://huggingface.co/beita6969/BaseRSI-27B) · [Dataset](https://huggingface.co/datasets/beita6969/BaseRSI-Dataset)<br>
  Mingda Zhang et al. · The Chinese University of Hong Kong, Shenzhen, China; National University of Singapore, Singapore; Fudan University, China; +3 institutions
- <a id="paper-c8753503fff574e5"></a>**Beneath the Surface: What We Overlook When We Talk About Agent Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.07624)* · [Paper](https://arxiv.org/abs/2611.07624) · [Code](https://github.com/simple-agent-lab/RSIHub)<br>
  Xiaobo Wang et al. · University of Science and Technology of China; University of California, Berkeley; Simple Agent Lab; +2 institutions
- <a id="paper-7e91c533880cf961"></a>**Better at Tasks, Better at Self-Improvement? Controlling Collateral Regressions in Recursive Self-Improvement via Error Books** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16674)* · [Paper](https://arxiv.org/abs/2612.16674) · [Code](https://github.com/zampttt/rsi-recursion-audit)<br>
  Yizhuo Li et al. · Harbin Institute of Technology; Harbin Institute of Technology Beijing Research Institute; Tencent
- <a id="paper-2cb6a53ce99fa926"></a>**Beyond Consensus: Anchoring Self-Evolving Reasoning in Code Execution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40227)* · [Paper](https://arxiv.org/abs/2612.40227)<br>
  Qiyuan Chen et al. · Zhejiang University; Alibaba Group
- <a id="paper-322ef4f140b31c4c"></a>**Beyond Self-Consistency: Recursive Self-Improvement at Test Time** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30965)* · [Paper](https://arxiv.org/abs/2611.30965)<br>
  Jianyu Wu et al. · Shanghai Jiao Tong University; Shanghai Artificial Intelligence Laboratory; The Chinese University of Hong Kong; +3 institutions
- <a id="paper-ea698f4c8915da22"></a>**Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41292)* · [Paper](https://arxiv.org/abs/2612.41292)<br>
  Suyang Xi et al. · Department of Radiation and Cellular Oncology, The University of Chicago; School of Engineering and Applied Science, University of Pennsylvania; Department of Computer Science, Vanderbilt University; +2 institutions
- <a id="paper-0e0b59c299f9b99b"></a>**Build, Don't Play: Self-Improving LLM Research Agents Develop a Hearthstone Battlegrounds AI That Rivals Top Players** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33845)* · [Paper](https://arxiv.org/abs/2610.33845) · [Code](https://github.com/MCG-NJU/AutoTavern)<br>
  Changlian Ma, Limin Wang · Nanjing University; Shanghai AI Laboratory
- <a id="paper-9e8d98298562b9d4"></a>**Cadence: bounded two-tempo recursive self-improvement in language-model agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46053)* · [Paper](https://arxiv.org/abs/2612.46053) · [Code](https://github.com/woodywff/cadence)<br>
  Feifan Wang · School of Artificial Intelligence, Xiamen Institute of Technology
- <a id="paper-3373443c4fa2640a"></a>**CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21750)* · [Paper](https://arxiv.org/abs/2612.21750)<br>
  Zhijian Wei et al. · Ant Group; Shanghai Jiao Tong University
- <a id="paper-cab126ff1c2074aa"></a>**CoEvo-RSI: A Recursive Self-Improvement Framework for Long-Horizon Model--Harness Co-Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06756)* · [Paper](https://arxiv.org/abs/2612.06756)<br>
  Junde Wu et al. · University of Oxford; Technical University of Munich; Stanford University; +2 institutions
- <a id="paper-025c299892959576"></a>**CoEvo-RSI: When Harnesses Evolve, Which Models Should Follow?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25078)* · [Paper](https://arxiv.org/abs/2610.25078) · [Code](https://github.com/SuJQ0722/CoEvo-RSI) · [HF Model](https://huggingface.co/nullptr04/CoEvo-RSI-homebench)<br>
  Jiaqi Su et al. · National University of Singapore; Agency for Science, Technology and Research (A*STAR); SenseTime Group Inc.
- <a id="paper-03d49f780640e42d"></a>**CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18192)* · [Paper](https://arxiv.org/abs/2612.18192) · [Code](https://github.com/PKU-VaLuE-Lab/CoGrow) · [Project](https://pku-value-lab.github.io/CoGrow-homepage/)<br>
  Kaichen He et al. · School of Intelligence Science and Technology, State Key Laboratory of General AI, PKU; Beijing Institute for General Artificial Intelligence
- <a id="paper-3063513fb1da8114"></a>**CollabFlow: Recursive Self-Improvement of Agent Collaboration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38662)* · [Paper](https://arxiv.org/abs/2609.38662)<br>
  Xiao Huang et al. · Shanghai Jiao Tong University; The Chinese University of Hong Kong, Shenzhen; Fudan University; +1 institutions
- <a id="paper-517d5cd4b2c7811f"></a>**Colombo: A Frontier-to-Frontier Autoresearch System for Oracle-Based Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23080)* · [Paper](https://arxiv.org/abs/2611.23080)<br>
  Haihan Zhang et al. · Peking University
- <a id="paper-4e39463f1abc150d"></a>**Component-Aware Feedback for Self-Evolving Programs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38639)* · [Paper](https://arxiv.org/abs/2609.38639)<br>
  Ethan Lin, Jinming Nian, Yi Fang · Santa Clara University
- <a id="paper-3cd325284465c7a0"></a>**Constitutional Multi-Order Recursive Self-Improvement: Anytime-Valid Statistical Gating and Sandboxed Meta-Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11856)* · [Paper](https://arxiv.org/abs/2612.11856)<br>
  Geunbin Yu, Inho Choi · Classic Mate
- <a id="paper-02d6fb03b57f7775"></a>**CREST: Self-Evolving LLMs via Reference-Solution-Free Optimization Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47817)* · [Paper](https://arxiv.org/abs/2612.47817)<br>
  Kevin Phuong · Meta
- <a id="paper-33f8aff81891a42a"></a>**CUA-Master: Scaling Computer-use Agents through Open-World Recursive Improvements** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03126)* · [Paper](https://arxiv.org/abs/2611.03126) · [Project](https://xlyu0106.github.io/CUA-Master) · [Code](https://github.com/xlyu0106/CUA-Master) · [HF Model](https://huggingface.co/yxl66666/CUAMaster-27B)<br>
  Xinlei Yu et al. · MMLab, CUHK; THU; HKUST(GZ); +1 institutions
- <a id="a03"></a>**Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents** · *[ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/aa5f5e6eb6f613ec412f1d948dfa21a5-Abstract-Conference.html)* · [Paper](https://arxiv.org/html/2505.22954v1) · [Code](https://github.com/jennyzzt/dgm) · [Blog](https://sakana.ai/dgm/)<br>
  Jenny Zhang et al. · University of British Columbia; Vector Institute; Sakana AI; +1 institutions
- <a id="paper-b53f2f037fbc3af0"></a>**Data-Centric Recursive Self-Improvement for Navigation via Policy-Synchronized Language-Action Dual Bootstrapping** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15782)* · [Paper](https://arxiv.org/abs/2610.15782) · [Code](https://github.com/OpenGVLab/RSI-Nav)<br>
  Songze Li et al. · Fudan University; Shanghai AI Laboratory; Harbin Institute of Technology; +6 institutions
- <a id="discoveryrsi"></a>**DiscoveryRSI: Recursively Learning to Discover Valuable Hypotheses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23839)* · [Paper](https://arxiv.org/abs/2610.23839) · [Code](https://github.com/Gen-Verse/DiscoveryRSI) · [HF Model](https://huggingface.co/Gen-Verse/DiscoveryRSI-27B) · [HF Dataset](https://huggingface.co/datasets/Gen-Verse/DiscoveryRSI-Hypothesis-Task-Examples) · [HF Collection](https://huggingface.co/collections/Gen-Verse/discoveryrsi) · [Demo](https://foundry-arena.rsi-arena.workers.dev/arena)<br>
  Jianyuan Zhong et al. · PhAI Labs; The Chinese University of Hong Kong; University of Michigan; +13 institutions
- <a id="paper-2cda43911ecf2275"></a>**Do Better Answers Make Better Learners? Testing a Path to Recursive Self-Improvement in Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42271)* · [Paper](https://arxiv.org/abs/2612.42271) · [Code](https://github.com/relooking/RSI-A)<br>
  Lilian Xu, Bertrand Hassani · Quant AI Lab; Department of Computer Science, University College London; Centre d’Économie de la Sorbonne (CES), Maison des Sciences Économiques (MSE), Université Paris 1 Panthéon-Sorbonne; +1 institutions
- <a id="paper-d7d94e690de8db06"></a>**Do LLM Agents Still Need to Be Told How to Self-Improve?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23219)* · [Paper](https://arxiv.org/abs/2611.23219) · [Project](https://ssundaram21.github.io/self-org/)<br>
  Shobhita Sundaram, Cansu Sancaktar, Phillip Isola · MIT CSAIL; University of Tübingen
- <a id="paper-7f1896e8c90c3d01"></a>**DoAtlas-2: A Foundation for Self-Evolving Causal Biomedical Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.35107)* · [Paper](https://arxiv.org/abs/2609.35107) · [Project](https://imranrazzak.github.io/model-doatlas-2.html)<br>
  Yulong Li et al. · DoAtlas Team · MedOmni; MBZUAI
- <a id="paper-e10b8d841147a1b9"></a>**Drafting Agents, Not Just Tokens: Speculative Recursive Self-Improvement for Agentic Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.16491)* · [Paper](https://arxiv.org/abs/2610.16491) · [Code](https://github.com/SpecRSI-GPR/SpecRSI)<br>
  Xin Xu et al. · Tencent AMS; Xiaohongshu; University of Chinese Academy of Sciences; +3 institutions
- <a id="paper-ada06c3c748d2027"></a>**DriveRSI: Recursive Self-Improvement of World Action Models for End-to-end Autonomous Driving** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22613)* · [Paper](https://arxiv.org/abs/2612.22613) · [Project](https://driversi.github.io/)<br>
  Zhenjie Yang et al. · Fudan University; The University of Hong Kong; University of Science and Technology of China
- <a id="paper-566558a1ce42da4c"></a>**EAU: Environment-Agent-User Co-evolution for Training User-Centric Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.16523)* · [Paper](https://arxiv.org/abs/2610.16523) · [Code](https://github.com/StringNLPLAB/meta-agent)<br>
  Min Cai et al. · University of Alberta; National University of Singapore; Kuaishou Technology; +2 institutions
- <a id="paper-4f543aaf09b8e37b"></a>**ECG-RSI: Recursive Self-Improvement through Targeted Electrocardiogram Waveform Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.17718)* · [Paper](https://arxiv.org/abs/2610.17718) · [Project](https://pork-pay.github.io/ECG-RSI/) · [Project](https://github.com/pork-pay/ECG-RSI)<br>
  Xiaoliang Wang et al. · Zhejiang University; Ant Group; Shanghai Artificial Intelligence Laboratory; +1 institutions
- <a id="paper-e8fc9c3b91b43bb1"></a>**EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41901)* · [Paper](https://arxiv.org/abs/2611.41901) · [Code](https://github.com/microsoft/EnvOpt) · [Project](https://microsoft.github.io/EnvOpt/)<br>
  Zisu Huang et al. · Fudan University; Microsoft; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-156c40b2313a23f8"></a>**EnzymeRSI: A dual-loop recursive self-improvement system for enzyme design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06321)* · [Paper](https://arxiv.org/abs/2611.06321)<br>
  Genoria AI Team et al. · Genoria AI
- <a id="paper-5b50eb5a2bb27da5"></a>**EVA-RSI: Recursive Self-Improvement of Video Evaluators for Judging Temporal Quality** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23890)* · [Paper](https://arxiv.org/abs/2611.23890)<br>
  Yu Yuan et al. · Roblox; Purdue University; University of Texas at Austin
- <a id="paper-057e304446ea5a1c"></a>**EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02431)* · [Paper](https://arxiv.org/abs/2612.02431) · [Code](https://github.com/microsoft/EvalOpt) · [Project](https://microsoft.github.io/EvalOpt/)<br>
  Muzhao Tian et al. · Fudan University; University of Southern California; Xi’an Jiaotong University; +3 institutions
- <a id="paper-a9bc83230ad1b7e7"></a>**Evaluation-Free Recursive Self-Improvement for Coding Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21056)* · [Paper](https://arxiv.org/abs/2611.21056)<br>
  Zhe Ren et al. · School of Artificial Intelligence, Jilin University; King Abdullah University of Science and Technology (KAUST)
- <a id="paper-ef48cb890dde5a10"></a>**EvoAlloc: A Self-Evolving Resource Allocation Agent for Efficient Program Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.12086)* · [Paper](https://arxiv.org/abs/2610.12086)<br>
  Yanning Dai et al. · Center of Excellence for Generative AI, King Abdullah University of Science and Technology (KAUST), Thuwal, Saudi Arabia; Sakana AI, Tokyo, Japan
- <a id="paper-636608d9746bd1e3"></a>**EvoAudio: Recursive Self-Improvement for Audio Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.27389)* · [Paper](https://arxiv.org/abs/2609.27389) · [Project](https://jensenyx.github.io/EvoAudio.github.io/)<br>
  Yuxiang Wang et al. · The Chinese University of Hong Kong, Shenzhen; Tsinghua University; Tencent Hunyuan; +1 institutions
- <a id="paper-0aba36bac90f7773"></a>**Evolutionary Neuro-Fluid Morphogenesis: A Differentiable Agent-Based Framework for Open-Ended Behavioral Adaptation in Mass-Conserving Cellular Automata** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09488)* · [Paper](https://arxiv.org/abs/2612.09488) · [Code](https://github.com/Karthik0042/Neuro-Fluid-Morphogenesis)<br>
  Karthik R · Indian Institute of Technology Madras
- <a id="paper-d6749ecc14796b6e"></a>**Evolving Agent Interfaces** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28601)* · [Paper](https://arxiv.org/abs/2610.28601) · [Code](https://github.com/simular-ai/Agent-S)<br>
  Saaket Agashe et al. · University of California, Santa Barbara; Cornell University; Carnegie Mellon University; +1 institutions
- <a id="paper-cc8cdd0ee81ef8b9"></a>**Evolving with Open Worlds: Towards Recursive Self-Improvement for Future Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29784)* · [Paper](https://arxiv.org/abs/2610.29784) · [Project](https://github.com/RUCAIBox/DeepEvolve)<br>
  Zhipeng Chen et al. · Gaoling School of Artificial Intelligence, Renmin University of China; IQuest Research; Nanyang Technological University
- <a id="paper-0e48cb218e60bbc2"></a>**EvoServe: Evolving LLM Inference Serving Systems through Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.27311)* · [Paper](https://arxiv.org/abs/2612.27311)<br>
  Daili Hua et al. · Peking University; Kuaishou Technology
- <a id="paper-2d3763112aef5022"></a>**ExpEvolve: Structuring and Reusing Experience for Open-Ended Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29303)* · [Paper](https://arxiv.org/abs/2610.29303)<br>
  Yongqiang Chen et al. · MBZUAI; Carnegie Mellon University; TMLR Group, Hong Kong Baptist University; +2 institutions
- <a id="paper-f03f6c4a2d950efa"></a>**FinEvo: Recursive Self-Improvement for Long-Horizon Financial Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28239)* · [Paper](https://arxiv.org/abs/2611.28239) · [Code](https://github.com/pcj-sudo/FinEvo)<br>
  Chengjun Pan et al. · Peking University; Fudan University; Washington University
- <a id="paper-a2f88885392d2831"></a>**Gated Recursive Self-Improvement for Robot Policies: From Self-Practice to Program Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36868)* · [Paper](https://arxiv.org/abs/2611.36868)<br>
  Zeyu Wang et al. · University of California, Los Angeles; Zhejiang University; Georgia Institute of Technology; +10 institutions
- <a id="paper-4d751da36420117d"></a>**GEPA-Curator: Curated Learning for Self Improving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37651)* · [Paper](https://arxiv.org/abs/2610.37651)<br>
  Zack Yu et al. · UC Berkeley; ICSI; LBNL; +2 institutions
- <a id="paper-ab6178b23a2f3db4"></a>**Grounded Recursive Self-Improvement of Robot Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39595)* · [Paper](https://arxiv.org/abs/2611.39595)<br>
  Zhanjiang Yang, Xinan Xu · Shenzhen University; University of Science and Technology of China
- <a id="paper-d57ea0fb0cf5ef2f"></a>**GuideEvolve: Self-Evolving Agent Framework with Expert Guidance and 3Ts Mechanisms** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30017)* · [Paper](https://arxiv.org/abs/2610.30017)<br>
  Meihong Jia, Yasemin Timar, Jonathan Taws · Amazon; Amazon Web Services
- <a id="paper-7c54f1424d2cec7d"></a>**Gödel Forest: Balancing Search Depth and Breadth for Data-Centric Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36675)* · [Paper](https://arxiv.org/abs/2609.36675) · [Code](https://github.com/evolvent-ai/Godel-Forest) · [Project](https://rsibench.co/)<br>
  Ziqi Zhao et al. · Evolvent AI; The Hong Kong Polytechnic University; National University of Singapore; +1 institutions
- <a id="paper-b747adfb22b3ef8e"></a>**Habitats: A Framework for Open-Ended Evolution of Agent Objectives** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31160)* · [Paper](https://arxiv.org/abs/2611.31160)<br>
  Nicolas Bolouri, Gaya Mehenni, Daniel Toyama · Google DeepMind
- <a id="paper-1e1a4df33a08afde"></a>**HandRSI: Recursive Self-Improvement for Hand Pose Estimation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22164)* · [Paper](https://arxiv.org/abs/2611.22164) · [Code](https://github.com/GinKenneth/Hand_RSI) · [HF Model](https://huggingface.co/HandRSI/HandRSI)<br>
  Zhekai Wang et al. · LivSyn Robotics; South China University of Technology; University of Technology Sydney; +2 institutions
- <a id="paper-2870028c1b518506"></a>**HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26770)* · [Paper](https://arxiv.org/abs/2610.26770) · [Code](https://github.com/pzs19/HarnessPro)<br>
  Zhuoshi Pan et al. · Tsinghua University; Z.AI Co., Ltd.; Shanghai Jiao Tong University; +2 institutions
- <a id="paper-c811b3250e3e406a"></a>**Hearing the Crowd Before It Speaks: Open-Ended Social Response Generation from Videos** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33521)* · [Paper](https://arxiv.org/abs/2612.33521) · [Project](https://umass-embodied-agi.github.io/Kaleido/) · [Code](https://github.com/UMass-Embodied-AGI/Kaleido)<br>
  Ruiqi Yang et al. · University of Massachusetts at Amherst; Phillips Academy Andover; University of Pennsylvania
- <a id="h05"></a>**HELIX: Model-Harness Co-evolution for Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2608.13951)* · [Paper](https://arxiv.org/abs/2608.13951) · [Code](https://github.com/HKUDS/HELIX)<br>
  Tianyu Fan, Chao Huang · The University of Hong Kong
- <a id="paper-ca73ad6631f866e6"></a>**HERA: Harness-Environment Co-Evolution for Reliable Agentic Abstention** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.06563)* · [Paper](https://arxiv.org/abs/2610.06563) · [Project](https://hera-bench.github.io/) · [Code](https://github.com/lhannnn/HERA-Bench)<br>
  Han Luo et al. · University of Washington; University of Leeds; Carnegie Mellon University; +2 institutions
- <a id="paper-a297723d20b70cb4"></a>**Heterogeneous Agentic Coevolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.16078)* · [Paper](https://arxiv.org/abs/2610.16078) · [Project](https://wenqian-ye.github.io/hace/)<br>
  Wenqian Ye et al. · Meta AI; University of Virginia
- <a id="hyperagents"></a>**Hyperagents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2603.19461)* · [Paper](https://arxiv.org/abs/2603.19461) · [Code](https://github.com/facebookresearch/Hyperagents)<br>
  Jenny Zhang et al. · University of British Columbia; Vector Institute; University of Edinburgh; +4 institutions
- <a id="paper-f98cab7377705231"></a>**In a New Light: Recursive Goal Branching for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05089)* · [Paper](https://arxiv.org/abs/2612.05089)<br>
  Zijie Xing et al. · Dalian University of Technology; A*STAR
- <a id="paper-be6027ef734ec5cb"></a>**Intrinsic Goals for Autonomous Agents: Hierarchical Exploration Captures Future Volitional Action in Drosophila** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34638)* · [Paper](https://arxiv.org/abs/2610.34638) · [Project](https://neuroagents-lab.github.io/autonomous_drosophila/)<br>
  Declan Kutscher et al. · University of Maryland, College Park; Carnegie Mellon University
- <a id="paper-a721352a4172d790"></a>**Kernel Autoresearch for Open-Ended Model Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.10394)* · [Paper](https://arxiv.org/abs/2610.10394) · [Code](https://github.com/richardcsuwandi/kernaut) · [Project](https://richardcsuwandi.github.io/kernaut/)<br>
  Richard Cornelius Suwandi, Feng Yin, Kevin Murphy · CUHK-Shenzhen; University of British Columbia
- <a id="paper-03b179946dd0e551"></a>**Language Models Can Rewrite Their Own Weights** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21885)* · [Paper](https://arxiv.org/abs/2611.21885) · [Project](https://www.jiajunfan.com/projects/self-rewriting/)<br>
  Jiajun Fan et al. · UIUC; CMU; Rutgers; +3 institutions
- <a id="paper-02f41708e47efed6"></a>**Large Language Models Meet Bayesian Optimization: Towards Self-evolving Wireless Digital Twins** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31192)* · [Paper](https://arxiv.org/abs/2610.31192)<br>
  Yingzhuo Sun et al. · KTH Royal Institute of Technology; Data Machine Elite; ˙Izmir Institute of Technology
- <a id="paper-c7aa518651946ce4"></a>**Learning at and Beyond the Competence Boundary for On-Policy Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06757)* · [Paper](https://arxiv.org/abs/2612.06757) · [Project](https://elainezhao92.github.io/CASE/) · [Code](https://github.com/ElaineZhao92/CASE) · [HF Model](https://huggingface.co/ElaineZhao/CASE)<br>
  Yilei Zhao et al. · College of Computing and Data Science, Nanyang Technologi-
cal University; Alibaba Group
- <a id="paper-e1f4441552586a26"></a>**Learning Dynamics for Feedback-Aware Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30693)* · [Paper](https://arxiv.org/abs/2612.30693)<br>
  Xinrui Chen, Feihu Che, Ou Wu, Yi Du · Hangzhou Institute for Advanced Study, University of Chinese Academy of Sciences
- <a id="paper-af2b3fa77d334d13"></a>**Letting AI Formulate the Research Question: Autonomous Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39620)* · [Paper](https://arxiv.org/abs/2610.39620) · [Code](https://github.com/kofujimura/autonomous-research-agents)<br>
  Ko Fujimura · Otsuma Women’s University, Faculty of Social Information Studies
- <a id="paper-04a0077212e81d4b"></a>**Make Room for the Text: Self-Evolving Agentic Text-Scene Co-Design for Informative Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36434)* · [Paper](https://arxiv.org/abs/2612.36434) · [Project](https://zhenbangdu.github.io/ACT-project-page/)<br>
  Zhenbang Du et al. · Georgia Institute of Technology; Amazon
- <a id="paper-a01b73a4accaf20d"></a>**MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26806)* · [Paper](https://arxiv.org/abs/2611.26806) · [Project](https://real-lab-nu.github.io/MedicalRSI/) · [Code](https://github.com/REAL-Lab-NU/MedicalRSI) · [HF Model](https://huggingface.co/REAL-LAB-NU/MedicalRSI-MedAgentBench-Qwen3.5-9B)<br>
  Ziqing Wang, Hamid Palangi, Lili Zhao, Kaize Ding · Northwestern University; University of Washington
- <a id="paper-e9f27e351be4ca7e"></a>**MedRSI: Recursive Self-Improvement for Medical Agents via Clinically Aligned Self-Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.24838)* · [Paper](https://arxiv.org/abs/2609.24838) · [Code](https://github.com/ImprintLab/MedRSI)<br>
  Junde Wu et al. · University of Oxford; Stanford University
- <a id="paper-034319a912d1c23e"></a>**MedZERO: Self-Evolving Agents for Open-Ended Medical Reasoning Through Controlled Knowledge Accumulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.08327)* · [Paper](https://arxiv.org/abs/2610.08327) · [Code](https://github.com/IcecreamArtist/MedZERO)<br>
  Xilin Dang et al. · The Chinese University of Hong Kong; Zhongshan Hospital; Fudan University; +3 institutions
- <a id="paper-23880e3fa8eea86e"></a>**MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36706)* · [Paper](https://arxiv.org/abs/2611.36706) · [Project](https://litong-liu.github.io/MemRSI/)<br>
  Litong Liu et al. · Meta AI; Georgia Institute of Technology; University of Illinois Urbana-Champaign; +2 institutions
- <a id="paper-f7c644ed4388731b"></a>**Metacognitive Unison Self-Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38731)* · [Paper](https://arxiv.org/abs/2611.38731) · [Project](https://agentevolution-muse.github.io/)<br>
  Zongru Wu et al. · Shanghai Jiao Tong University; National University of Singapore; University of Oxford; +1 institutions
- <a id="paper-bc10433cad9d513d"></a>**MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21887)* · [Paper](https://arxiv.org/abs/2610.21887)<br>
  Vishal Bhutani, Prasang Gupta, Sumanth Chundru, Kevin Paul · PricewaterhouseCoopers (PwC)
- <a id="paper-4f9397b8a30b738b"></a>**Mitigating Overfitting in Recursive Self-Improvement via Information-Theoretic and Calibrated Semantic Verification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19209)* · [Paper](https://arxiv.org/abs/2612.19209)<br>
  Jinyuan Liu, Zhicheng Zhao · RightWay AI Research, RightWayAI, Inc.
- <a id="paper-b2a94d5b591e1379"></a>**MLLM-as-an-Annotator: Online Video Annotation for On-Policy Self Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40814)* · [Paper](https://arxiv.org/abs/2611.40814) · [Project](https://tom919654.github.io/MLLM_as_an_Annotator) · [Code](https://github.com/kaist-cvml/MLLM_as_an_Annotator) · [HF Model](https://huggingface.co/tom919/MLLM-as-an-Annotator-Qwen3-VL-4B)<br>
  Jiwook Kim, Jinwoo Lee, Byunghyun Jeon, Hyunjung Shim · KAIST AI; KyungHee University
- <a id="paper-6490689e32ab54ad"></a>**MORSE: Optimizing Streaming Memory Design via Open-World Auto-Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30011)* · [Paper](https://arxiv.org/abs/2611.30011) · [Project](https://zhangce01.github.io/morse/)<br>
  Ce Zhang et al. · CMU; Northwestern; UIUC; +1 institutions
- <a id="paper-3ff77a6468dd24d4"></a>**MUSEA: Towards Sample-Efficient Recursive Self-Improvement in Algorithm Synthesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32345)* · [Paper](https://arxiv.org/abs/2612.32345)<br>
  Rui Zhang et al. · DingTalk, Alibaba Group; City University of Hong Kong
- <a id="paper-247e7d2b3f47be07"></a>**NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25663)* · [Paper](https://arxiv.org/abs/2612.25663) · [Project](https://navrsi.github.io) · [Code](https://github.com/UCSB-AI/NavRSI)<br>
  Chengzhi Liu et al. · University of California, Santa Barbara; University of California, Santa Cruz; Emory University; +1 institutions
- <a id="paper-a017c395c25faef6"></a>**NavRSI: Recursive Harness Self-Improvement for Vision-and-Language Navigation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27499)* · [Paper](https://arxiv.org/abs/2611.27499) · [Project](https://daiguangzhao.github.io/NavRSI)<br>
  Guangzhao Dai et al. · School of Computing and Information Systems, Singapore Management University; School of Information, Renmin University of China; School of Data Science, Fudan University; +1 institutions
- <a id="paper-196c956b69f1a6ef"></a>**On-Policy Self-Training: Data-Free Self-Improvement in Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32770)* · [Paper](https://arxiv.org/abs/2610.32770)<br>
  Leon Sick et al. · Google; Ulm University
- <a id="paper-a9ee0b270865edd1"></a>**OrdersLab: Proactive and Self-Evolving LLM Agents for Long-Horizon Social Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32086)* · [Paper](https://arxiv.org/abs/2612.32086)<br>
  Xian Gao, Ying Zhang · School of Integrated Circuits (School of Information Science and Electronic Engineering), Shanghai Jiao Tong University; School of Media and Communication, Shanghai Jiao Tong University
- <a id="paper-685e075936202295"></a>**Organon : From Evolutionary Search to Recursive Self-Improving Agents for Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33046)* · [Paper](https://arxiv.org/abs/2610.33046) · [Code](https://github.com/cheikh025/Organon)<br>
  Cheikh Ahmed et al. · Huawei Technologies Canada; Huawei Technologies
- <a id="paper-39132b7d70fae70c"></a>**OVOK: A Recursive Self-Improving Agentic Framework for Video-Based Articulated Robot State Estimation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32185)* · [Paper](https://arxiv.org/abs/2611.32185) · [Code](https://github.com/dccc2025/ovok_official)<br>
  Cheng Dai et al. · AIR, Tsinghua University; Qiuzhen College, Tsinghua University
- <a id="paper-fc5a10f6f455d6ce"></a>**PhysEvolve: Verifier-grounded Self-evolution for Physical Reasoning with Executable Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34921)* · [Paper](https://arxiv.org/abs/2610.34921) · [Project](https://yelonhu.github.io/physevolve-page/) · [Code](https://github.com/yelonhu/PhysEvolve)<br>
  Jinyuan Hu et al. · MMLab, The Chinese University of Hong Kong
- <a id="paper-7d56d287e1da51d3"></a>**Physics-Guided Recursive Self-Improvement of Amortized Bayesian Inference Across Physics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27006)* · [Paper](https://arxiv.org/abs/2611.27006)<br>
  Bo Liang et al. · Center for Gravitational Wave Experiment, National Microgravity Laboratory, Institute of Mechanics, Chinese Academy of Sciences; Taiji Laboratory for Gravitational Wave Universe (Beijing/Hangzhou), University of Chinese Academy of Sciences; Tencent Hunyuan; +2 institutions
- <a id="paper-a19a593011ce4036"></a>**PixelProof: Visual Question Generation through Forward-Inverse Agreement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04657)* · [Paper](https://arxiv.org/abs/2612.04657) · [Project](https://loganbolton.github.io/PixelProof/)<br>
  Mohammad Reza Taesiri et al. · Auburn University; New York University; Victoria University of Wellington
- <a id="paper-8f6918f4033b0cfe"></a>**PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36378)* · [Paper](https://arxiv.org/abs/2611.36378) · [Project](https://fuxiangzhai.github.io/PlayCompass/) · [Code](https://github.com/fuxiangzhai/PlayCompass)<br>
  Fuxiang Zhai, Sixiang Chen, Tengjun Huang, Lei Zhu · The Hong Kong University of Science and Technology (Guangzhou); The Hong Kong University of Science and Technology
- <a id="paper-9c8b391555fa4aec"></a>**Playfulness as Feedback for Agentic Game Development** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33457)* · [Paper](https://arxiv.org/abs/2611.33457) · [Code](https://github.com/showlab/Play2Evolve) · [Project](https://showlab.github.io/Play2Evolve/)<br>
  Weijia Mao et al. · Show Lab, National University of Singapore; University of Science and Technology of China
- <a id="paper-517465f55295b2b8"></a>**Polyphony: Recursive Self-Improvement for Agent Red-Teaming** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44660)* · [Paper](https://arxiv.org/abs/2612.44660)<br>
  Tengyun Ma et al. · Harbin Institute of Technology, Shenzhen; Great Bay University; Peking University; +1 institutions
- <a id="paper-9d10dfb33ecac601"></a>**Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18043)* · [Paper](https://arxiv.org/abs/2612.18043) · [Project](https://repract.github.io/)<br>
  Zhiling Chen et al. · University of Connecticut; University of California, Irvine
- <a id="paper-d94a846ad662e4ea"></a>**Predict Before You Modify: Learning Improvement Dynamics for Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.13991)* · [Paper](https://arxiv.org/abs/2610.13991)<br>
  Zixuan Xie, Chang Xu, Yuhua Jiang, Li Zhao · University of Virginia; Microsoft Research; Tsinghua University
- <a id="paper-38ebc73222dbcda8"></a>**Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40408)* · [Paper](https://arxiv.org/abs/2611.40408) · [Project](https://namespace-eri.github.io/FrontierSD/) · [Code](https://github.com/namespace-ERI/FrontierSD) · [HF Model](https://huggingface.co/namespace-ERI/frontiersd-model) · [Dataset](https://huggingface.co/datasets/namespace-ERI/frontiersd-data)<br>
  Yuyang Hu et al. · Gaoling School of Artificial Intelligence, Renmin University of China; Bairong AI Inc.; Independent Researcher
- <a id="paper-8986b52e03245503"></a>**QD-Rec: Open-Ended Evolution of Recommendations via Quality-Diversity** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23470)* · [Paper](https://arxiv.org/abs/2610.23470) · [Code](https://github.com/SakanaAI/QD-Rec) · [Project](https://pub.sakana.ai/qd-rec/)<br>
  Takashi Ishida, Taro Makino, Issa Sugiura · Sakana AI
- <a id="paper-645d1404d83ffc87"></a>**R$^2$ Flow: Recursive Self-Improvement via Recursive Skill Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33867)* · [Paper](https://arxiv.org/abs/2609.33867) · [Code](https://github.com/beita6969/r2flow) · [Dataset](https://huggingface.co/datasets/beita6969/R2Flow-Dataset)<br>
  Mingda Zhang et al. · The Chinese University of Hong Kong, Shenzhen; Fudan University; University of Illinois at Urbana-Champaign; +2 institutions
- <a id="paper-e0e322c3332399a4"></a>**R$^2$Orch: Recursive Self-Improvement for Agent Orchestration via Self-Play within a Skill-Internalization Loop** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22740)* · [Paper](https://arxiv.org/abs/2610.22740) · [Code](https://github.com/beita6969/R2Orch)<br>
  Mingda Zhang et al. · The Chinese University of Hong Kong, Shenzhen; Fudan University; University of Illinois Urbana-Champaign; +2 institutions
- <a id="r-zero"></a>**R-Zero: Self-Evolving Reasoning LLM from Zero Data** · *[ICLR 2026](https://openreview.net/pdf?id=96apU6YzSO)* · [Paper](https://arxiv.org/abs/2508.05004) · [Code](https://github.com/Chengsong-Huang/R-Zero) · [Project](https://chengsong-huang.github.io/R-Zero.github.io/)<br>
  Chengsong Huang et al. · Tencent AI Seattle Lab; Washington University in St. Louis; University of Maryland, College Park; +1 institutions
- <a id="paper-11ba7727d4d15618"></a>**RECAST: Training-Based Recursive Self-Improvement in VideoLLM** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40290)* · [Paper](https://arxiv.org/abs/2611.40290) · [Project](https://whiteventral.github.io/RECAST/) · [Code](https://github.com/WhiteVentral/RECAST-code)<br>
  Weijie Zhu et al. · China Telecom Artificial Intelligence Technology (Beijing) Co., Ltd.; University of Chinese Academy of Sciences; Peking University; +1 institutions
- <a id="paper-d5174d4f7a0d6df2"></a>**RecurIR: Learning When and How to Revise Restoration Policies via Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18006)* · [Paper](https://arxiv.org/abs/2611.18006)<br>
  Hu Gao, Haoran Zhang, Yulong Chen, Lizhuang Ma · Shanghai Jiao Tong University; Harbin Institute of Technology
- <a id="paper-6aafaaa81a462f1f"></a>**Recursa: Toward Recursively Self-Improving Foundation Model Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04035)* · [Paper](https://arxiv.org/abs/2611.04035)<br>
  Erkang Zhu et al. · Alibaba Research
- <a id="paper-7b0296794600b2fd"></a>**Recursive Autonomous Science through Self-Improving Agent Harnessing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33746)* · [Paper](https://arxiv.org/abs/2612.33746) · [Code](https://github.com/Open-SSI/RAS) · [Project](https://ras.open-ssi.org/)<br>
  Yibo Wen et al. · Northwestern University; University of Michigan; UNC Chapel Hill
- <a id="paper-d6eef2f6c25e44ca"></a>**Recursive Self-Improvement for Long-Horizon Role-Playing Dialogue** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.07469)* · [Paper](https://arxiv.org/abs/2611.07469)<br>
  Y. L. Li, Y. H. Wu · Henan Chengxi Technology Co., Ltd.
- <a id="paper-f330de6f12df20ba"></a>**Recursive self-improvement of AI research agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.26457)* · [Paper](https://arxiv.org/abs/2609.26457) · [Project](https://www.weco.ai/blog/first-evidence-of-recursive-self-improvement)<br>
  Dhruv Srikanth et al. · Weco AI
- <a id="paper-2017be142f7eddde"></a>**Recursive Self-Improvement on a Budget: Scoring Code Edits Before They Run** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29121)* · [Paper](https://arxiv.org/abs/2610.29121)<br>
  Erfan Darzi, Sree Bhargavi Balija, Sheng He · Harvard University; Massachusetts Institute of Technology; UC San Diego
- <a id="paper-7f79a91ca4549965"></a>**Recursive Self-Improvement through Multi-Agent Self-Supervision** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.12176)* · [Paper](https://arxiv.org/abs/2610.12176) · [Code](https://github.com/SakanaAI/mass) · [Project](https://pub.sakana.ai/mass/)<br>
  Hyunin Lee et al. · UC Berkeley; Sakana AI
- <a id="paper-a3e1bb1cb1828c62"></a>**Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10994)* · [Paper](https://arxiv.org/abs/2612.10994)<br>
  Derek Li et al. · Huawei Noah’s Ark Lab; Department of Foundation Model, 2012 Labs
- <a id="paper-61276ee7d3ecba84"></a>**Recurva: Explicit Recursive Self-Improvement via Nested Loops** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29132)* · [Paper](https://arxiv.org/abs/2612.29132) · [Code](https://github.com/LARK-AI-Lab/Recurva)<br>
  Yilong Xu et al. · LARK, HKUST(GZ); Ant International; CityU; +5 institutions
- <a id="paper-0a1bcffe37562ede"></a>**Reelvolve: Recursively Self-Evolving Code-Video Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45391)* · [Paper](https://arxiv.org/abs/2612.45391) · [Project](https://reelvolve.github.io/)<br>
  Merrick Lei et al. · Online Video BU, Tencent
- <a id="paper-5b6c6e3b78000937"></a>**Reglos: A Self-Evolving Personal Memory Agent with Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06049)* · [Paper](https://arxiv.org/abs/2611.06049)<br>
  Sen Yang, Jiaduo Lin, Zehong Huang, Wen Liu · Reglos.ai
- <a id="paper-dfc771d2f376c834"></a>**ReSI: Recursive Safety Improvement toward Resistant and Resilient AI** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.12233)* · [Paper](https://arxiv.org/abs/2610.12233) · [Code](https://github.com/AI45Lab/ReSI) · [HF Model](https://huggingface.co/AI45Research/ReSI-Qwen3.6-27B) · [HF Model](https://huggingface.co/AI45Research/ReSI-Ministral-3-14B-Reasoning) · [HF Model](https://huggingface.co/AI45Research/ReSI-DeepSeek-V4-Flash) · [HF Model](https://huggingface.co/AI45Research/ReSI-Safin-1-35B-A3B)<br>
  Jingnan Zheng et al. · Shanghai AI Laboratory; National University of Singapore; Shanghai Jiao Tong University; +2 institutions
- <a id="paper-3b70b4be961ade0f"></a>**ReVision3D: Attribution-Guided Recursive Self-Improvement for 3D Medical Perception** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.32984)* · [Paper](https://arxiv.org/abs/2609.32984) · [Project](https://leeh43.github.io/ReVision3D/)<br>
  Ho Hin Lee et al. · Vanderbilt University; University of California, Santa Cruz; University of California, San Francisco; +2 institutions
- <a id="paper-5fddb3a75ca1bf0f"></a>**RoboArchitect: Automating the Design of Robotic Agents with Persistent Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.42141)* · [Paper](https://arxiv.org/abs/2610.42141) · [Project](https://roboarchitect-ai.github.io/) · [Code](https://github.com/roboarchitect-ai/RoboArchitect)<br>
  Shengguang Wu et al. · Stanford University
- <a id="paper-4c2fad959c80a815"></a>**RoboEvo^2: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34675)* · [Paper](https://arxiv.org/abs/2611.34675) · [Project](https://kaiknower.github.io/RoboEvo2/) · [Code](https://github.com/kaiknower/RoboEvo2)<br>
  Chenzhi Liu et al. · The University of Hong Kong; Zhejiang University; Southern University of Science and Technology; +2 institutions
- <a id="paper-a78bf587c937584f"></a>**RRSI: Regularized Recursive Self-Improvement of Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.24972)* · [Paper](https://arxiv.org/abs/2609.24972) · [Code](https://github.com/google-research/rrsi) · [Project](https://regularized-rsi.com/)<br>
  Peng Xia et al. · Google Cloud AI Research; UNC-Chapel Hill; Stanford University; +1 institutions
- <a id="paper-080a4d89dace5222"></a>**RSI-Env: An Open-Ended Environment for Recursive Self-Improvement of Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01736)* · [Paper](https://arxiv.org/abs/2611.01736)<br>
  Wanying Qu et al. · Fudan University; The Hong Kong University of Science and Technology; Georgia Institute of Technology; +3 institutions
- <a id="paper-0a8f2fad6cda449e"></a>**RSI-Opt: Recursive Self-Improvement Optimizer Agents For Model Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32026)* · [Paper](https://arxiv.org/abs/2610.32026)<br>
  Binghang Lu, Yige Sun, Guang Lin · Purdue University; Independent Researcher
- <a id="paper-93034516b473593c"></a>**RSIFlow: Adaptive Self-Improvement Workflows with an Evolving Meta-Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21791)* · [Paper](https://arxiv.org/abs/2610.21791) · [Code](https://github.com/1HUAN1/RSI-Flow)<br>
  Huan Zhang et al. · Beijing Advanced Innovation Center for Future Blockchain and Privacy Computing; Beihang University; Tsinghua University; +1 institutions
- <a id="paper-3c4b48d4f4217451"></a>**RSIGame: Autonomous Agentic Game Development with Recursive Self-improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39045)* · [Paper](https://arxiv.org/abs/2609.39045) · [Code](https://github.com/WenyiWU0111/RSIGame) · [Project](https://huggingface.co/spaces/RSIGame/rsigame-page) · [Dataset](https://huggingface.co/datasets/RSIGame/RSIGame-TableArtifacts)<br>
  Wenyi Wu et al. · University of California San Diego; ByteDance Inc.; Carnegie Mellon University
- <a id="paper-649cc9ecec2ec3d8"></a>**RSIV-Harness: A Recursive Self-Improvement Harness Framework for Open-Domain Conversational Text-to-Visualization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35316)* · [Paper](https://arxiv.org/abs/2610.35316)<br>
  Jiawei Lu et al. · The Hong Kong Polytechnic University; The Hong Kong University of Science and Technology
- <a id="paper-5617ba8d9f3b95d0"></a>**Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.24800)* · [Paper](https://arxiv.org/abs/2612.24800) · [Project](https://sage-evolve.github.io/) · [Code](https://github.com/InternLM/Sage-Evolve) · [HF Model](https://huggingface.co/internlm/Sage-Evolve-35B)<br>
  Sage-Evolve Team · Shanghai Artificial Intelligence Laboratory
- <a id="paper-26bdab7224d77ff2"></a>**SCOPE: Compiling Natural-Language Policies into Neurosymbolic Predicate Programs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31062)* · [Paper](https://arxiv.org/abs/2610.31062) · [Dataset](https://huggingface.co/datasets/Plurai/SCOPE)<br>
  Arnon Mazza, Elad Levi · Plurai
- <a id="paper-54910a6ae6785da1"></a>**Second-Order Problem Solving for Recursive Self-Improvement in Formal Verification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.05701)* · [Paper](https://arxiv.org/abs/2610.05701)<br>
  Yuxuan Jiang, Aditya Vempaty, Ashish Jagmohan · University of Maryland, Baltimore County; Emergence AI
- <a id="paper-589ac49b04a690ec"></a>**Selection Is Not Learning: Choosing Model Futures** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22029)* · [Paper](https://arxiv.org/abs/2610.22029)<br>
  Haoyi Yang, Kshitij Mishra, Nils Lukas, Salem Lahlou · Mohamed bin Zayed University of Artificial Intelligence
- <a id="paper-432d63616f53e0b2"></a>**Self-Evolving Agentic Workflows via Semantic Decomposition of Complex Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01840)* · [Paper](https://arxiv.org/abs/2611.01840) · [Code](https://github.com/Applied-Machine-Learning-Lab/NeurIPS2026_SeaFlow) · [Code](https://github.com/fzkuji-neo/OpenProgram)<br>
  Zichuan Fu et al. · City University of Hong Kong; Tencent Jarvis Lab
- <a id="self-hpo"></a>**Self-Evolving Coding Agents via Harness-Policy Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22791)* · [Paper](https://arxiv.org/abs/2610.22791) · [Code](https://github.com/MSR-Orchard/Self-HPO) · [HF Model (Self-HPO)](https://huggingface.co/self-hpo/Self-HPO-Qwen3.5-35B-A3B) · [HF Model (HPO)](https://huggingface.co/self-hpo/HPO-Qwen3.5-35B-A3B)<br>
  Zhepei Wei et al. · Microsoft Research; University of Virginia; Carnegie Mellon University
- <a id="paper-2511dda3bf837c9e"></a>**Self-Evolving Coding Rules for AI Coding Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.00650)* · [Paper](https://arxiv.org/abs/2610.00650)<br>
  Zhengyuan Jiang et al. · Duke University
- <a id="paper-c453f738aea7d5a3"></a>**Self-Evolving Harness on Multiple Tasks with the Agent as Its Own Optimizer** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38372)* · [Paper](https://arxiv.org/abs/2609.38372)<br>
  Qiankai Xu · Nanjing University
- <a id="paper-2f2697994fe0d1fe"></a>**Self-Evolving Visual Agent via Margin Reward** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.15084)* · [Paper](https://arxiv.org/abs/2610.15084) · [Code](https://github.com/YWenxi/marvo)<br>
  Wenxi Yang et al. · UCAS; Microsoft Research Asia; Beihang University
- <a id="paper-3287859587dafc32"></a>**SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20551)* · [Paper](https://arxiv.org/abs/2612.20551)<br>
  Yanfei Zhang et al. · Independent Researcher; International Digital Economy Academy (IDEA); Institute of Automation, Chinese Academy of Sciences; +4 institutions
- <a id="paper-792ae4cee70ec7f2"></a>**SimEX: Simulation-Integrated Robotics AutoResearch** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.38982)* · [Paper](https://arxiv.org/abs/2609.38982) · [Project](https://robo-simex.github.io/)<br>
  Jiaheng Hu et al. · Amazon FAR (Frontier AI & Robotics); The University of Texas at Austin; Carnegie Mellon University
- <a id="paper-9cd4a9cd56f8d9b1"></a>**Skill^{infty}: Recursive Self-Improvement for Agent Skill Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35434)* · [Paper](https://arxiv.org/abs/2610.35434) · [Code](https://github.com/taowangcheng/Skill-Infinity)<br>
  Wangcheng Tao, Zhanglu Yan, Han Wu, Weng-Fai Wong · National University of Singapore; City University of Hong Kong
- <a id="paper-952cfa066ee32e7c"></a>**Spatial-Zero: Self-Evolving Spatial Reasoning in Vision-Language Models from Zero Data** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30424)* · [Paper](https://arxiv.org/abs/2611.30424) · [Code](https://github.com/YutongLi2024/Spatial-Zero)<br>
  Yutong Li et al. · Institute of Trustworthy Embodied AI, Fudan University; National University of Singapore
- <a id="paper-94d55a13528d0436"></a>**SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05516)* · [Paper](https://arxiv.org/abs/2612.05516)<br>
  Wangcheng Tao, Zhanglu Yan, Kaiwen Tang, Weng-Fai Wong · National University of Singapore
- <a id="paper-0e903b4a04480853"></a>**StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06134)* · [Paper](https://arxiv.org/abs/2612.06134)<br>
  Jingyang Lu et al. · Google
- <a id="paper-c3f68342cb2602ba"></a>**State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12715)* · [Paper](https://arxiv.org/abs/2612.12715)<br>
  Barry Menglong Yao et al. · UC Davis; Independent Researcher
- <a id="paper-369cc26c171506b3"></a>**Structuring Robotic Harnesses Through Adversarial and Collaborative Play** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37676)* · [Paper](https://arxiv.org/abs/2611.37676) · [Project](https://rally-robot.github.io/)<br>
  Hanjun Yoo et al. · University of California, Berkeley; Simon Fraser University; Seoul National University
- <a id="swarmrsi"></a>**SwarmRSI: Recursive Self-Improvement through Evolving Scientific Agent Swarm** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.20431)* · [Paper](https://arxiv.org/abs/2610.20431)<br>
  Qianru Meng et al. · Huawei Technologies Co., Ltd.; Leiden University; University of Groningen
- <a id="paper-e50a78f70da33751"></a>**The Winner's Curse in Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35155)* · [Paper](https://arxiv.org/abs/2612.35155)<br>
  Erfan Darzi, Buse Demir · Harvard University; Massachusetts Institute of Technology
- <a id="paper-bb5599a8f4dfd40c"></a>**Towards Robust Prehensile Manipulation in Open-Ended Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.06376)* · [Paper](https://arxiv.org/abs/2610.06376)<br>
  Mathilde Kappel et al. · Sorbonne Universit´e; CNRS; Institut des Syst`emes Intelligents et de Robotique (ISIR)
- <a id="paper-b9213b3e3280d4bd"></a>**Trustworthy Recursive Self-Improvement with Statistical Guarantees** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10787)* · [Paper](https://arxiv.org/abs/2611.10787)<br>
  Zihe Gao, Zhengling Qi, Yifan Cui · Zhejiang University; George Washington University
- <a id="paper-85538c8155a29148"></a>**Try Before You Evolve: Ranking-Scored Trials for Recursive Self-Improvement of Recommender Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39352)* · [Paper](https://arxiv.org/abs/2610.39352)<br>
  Xu Huang, Jiawei Feng, Jiancan Wu · University of Science and Technology of China
- <a id="paper-d6f6e9c83772a5ac"></a>**Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33075)* · [Paper](https://arxiv.org/abs/2612.33075) · [Project](https://tasselszcx.github.io/RSI-Kernel/)<br>
  Chenxu Zhang et al. · Meituan LongCat Team; Imperial College London
- <a id="paper-aba0311925deaa28"></a>**USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03411)* · [Paper](https://arxiv.org/abs/2612.03411) · [Project](https://nvlabs.github.io/USDCraft/v2/) · [Code](https://github.com/NVlabs/USDCraft) · [Dataset](https://huggingface.co/datasets/nvidia/USDCraft-Daily-10K)<br>
  Chuanrui Zhang et al. · NVIDIA; NTU; PKU
- <a id="paper-516b29408e01f251"></a>**VenusOCR2.0: Towards Efficient and Effective Document Parsing** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32617)* · [Paper](https://arxiv.org/abs/2611.32617) · [Code](https://github.com/flow3rdown/VenusOCR) · [HF Model](https://huggingface.co/flow3rdown/VenusOCR)<br>
  Lei Li et al. · Tencent Inc.
- <a id="paper-ee825def7bc9147c"></a>**VERSE: Verified Self-Evolving Optimizer for Agent Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.02616)* · [Paper](https://arxiv.org/abs/2610.02616) · [Code](https://github.com/wzekai/VERSE)<br>
  Zekai Wang et al. · MIT; Amazon
- <a id="paper-029deec292a7ccda"></a>**Video-RSI: Recursive Self-Improvement of Video Understanding Agents via Harness Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.37950)* · [Paper](https://arxiv.org/abs/2609.37950) · [Code](https://github.com/bingjunluo/Video-RSI) · [Project](https://bingjunluo.github.io/Video-RSI/)<br>
  Bingjun Luo, Jialin Guo, Siqi Li · Tsinghua University; Harbin Engineering University
- <a id="paper-1e6847de2c470a1b"></a>**VideoHarness-SRSI: Structured Recursive Self-Improvement for Video Understanding Harness** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19424)* · [Paper](https://arxiv.org/abs/2610.19424) · [Project](https://zihaolinqz.github.io/VHarness-SRSI/)<br>
  Zihao Lin et al. · University of California, Davis; Duke University; University of Illinois at Urbana-Champaign; +3 institutions
- <a id="paper-44734d16a48892fe"></a>**VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38151)* · [Paper](https://arxiv.org/abs/2611.38151) · [Project](https://steller-chen.github.io/VideoRSI/) · [Code](https://github.com/Steller-Chen/VideoRSI-code) · [Model](https://www.modelscope.cn/models/cheng021/VideoRSI-Director-27B)<br>
  Cheng Chen et al. · Nanyang Technological University; Institute of Advanced Intelligence and Computing, A*STAR; Nanjing University of Information Science and Technology; +6 institutions
- <a id="paper-060f2b00f1606ca5"></a>**What makes a theorem interesting? Operationalizing interestingness for open-ended exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02905)* · [Paper](https://arxiv.org/abs/2611.02905)<br>
  Silv`ere Gangloff · University of Ostrava
- <a id="paper-8afedb8bc87bfd13"></a>**What Stops Recursive Self-Improvement in Robotics? Lessons from 123 Rounds of Agentic Skill Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.31760)* · [Paper](https://arxiv.org/abs/2609.31760)<br>
  Wang Jiaming · National University of Singapore
- <a id="paper-423e102750d04617"></a>**What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29446)* · [Paper](https://arxiv.org/abs/2612.29446) · [Project](https://mbzuai-oryx.github.io/Grounded-Self-Evolving-Curriculum/) · [Code](https://github.com/mbzuai-oryx/Grounded-Self-Evolving-Curriculum)<br>
  Ritesh Thawkar et al. · Mohamed bin Zayed University of Artificial Intelligence, UAE; Linköping University, Sweden; Aalto University, Finland
- <a id="paper-76e8130f572b6405"></a>**When Is Enough Enough in Self-Evolving LLM Systems?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04756)* · [Paper](https://arxiv.org/abs/2610.04756)<br>
  Enoch Yin, Bin Liu, Zhengling Qi · The George Washington University; Fudan University
- <a id="paper-0afb1b8c99fe5209"></a>**Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39816)* · [Paper](https://arxiv.org/abs/2611.39816)<br>
  Yida Yang, Ao Zhou, Wei He, Guang Chen · Physical Intelligence Lab, Tongji University; Shanghai Innovation Institute; Robotscale AI
- <a id="paper-7f29159e151567fe"></a>**Zero-Data On-Policy Self-Evolution of Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00577)* · [Paper](https://arxiv.org/abs/2612.00577) · [Code](https://github.com/GasolSun36/OPSE)<br>
  Jiashuo Sun et al. · University of Illinois Urbana-
Champaign; The Hong Kong University of Science and Tech-
nology; Washington University in St. Louis; +1 institutions

### 2025

- <a id="sica"></a>**A Self-Improving Coding Agent** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2504.15228)* · [Paper](https://arxiv.org/abs/2504.15228) · [Code](https://github.com/MaximeRobeyns/self_improving_coding_agent)<br>
  Maxime Robeyns, Martin Szummer, Laurence Aitchison · University of Bristol; iGent AI
- <a id="f10"></a>**Absolute Zero: Reinforced Self-play Reasoning with Zero Data** · *[NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9837dc00ff67d176373268ed48042d49-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2505.03335) · [Code](https://github.com/LeapLabTHU/Absolute-Zero-Reasoner) · [Project](https://andrewzh112.github.io/absolute-zero-reasoner/) · [HF Model](https://huggingface.co/andrewzh/Absolute_Zero_Reasoner-Coder-7b) · [HF Collection](https://huggingface.co/collections/andrewzh/absolute-zero-reasoner-68139b2bca82afb00bc69e5b)<br>
  Andrew Zhao et al. · Tsinghua University; Beijing Institute for General Artificial Intelligence; Penn State University
- <a id="h01"></a>**Automated Design of Agentic Systems** · *[ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/36b7acf6f6010652b3f2a433774a66fe-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2408.08435) · [Code](https://github.com/ShengranHu/ADAS)<br>
  Shengran Hu, Cong Lu, Jeff Clune · University of British Columbia; Vector Institute; CIFAR
- <a id="asal"></a>**Automating the Search for Artificial Life with Foundation Models** · *[Artificial Life 2025](https://direct.mit.edu/artl/article/31/3/368/132866/Automating-the-Search-for-Artificial-Life-With)* · [Paper](https://arxiv.org/abs/2412.17799) · [Code](https://github.com/SakanaAI/asal) · [Project](https://asal.sakana.ai/)<br>
  Akarsh Kumar et al. · Massachusetts Institute of Technology; Sakana AI; OpenAI; +1 institutions
- <a id="omni-epic"></a>**OMNI-EPIC: Open-endedness via Models of human Notions of Interestingness with Environments Programmed in Code** · *[ICLR 2025](https://openreview.net/forum?id=Y1XkzMJpPd)* · [Paper](https://arxiv.org/abs/2405.15568) · [Code](https://github.com/maxencefaldor/omni-epic) · [Project](https://www.jennyzhangzt.com/omni-epic)<br>
  Maxence Faldor, Jenny Zhang, Antoine Cully, Jeff Clune · Imperial College London; University of British Columbia; Vector Institute; +1 institutions

### 2024

- <a id="omni"></a>**OMNI: Open-endedness via Models of human Notions of Interestingness** · *[ICLR 2024](https://www.jennyzhangzt.com/omni/)* · [Paper](https://arxiv.org/abs/2306.01711) · [Project](https://www.jennyzhangzt.com/omni/) · [Code](https://github.com/jennyzzt/omni)<br>
  Jenny Zhang, Joel Lehman, Kenneth Stanley, Jeff Clune · University of British Columbia; Vector Institute; Stochastic Labs; +2 institutions

### 2023

- <a id="voyager"></a>**Voyager: An Open-Ended Embodied Agent with Large Language Models** · *[arXiv 2023 (preprint)](https://arxiv.org/abs/2305.16291)* · [Paper](https://arxiv.org/abs/2305.16291) · [Project](https://voyager.minedojo.org) · [Code](https://github.com/MineDojo/Voyager)<br>
  Guanzhi Wang et al. · NVIDIA; California Institute of Technology; The University of Texas at Austin; +2 institutions

### 2020

- <a id="f07"></a>**Enhanced POET: Open-Ended Reinforcement Learning through Unbounded Invention of Learning Challenges and their Solutions** · *[ICML 2020](https://proceedings.mlr.press/v119/wang20l.html)* · [Paper](https://arxiv.org/abs/2003.08536) · [Code](https://github.com/uber-research/poet)<br>
  Rui Wang et al. · Uber AI Labs; OpenAI

[↑ Contents](#contents)

<a id="benchmarks"></a>

## 📊 Discovery Evaluation

*How can we measure progress in discovery?*

For environment types, physical experiment access, and training interfaces, see the [benchmark guide](docs/benchmarks.md).

### 2026

- <a id="paper-960cfddd75b9ab2e"></a>**"PRISM" Is Not All You Need: Cross-Topic Name Collisions and Scientific Paper Retrieval** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01362)* · [Paper](https://arxiv.org/abs/2611.01362)<br>
  Jingjie Ning, Xueqi Li, Yibo Kong · School of Computer Science, Carnegie Mellon University
- <a id="paper-e579bce61b81403a"></a>**3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41291)* · [Paper](https://arxiv.org/abs/2612.41291) · [Project](https://3dgameagentbench.github.io/) · [Project](https://suyoumo.github.io/3DGameAgentBench_Guess_Arena_latest_publish/#/)<br>
  Yuanhang Xiao et al. · The Chinese University of Hong Kong; Yale University; Nanjing University; +36 institutions
- <a id="paper-4388e48626232062"></a>**A Benchmark Protocol and Fairness Analysis Towards Open-Set EEG Seizure Type Classification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27783)* · [Paper](https://arxiv.org/abs/2611.27783) · [Code](https://github.com/Targolb/openset-seizure-tusz)<br>
  Targol Bakhtiarvand, Terrance E. Boult, Jugal Kalita, Adham Atyabi · University of Colorado Colorado Springs
- <a id="paper-9b4dbd6fab25201a"></a>**A Synthetic Benchmark for Target-Centric Causal Discovery in Industrial Processes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17556)* · [Paper](https://arxiv.org/abs/2611.17556) · [Code](https://github.com/angeloziletti/svelaro-industrial-causal-generator)<br>
  Angelo Ziletti · Svelaro GmbH
- <a id="paper-52512fb97244700e"></a>**AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38800)* · [Paper](https://arxiv.org/abs/2611.38800) · [Project](https://bench.cardinal-agi.com/aaaworld/) · [Code](https://github.com/InfRec-Cardinal/AAAWorld) · [Dataset](https://huggingface.co/datasets/Lance1573/AAAWorld-Open-Set) · [HF Model](https://huggingface.co/Lance1573/AAAWorld-GRA-35B-A3B)<br>
  Pengfei Zhou et al. · InfRec, Cardinal AI Lab; National University of Singapore; University of California, Berkeley; +20 institutions
- <a id="paper-48b9d5086b241c86"></a>**ABF-Bench: A Verifiable Benchmark for Agentic Blockchain Forensics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23656)* · [Paper](https://arxiv.org/abs/2610.23656)<br>
  Xiaohang Yu, Hejia Geng, William Knottenbelt · Imperial College London; University of Oxford
- <a id="paper-39ab9d52d5376003"></a>**Accelerate Bench: Evaluating Agents for Application-Level Program Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20882)* · [Paper](https://arxiv.org/abs/2611.20882) · [Project](https://acceleratebench.com/)<br>
  Bowen Liu et al. · Tencent Hy Team; The Hong Kong University of Science and Technology; The Hong Kong University of Science and Technology (Guangzhou); +2 institutions
- <a id="acdb"></a>**Active Causal Discovery Benchmark: Evaluating LLM Agents Under Budgeted Interventions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.31675)* · [Paper](https://arxiv.org/abs/2609.31675)<br>
  Sagar Deb, Devam Shah, Ashwanth Krishnan · QpiAI
- <a id="paper-ee2ff832ad1772a4"></a>**AdaExploreBench: Benchmarking LLM Agents for Proactive Exploration and Test-time Adaptation in Evolving Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25950)* · [Paper](https://arxiv.org/abs/2610.25950) · [Code](https://github.com/HKUST-KnowComp/AdaExploreBench) · [Dataset](https://huggingface.co/datasets/Roryaccout/AdaExploreBench) · [Project](https://hkust-knowcomp.github.io/AdaExploreBench/)<br>
  Rui Wang et al. · HKUST; HKUST(GZ); HKUST-UGAIL; +3 institutions
- <a id="paper-0451506cb14144d4"></a>**AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06945)* · [Paper](https://arxiv.org/abs/2612.06945) · [Project](https://zou-group.github.io/agentmixerbench)<br>
  Jasper Burns et al. · Stanford University
- <a id="paper-9fbe7130605b3a7c"></a>**AgentProofBench: Benchmarking Reusable Verifiers for Web Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34634)* · [Paper](https://arxiv.org/abs/2610.34634) · [Project](https://ethanning.github.io/AgentProofBench/) · [Code](https://github.com/EthanNing/AgentProofBench)<br>
  Jingjie Ning, Xueqi Li, Yi Lu, Yibo Kong · Carnegie Mellon University
- <a id="paper-99b74b1af40696d4"></a>**AgentRoboCritic: Understanding the Capability of Frontier Agents on Direct Robot Control** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26613)* · [Paper](https://arxiv.org/abs/2611.26613) · [Project](https://adu2021.github.io/blog/AgentRoboCritic/) · [Code](https://github.com/cxcscmu/AgentRoboCritic) · [Dataset](https://huggingface.co/datasets/cx-cmu/AgentRoboCritic-Bench) · [Dataset](https://huggingface.co/datasets/cx-cmu/AgentRoboCritic-Dataset) · [HF Model](https://huggingface.co/cx-cmu/AgentRoboCritic-Muse-Glimmer-30B)<br>
  Yiyang Du et al. · Carnegie Mellon University; University of Illinois at Urbana-Champaign; Bosch Research North America; +1 institutions
- <a id="paper-a13bbb297eb54c7e"></a>**AgentTime: Can Agents Estimate and Control Their Own Runtime?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.09944)* · [Paper](https://arxiv.org/abs/2610.09944) · [Code](https://github.com/michaelofengenden/agenttimebench) · [Project](https://agenttimebench.com) · [Dataset](https://huggingface.co/datasets/mofengenden/agenttime-transcripts)<br>
  Michael Ofengenden, Maksym Andriushchenko · MATS; ELLIS Institute Tübingen; Max Planck Institute for Intelligent Systems; +1 institutions
- <a id="paper-c3791a9a24c696cf"></a>**Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36354)* · [Paper](https://arxiv.org/abs/2612.36354)<br>
  Aman Singh Thakur, Rishi Vedula · Amazon.com; Amazon Web Services
- <a id="exploration-narrowing"></a>**AI Research Agents Narrow Scientific Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2605.27905)* · [Paper](https://arxiv.org/abs/2605.27905)<br>
  Yixuan Tang, Yi Yang · The Hong Kong University of Science and Technology
- <a id="paper-4df1a4fca4ab1c5e"></a>**AI Reviews Are Biased Towards the Appendix** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17811)* · [Paper](https://arxiv.org/abs/2611.17811) · [Code](https://github.com/cincynlp/review_appendix)<br>
  Saptarshi Ghosh, Mohammad Saim, Tianyu Jiang · University of Cincinnati
- <a id="paper-630e9ed9496d845b"></a>**AI Scientists' Last Exam: Nature as the Last Verifier Towards Closed-Loop Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09490)* · [Paper](https://arxiv.org/abs/2612.09490) · [Project](https://aisle.science/)<br>
  Gan Zhang et al. · GreenDynamics; University of California, Berkeley (UCB); University of New South Wales(UNSW); +19 institutions
- <a id="paper-49c7ed7a9e9897fa"></a>**AIRIS: Benchmarking Social Embodied Intelligence in Egocentric Streaming Videos** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34347)* · [Paper](https://arxiv.org/abs/2611.34347) · [Project](https://airis-bench.github.io) · [Code](https://github.com/AIRIS-bench/AIRIS)<br>
  Yuchen Zhou et al. · Tencent Robotics X Lab
- <a id="paper-e0708f8b4e3740d7"></a>**AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37602)* · [Paper](https://arxiv.org/abs/2612.37602) · [Project](https://alienlab-bench.github.io) · [Code](https://github.com/AlienLab-Bench/AlienLab) · [Dataset](https://huggingface.co/datasets/AlienLab-Bench/AlienLab) · [Dataset](https://huggingface.co/datasets/AlienLab-Bench/AlienLab-Trajectories)<br>
  Wangyu Feng et al. · Yale NLP Lab; University of Chicago; New York University; +1 institutions
- <a id="paper-6222ee6748807922"></a>**All Quiet on the Neural Front: Language Models Do Not Report Injected Pain States** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10123)* · [Paper](https://arxiv.org/abs/2611.10123) · [Project](https://huggingface.co/emilioferrara/owmi-pain)<br>
  Emilio Ferrara · University of Southern California
- <a id="paper-1e05076c941c1de8"></a>**AlphaIdeaBench: Benchmarking Automated Research Idea Generation under Feasibility Constraints with Peer Review Alignment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33644)* · [Paper](https://arxiv.org/abs/2610.33644)<br>
  Shunchao Zhou et al. · Singapore Management University; The Hong Kong Polytechnic University; Hangzhou Dianzi University; +3 institutions
- <a id="paper-b9aacaf0840e34df"></a>**AltRA-Test: An Alternative Annotator Test for LLM Judges Without Shared Annotators** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26073)* · [Paper](https://arxiv.org/abs/2611.26073) · [Dataset](https://huggingface.co/datasets/naghamo/altra-test)<br>
  Nagham Omar et al. · Faculty of Data and Decision Sciences, Technion; Faculty of Computer and Information Science, University of Haifa; Google Research
- <a id="paper-118197ae3e94acd7"></a>**AnyGoal: On World Model Generalization Beyond Expert Rollouts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26844)* · [Paper](https://arxiv.org/abs/2610.26844) · [Project](https://hazel-heejeong-nam.github.io/anygoal/) · [Code](https://github.com/galilai-group/AnyGoal)<br>
  Heejeong Nam et al. · Brown University; Cold Spring Harbor Laboratory; Mila, Universit´e de Montr´eal; +1 institutions
- <a id="paper-4ffe792e7bd732ba"></a>**ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28817)* · [Paper](https://arxiv.org/abs/2612.28817)<br>
  Haoyuan Chen et al. · InfRec; University of the Chinese Academy of Sciences; Xi’an University of Electronic Science and Technology; +9 institutions
- <a id="paper-dc8d8d166ddf82fa"></a>**ArchEval v1: Evaluating AI Agents on Open-Ended Computer Architecture Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21142)* · [Paper](https://arxiv.org/abs/2612.21142)<br>
  Chenyu Wang et al. · Harvard University; Columbia University; Brown University; +5 institutions
- <a id="paper-46931cb9723850bd"></a>**Are Dense Rewards Worth Their Tokens in GRPO?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13560)* · [Paper](https://arxiv.org/abs/2611.13560) · [Code](https://github.com/vicky157/grpo-validation)<br>
  Vikash Singh et al. · Case Western Reserve University
- <a id="paper-31e0a438f7bd5d3c"></a>**Are Frontier VLM Agents Ready to Be Robot Generalists? An Empirical Study with the Embodied Agent Arena** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.00854)* · [Paper](https://arxiv.org/abs/2610.00854) · [Project](https://embodied-agent-arena.github.io/embodied-agent-arena/) · [Code](https://github.com/embodied-agent-arena/embodied-agent-arena) · [Dataset](https://huggingface.co/datasets/uuu-Quant/Embodied-Agent-Arena)<br>
  Haojian Huang et al. · HKUST (GZ); The Chinese University of Hong Kong; Knowin AI
- <a id="paper-57ccd229ed11ab8d"></a>**Are LLM Research Agents Reliable Judges of Predictability? Evidence from Planted-Signal Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04070)* · [Paper](https://arxiv.org/abs/2611.04070)<br>
  Chang Liu · University of Trento
- <a id="paper-31ad9246f9a10e34"></a>**Are We Measuring Scientific Intelligence? Rethinking the Evaluation of AI Scientists** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04915)* · [Paper](https://arxiv.org/abs/2610.04915)<br>
  Kate Zhang, Yuante Li · Carnegie Mellon University
- <a id="paper-8f318eac7d0d1be6"></a>**ARE-bench: Benchmarking Agents' Research Ability in Real-World Researcher Sessions and Workspaces** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14364)* · [Paper](https://arxiv.org/abs/2611.14364)<br>
  Jiahang Lin et al. · Shanghai Artificial Intelligence Laboratory; Fudan University; East China Normal University; +3 institutions
- <a id="paper-149bfb536e89b861"></a>**Artifact-to-Capability: Diagnosing Breaks in Capability Formation of Self-Evolving Agents in a Controlled Environment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04952)* · [Paper](https://arxiv.org/abs/2611.04952)<br>
  Ziqian Ban et al. · Tianjin University; Independent Researcher; International Digital Economy Academy (IDEA)
- <a id="paper-a5891dc963b13333"></a>**AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22634)* · [Paper](https://arxiv.org/abs/2612.22634) · [Dataset](https://huggingface.co/datasets/tencent/AS1Bench)<br>
  Zifei Shan et al. · WeChat, Tencent
- <a id="paper-db119966b06bc107"></a>**AscendGYM: A Cost-Aware Kernel Optimization Benchmark for Real-World Workloads on Ascend NPUs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17621)* · [Paper](https://arxiv.org/abs/2611.17621) · [Code](https://github.com/SLAI-AITP/AscendGYM)<br>
  AI Training Platform Team et al. · Shenzhen Loop Area Institute
- <a id="paper-824e1b5e5a022686"></a>**AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03065)* · [Paper](https://arxiv.org/abs/2612.03065) · [Project](https://ascendinfrabench.github.io/)<br>
  Zechao Chen et al. · Huawei Technologies Co., Ltd.; Zhejiang University; Northeastern University
- <a id="paper-5cb16ab592faf3d1"></a>**Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.49042)* · [Paper](https://arxiv.org/abs/2612.49042) · [Code](https://github.com/ZihanChen1995/asking-or-confirming)<br>
  Zihan Chen, Di Zhu, Zixuan Li, Lei Nico Zheng · Stevens Institute of Technology; Columbia University; University of Massachusetts Boston
- <a id="paper-5dadb5be9e7c4d96"></a>**AskStream: When and What to Ask Proactively under Uncertainty in Streaming Video Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38678)* · [Paper](https://arxiv.org/abs/2610.38678) · [Code](https://github.com/wanglu-cs/AskStream) · [Dataset](https://huggingface.co/datasets/wanglucs/AskStream)<br>
  Lu Wang et al. · The Key Laboratory of Cognition and Decision Intelligence for Complex Systems, Institute of Automation, Chinese Academy of Sciences; Beijing Academy of Artificial Intelligence (BAAI); Hunan Normal University; +1 institutions
- <a id="paper-016b2d7e0ace0f55"></a>**Assessing the CAD Capabilities of General-Purpose AI Models: A Case Study of GPT-6 Astra** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24451)* · [Paper](https://arxiv.org/abs/2610.24451) · [Project](https://qiang-zou.github.io/projects/icad-eval-report/)<br>
  Qiang Zou et al. · State Key Laboratory of CAD&CG, Zhejiang University, China; Design and Manufacturing Automation Lab
- <a id="paper-9b70877a4edd3d9e"></a>**Astro2Method: Benchmarking LLMs on Machine Learning Method Selection in Astronomy** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30282)* · [Paper](https://arxiv.org/abs/2610.30282) · [Dataset](https://huggingface.co/datasets/Xingzhongfan/Astro2Method)<br>
  Xingzhong Fan, Hangfeng He, Fatemeh Nargesian · University of Rochester
- <a id="paper-81e8d8901cbd7168"></a>**Auditing the Product, Not the Recursion: The Evaluation Evidence Behind Recursive Self-Improvement Claims** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27610)* · [Paper](https://arxiv.org/abs/2610.27610)<br>
  Zihan Chen, Di Zhu, Lei Nico Zheng · Stevens Institute of Technology; University of Massachusetts Boston
- <a id="paper-4e611eaf34efb11a"></a>**Auto-MD-bench: Evaluating Autoresearch Agents for Real-World Medical Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.25069)* · [Paper](https://arxiv.org/abs/2610.25069) · [Code](https://github.com/Edwin0080/Auto-MD-bench) · [Dataset](https://huggingface.co/datasets/Edwin0080/Auto-MD-bench)<br>
  Shenqi Zhou et al. · National University of Singapore; Zhejiang University; Amazon
- <a id="paper-911f3b91361b6eaa"></a>**Auto-Research Arena: Benchmarking and Advancing Auto-Research in Language Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35866)* · [Paper](https://arxiv.org/abs/2610.35866) · [Code](https://github.com/Auto-Research-Arena/auto-research-arena) · [Project](https://auto-research-arena.github.io/auto-research-arena/)<br>
  Xi Chen et al. · University of California San Diego; Adobe Research
- <a id="paper-e43e227cc9094c60"></a>**AutoAlphaBench: Can an Agent Find Alpha that Survives the Future?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37610)* · [Paper](https://arxiv.org/abs/2611.37610) · [Project](https://auto-alpha.trade)<br>
  Kangcheng Deng et al. · StepFun; Fudan University; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-838ba0e5846be107"></a>**AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29408)* · [Paper](https://arxiv.org/abs/2612.29408) · [Project](https://mbzuai-oryx.github.io/autocv-bench) · [Code](https://github.com/mbzuai-oryx/autocv-bench)<br>
  Hanoona Rasheed et al. · Mohamed bin Zayed University of Artificial Intelligence; University of Central Florida; University of California, Merced; +1 institutions
- <a id="paper-d8639c0b4eb9ace3"></a>**Automating ML for Science: Can Frontier Agents Climb Scientific Hills in the Wild?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28763)* · [Paper](https://arxiv.org/abs/2610.28763) · [Code](https://github.com/maszhongming/agent4sci) · [Dataset](https://huggingface.co/datasets/MingZhong/agent4sci)<br>
  Ming Zhong, Stacy Li, Nicholas Carlini, Matthew Jagielski · Anthropic Fellows Program; Anthropic
- <a id="as-bench"></a>**Autonomous Science Bench: Evaluating AI Agents for Autonomous Scientific Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18449)* · [Paper](https://arxiv.org/abs/2610.18449) · [Code](https://github.com/Yibo-Wen/as-bench) · [Project](https://yibow.me/autonomous-science-bench)<br>
  Yibo Wen, Han Liu · Northwestern University
- <a id="paper-e45d7741173387ab"></a>**AutoOntologyBench: A Task-Grounded Benchmark for Agentic Knowledge Engineering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27734)* · [Paper](https://arxiv.org/abs/2611.27734) · [Code](https://github.com/VinyehShaw/AutoOntologyBench)<br>
  Minye Shao, Chenghao Xiao, Xingyue Zhao, Yang Long · Durham University; Shanghai University of Finance and Economics; Peking Union Medical College Hospital, Peking Union Medical College; +1 institutions
- <a id="paper-8564d528b4a46811"></a>**AutoPDEBench: Benchmarking LLM Auto-Research for Neural PDE Solver Design** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.32245)* · [Paper](https://arxiv.org/abs/2609.32245) · [Code](https://github.com/RuoyanLi2002/AutoPDEBench-Benchmarking-LLM-Auto-Research-for-Neural-PDE-Solver-Design)<br>
  Ruoyan Li, Wei Wang, Yizhou Sun · University of California, Los Angeles
- <a id="paper-f78c5d7f330646e2"></a>**AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10395)* · [Paper](https://arxiv.org/abs/2612.10395) · [Code](https://github.com/agentos-openlab/researchclaweval-arena) · [Project](https://betterrrrr.github.io/researchclaweval-arena/leaderboard/)<br>
  Jianbiao He et al. · Southern University of Science and Technology; Shanghai Jiao Tong University; Zhejiang University; +1 institutions
- <a id="paper-fae55bf04fa17ec1"></a>**AutoResearch-SQL: Evaluating LLM Agents for Text-to-SQL Model Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41495)* · [Paper](https://arxiv.org/abs/2612.41495)<br>
  Rongguang Wang et al. · Oracle AI
- <a id="paper-30b045ab4b6612bf"></a>**AutoRSE: Evaluating LLM Agents as Recommendation Engineers for Self-Evolving Recommender Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37228)* · [Paper](https://arxiv.org/abs/2610.37228) · [Project](https://github.com/Ray-Tiann/AutoRSE)<br>
  Rui Tian et al. · University of Science and Technology of China; National University of Singapore
- <a id="paper-fbdcf45317f2ddb1"></a>**AutoVend: Benchmarking LLM Agents on Long-Horizon Autonomous Vending Operations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36980)* · [Paper](https://arxiv.org/abs/2610.36980)<br>
  Qiming Shi et al. · StepFun; Zhejiang University; Xi’an Jiaotong-Liverpool University; +3 institutions
- <a id="paper-345c7098bdb25a30"></a>**Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04093)* · [Paper](https://arxiv.org/abs/2612.04093) · [Code](https://github.com/HeartyHaven/Bench-DoReMi) · [Dataset](https://huggingface.co/datasets/LangGao/Bench-DoReMi)<br>
  Lang Gao et al. · Mohamed bin Zayed University of Artificial Intelligence; University of Cambridge
- <a id="paper-13a316d3fa2ce54f"></a>**Benchmarking and Enhancing Agentic Causal Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22846)* · [Paper](https://arxiv.org/abs/2610.22846)<br>
  Pingchuan Ma, Rui Ding, Shuai Wang · Zhejiang University of Technology; Microsoft; The Hong Kong University of Science and Technology
- <a id="paper-31224f0f7655c123"></a>**Benchmarking and Error Analysis of Deep Search and Deep Research LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29346)* · [Paper](https://arxiv.org/abs/2610.29346)<br>
  Zixuan Yu, Zhenheng Tang, Xiaowen Chu, Bo Han · School of Computer science and engi-
neering, Sun Yat-sen University; CSE, The Hong Kong University of Science and Technology; DSA Thrust, The Hong Kong Uni-
versity of Science and Technology (GuangZhou); +1 institutions
- <a id="paper-7d863d40d073deab"></a>**Benchmarking Embodied Fluid Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29393)* · [Paper](https://arxiv.org/abs/2612.29393) · [Project](https://apple-aiml-research.github.io/ml-flint/) · [Code](https://github.com/apple-aiml-research/ml-flint)<br>
  Boyang Deng et al. · Apple; Stanford University
- <a id="paper-906c1e2c4e0232fc"></a>**Benchmarking language models and agents for scientific reasoning in evolving materials laboratories** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12014)* · [Paper](https://arxiv.org/abs/2611.12014)<br>
  Xuyu Dong et al. · Shanghai Jiao Tong University; Nanyang Technological University
- <a id="paper-56f1c246a2d28a6f"></a>**Benchmarking LLM abilities on postdoc-level natural science problems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24321)* · [Paper](https://arxiv.org/abs/2611.24321) · [Code](https://zenodo.org/records/22959834) · [Dataset](https://zenodo.org/records/22960135)<br>
  Alina Avanesyan et al. · HSE University, Moscow, Russia; N. P. Bechtereva Institute of the Human Brain RAS, St. Petersburg, Russia; Independent researcher; +3 institutions
- <a id="paper-10d3d4cdee21a99c"></a>**Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36522)* · [Paper](https://arxiv.org/abs/2612.36522) · [Project](https://aim-uofa.github.io/MOPD-Bench) · [Code](https://github.com/aim-uofa/MOPD-Bench) · [Dataset](https://huggingface.co/datasets/mopdEvaluation/mopd-data) · [HF Model](https://huggingface.co/mopdEvaluation/Qwen3.5-9B-GRPO-SearchQA)<br>
  Linhao Zhong et al. · Zhejiang University, State Lab of CAD & CG; Ant Group
- <a id="paper-047317805cb4ee90"></a>**Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33486)* · [Paper](https://arxiv.org/abs/2611.33486) · [Project](https://github.com/DeepBinary/DeepBinary)<br>
  Jongseong Kim, Hwiwon Lee, Dongjun Kim, Lingming Zhang · University of Illinois Urbana-Champaign
- <a id="paper-93f082591e174e4a"></a>**BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40707)* · [Paper](https://arxiv.org/abs/2612.40707) · [Code](https://github.com/yixuantt/BenchSage)<br>
  Yixuan Tang, Yi Yang · The Hong Kong University of Science and Technology
- <a id="paper-331c88a499e2d06f"></a>**BEND 2.0: Benchmarking the Capabilities Needed to Design DNA** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03806)* · [Paper](https://arxiv.org/abs/2611.03806) · [Project](https://machinelearninglifescience.github.io/BEND2/) · [Code](https://github.com/MachineLearningLifeScience/BEND2) · [Dataset](https://huggingface.co/datasets/yhsure/BEND2)<br>
  Andreas Bjerregaard et al. · University of Copenhagen; Technical University of Denmark; Novo Nordisk A/S
- <a id="paper-3abe80f754180570"></a>**Beyond Better Ideas: How Human-AI Collaboration Shapes Scientific Ideas and Human Perceptions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30568)* · [Paper](https://arxiv.org/abs/2610.30568)<br>
  Qian Chen et al. · The Pennsylvania State University; Harvard University; Arizona State University; +1 institutions
- <a id="paper-ec27d50c3bb0542a"></a>**Beyond Compilation: Evaluating Faithful Natural-Language-to-Lean Statement Formalization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2606.31002)* · [Paper](https://arxiv.org/abs/2606.31002) · [Code](https://github.com/grenadeComing/beyond-compilation)<br>
  Ke Zhang et al. · University of California, Riverside; University of Arizona; University of California, San Diego
- <a id="paper-718cad529f85557b"></a>**Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-Ω** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03699)* · [Paper](https://arxiv.org/abs/2612.03699) · [Dataset](https://huggingface.co/datasets/shamangary/lpegs)<br>
  Tsun-Yi Yang et al. · Graphcore; StackAV; University of Toronto
- <a id="paper-5356077cb77fa887"></a>**Beyond Endpoint Performance: Process-Level Evaluation of Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.24663)* · [Paper](https://arxiv.org/abs/2609.24663) · [Code](https://github.com/HQ-Lin/EvoPathBench)<br>
  Hongqiang Lin et al. · Zhejiang University; Alibaba Group
- <a id="paper-ced2ee2351066a21"></a>**Beyond fabrication: Misattributed numbers in papers written by AI research agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38691)* · [Paper](https://arxiv.org/abs/2610.38691) · [Code](https://github.com/mos3b-faqeeh/agent-integrity-analysis)<br>
  Mosab Alfaqeeh, Omar Hourani, Muath Hourani, Hashem Alfaqeeh · Al-Ahliyya Amman University; Binghamton University, State University of New York
- <a id="paper-66cadadf2737fc2b"></a>**Beyond Watching and Searching: Benchmarking Agents for Video-centered Deep Research Reports** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31158)* · [Paper](https://arxiv.org/abs/2610.31158) · [Code](https://github.com/Multimedia-Semantic-Analytics-Lab/OmniDR-Bench) · [Dataset](https://huggingface.co/datasets/marinero4972/OmniDR-Bench)<br>
  Jiahao Meng et al. · Peking University; Alibaba Token Hub, Alibaba Group; Independent Researcher; +1 institutions
- <a id="paper-b9c3080affe49ec2"></a>**BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35410)* · [Paper](https://arxiv.org/abs/2612.35410) · [Code](https://github.com/LiixTT/BeyondDRC)<br>
  Xintian Li, Zhishuai Zhang, Lu Jie · Tsinghua University; ETH Zurich
- <a id="paper-a829ccd1dfe29cf2"></a>**BlenderWorks: Can Multimodal Agents Do Real Work in Blender?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.43824)* · [Paper](https://arxiv.org/abs/2612.43824) · [Project](https://nopnor.github.io/BlenderWorks/) · [Code](https://github.com/nopnor/BlenderWorks) · [Dataset](https://huggingface.co/datasets/rentianfei122/BlenderWorks)<br>
  Tianfei Ren et al. · USTC; CUHK; FDU; +2 institutions
- <a id="paper-ecf2a0572888b64b"></a>**BlenderWorld: Benchmarking Visual Agents for 3D Creation from Real-World References** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.23986)* · [Paper](https://arxiv.org/abs/2610.23986) · [Project](https://blenderworld.github.io/) · [Code](https://github.com/QwenLM/BlenderWorld) · [Dataset](https://huggingface.co/datasets/Qwen/BlenderWorld)<br>
  Xinyu Fang et al. · Zhejiang University; Alibaba Token Hub, Alibaba Group; The Chinese University of Hong Kong; +2 institutions
- <a id="paper-fe68ad71fed5341c"></a>**C2A-Kernel-Bench: Benchmarking Continuous Kernel Evolution for CUDA-to-Ascend Migration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44332)* · [Paper](https://arxiv.org/abs/2612.44332) · [Code](https://github.com/TinyTigerPan/C2A-Kernel-Bench) · [Project](https://tinytigerpan.github.io/c2a-kernel-bench-web)<br>
  Xianpan Zhou, Yin Zhang, Tao Wu · Zhejiang University; University of Chinese Academy of Sciences
- <a id="paper-c9c417221300125c"></a>**CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19738)* · [Paper](https://arxiv.org/abs/2612.19738) · [Project](https://caesr-bench.github.io)<br>
  Lin Zhang et al. · University of Wisconsin–Madison; University of California, Santa Cruz; Luma AI
- <a id="paper-57ac6f1b52b9402f"></a>**Can AI Agents Repair Patient World Models?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13763)* · [Paper](https://arxiv.org/abs/2612.13763) · [Code](https://github.com/Yangxinyee/patient-wm-agent-repair)<br>
  Xinye Yang, Yuli Wang, Harrison Bai · University of Colorado Anschutz School of Medicine; Johns Hopkins University School of Medicine
- <a id="paper-04adaae23f632875"></a>**Can AI Reviewers See Your Efforts to Improve Your Paper? A Large-Scale Study of Paper Revision Trajectories** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02244)* · [Paper](https://arxiv.org/abs/2611.02244) · [Project](https://github.com/c-steve-wang/PaperTrace) · [Code](https://github.com/c-steve-wang/PaperTrace/tree/main/code) · [Dataset](https://github.com/c-steve-wang/PaperTrace/tree/main/data)<br>
  Yaochen Wang et al. · MBZUAI; Virginia Tech; University of Maryland; +1 institutions
- <a id="paper-68fff9f7177eccc7"></a>**Can AI Scientists Change Their Minds? Prior-Evidence Conflict in Synthetic Universes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36726)* · [Paper](https://arxiv.org/abs/2609.36726)<br>
  Kargi Chauhan · University of California, Santa Cruz
- <a id="paper-9d67717fbaabbb56"></a>**Can Coding Agents Build Search Engines?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16984)* · [Paper](https://arxiv.org/abs/2612.16984) · [Project](https://search-engine-bench.github.io/) · [Code](https://github.com/VectorSpaceLab/Search-Engine-Bench)<br>
  Jianlyu Chen et al. · University of Science and Technology of China; Beijing Academy of Artificial Intelligence; Stanford University; +6 institutions
- <a id="paper-21bb2191b7fd862b"></a>**Can Frontier Auto Researchers Reconstruct Human Research Decisions in AI?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12429)* · [Paper](https://arxiv.org/abs/2611.12429)<br>
  Shengyun Si, Junjie Chu, Ye Leng, Yang Zhang · CISPA Helmholtz Center for Information Security
- <a id="paper-9e109f910ff861b4"></a>**Can Large Language Models Review the Scientific Literature? A Test Against a 102-Article Benchmark** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05459)* · [Paper](https://arxiv.org/abs/2611.05459) · [Code](https://github.com/abx40/spanish-plume-llm-literature-review)<br>
  Abdullah Al Kalbani et al. · The University of Manchester; University of Washington
- <a id="paper-9b8a04c573ff3eb4"></a>**Can LLMs Uncover Hidden Physical Laws through Free Exploration?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37649)* · [Paper](https://arxiv.org/abs/2610.37649) · [Project](https://zhenyangcs.github.io/LongChang-website/) · [Code](https://github.com/EnVision-Research/LongChang)<br>
  Zhen Yang, Wen Wang, Xander Xu, Ying-Cong Chen · HKUST(GZ); Alibaba Group; ZJU; +1 institutions
- <a id="paper-e476a6998e9e29b1"></a>**Can Video Generation Models Really Learn to Reason?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19990)* · [Paper](https://arxiv.org/abs/2612.19990) · [Project](https://videogym.github.io/VideoGym/) · [Code](https://github.com/VideoGym/VideoGym) · [Dataset](https://huggingface.co/datasets/OpenMOSS-Team/VideoGym-Train) · [Dataset](https://huggingface.co/datasets/OpenMOSS-Team/VideoGym-Test) · [HF Model](https://huggingface.co/OpenMOSS-Team/VideoGym-LTX-2.3)<br>
  Hongji Chen et al. · Fudan University; Shanghai Innovation Institute; OpenMOSS Team; +3 institutions
- <a id="paper-ba2890bfc57b747c"></a>**Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41441)* · [Paper](https://arxiv.org/abs/2612.41441) · [Project](https://retakebench.cvmlgroup.web.illinois.edu/) · [Code](https://github.com/VVeiCao/RetakeBench) · [Dataset](https://huggingface.co/datasets/vveicao/RetakeBench)<br>
  Wei Cao et al. · University of Illinois Urbana-Champaign; Technical University of Munich; University of T¨ubingen; +1 institutions
- <a id="paper-7038f4803fc17332"></a>**Can Weight-Space Programming Replace GRPO for LLM Post-Training?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25872)* · [Paper](https://arxiv.org/abs/2612.25872) · [Project](https://day333.github.io/wsp-vs-grpo) · [Code](https://github.com/Day333/wsp-vs-grpo)<br>
  Kuiye Ding et al. · University of Technology Sydney
- <a id="paper-13cd08575d0b4428"></a>**Can You Trust Your Finance Agent? Drift, Diagnosis and Auditable Intervention on One Shipped Financial Research Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17939)* · [Paper](https://arxiv.org/abs/2611.17939)<br>
  Cosimo Galeone et al. · Alomana
- <a id="paper-3161d120c26a870c"></a>**CARTBench: Rubric-Based Evaluation of Shopping Advice for Complex and Ambiguous Requests with Timelines** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05862)* · [Paper](https://arxiv.org/abs/2611.05862) · [Code](https://github.com/Da1yuqin/CARTBench)<br>
  Yuqin Dai et al. · Zhejiang University; Xiaohongshu Inc.; Tsinghua University; +1 institutions
- <a id="paper-97564ba477f54371"></a>**Causal Discovery Bench: Can LLMs Autonomously Conduct Effective Experiments?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.09934)* · [Paper](https://arxiv.org/abs/2611.09934)<br>
  Zhuoyang Liu, Ning Peng, Ming Shen, Zijun Gao · Independent Researcher; University of South California
- <a id="c11"></a>**CausaLab: A Scalable Environment for Interactive Causal Discovery Toward AI Scientists** · *[arXiv 2026 (preprint)](https://arxiv.org/html/2605.26029v2)* · [Paper](https://arxiv.org/html/2605.26029v2)<br>
  Junlin Yang et al. · Tsinghua University; University of Illinois Urbana-Champaign; Carnegie Mellon University; +2 institutions
- <a id="paper-44c7f2c662394730"></a>**CausalMix: Benchmarking Hybrid Causal Discovery with Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.47348)* · [Paper](https://arxiv.org/abs/2612.47348) · [Project](https://chenyuen0103.github.io/causalmix/) · [Code](https://github.com/chenyuen0103/causalmix-benchmark) · [Dataset](https://huggingface.co/datasets/chenyuen0103/causalmixv1)<br>
  Yuen Chen, Hari Sundaram, Han Zhao · University of Illinois Urbana-Champaign
- <a id="paper-e461db7393754058"></a>**CellTrack-Bench: Microscopic Cell Tracking Benchmark for Vision-Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31566)* · [Paper](https://arxiv.org/abs/2610.31566) · [Code](https://github.com/royerlab/celltrack-bench)<br>
  Ilan Theodoro, Jordão Bragantini, Loïc A. Royer · Biohub
- <a id="paper-019709c236f44652"></a>**ChemVerse: Benchmarking Scientific Discovery within Random Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19752)* · [Paper](https://arxiv.org/abs/2612.19752) · [Code](https://github.com/WorldEditors/chemical_discovery_agents) · [Code](https://github.com/FutureAGI/Xenoverse)<br>
  Zhiyuan Chen, Fan Wang, Chuan Lin, Jing Hu · Henlius, Shanghai, China; Qingyan Technology, Shenzhen, China
- <a id="paper-1cb66a9694a4f717"></a>**Clinical3D-Bench: Evaluating and Improving Spatial Intelligence of Multimodal LLMs in Hospital Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32094)* · [Paper](https://arxiv.org/abs/2611.32094) · [Dataset](https://huggingface.co/datasets/clinicalspace/Clinical3D-Bench)<br>
  Yang Bai et al. · IAIC, A*STAR; University of Science and Technology of China; National Clinical Research Center for Ocular Diseases, Eye Hospital, Wenzhou Medical University
- <a id="paper-11c338bac904086c"></a>**Co-Design Bench: Multimodal Collaborative Coding Evaluation for Agentic Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35138)* · [Paper](https://arxiv.org/abs/2610.35138) · [Project](https://codesignbench.github.io/) · [Code](https://github.com/Wiselnn570/Co-Design-Bench)<br>
  Xilin Wei et al. · Fudan University; Alibaba Token Hub, Alibaba Group; Zhejiang University; +3 institutions
- <a id="paper-b6e8a30fafd7e781"></a>**Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25928)* · [Paper](https://arxiv.org/abs/2612.25928)<br>
  Zhangchi Feng et al. · SpeedAI; Beihang University; Peking Union Medical College Hospital; +13 institutions
- <a id="paper-211b2789508150ec"></a>**Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44391)* · [Paper](https://arxiv.org/abs/2612.44391) · [Code](https://github.com/SpeedAI-Lab/Codar-DNA-Bench) · [Dataset](https://huggingface.co/datasets/SpeedAI-Lab/Codar-DNA-Bench)<br>
  Zhuoxiao Yang et al. · SpeedAI; Peking Union Medical College Hospital; Tsinghua University; +5 institutions
- <a id="paper-2436e97c913008a3"></a>**Coding or Cheating? An Investigation of Frontier Coding LLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10404)* · [Paper](https://arxiv.org/abs/2611.10404) · [Dataset](https://huggingface.co/datasets/logitly-ai/reward-hacking-raw-v1)<br>
  Yuntao Gui · The Chinese University of Hong Kong
- <a id="paper-8dd2e13c55a7d6c0"></a>**Coding4Games: Can Modern Coding Agents Play Modern Video Games?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31974)* · [Paper](https://arxiv.org/abs/2611.31974) · [Project](https://coding4game.github.io)<br>
  Shifang Zhao et al. · Tencent ARC Lab; GVC Lab, Great Bay University; Beijing Jiaotong University; +1 institutions
- <a id="paper-dd8d9a55daee6fc1"></a>**CogBattery: Human-Referenced Evaluation of Cognitive Task Behavior and Structure in Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2607.24999)* · [Paper](https://arxiv.org/abs/2607.24999) · [Code](https://github.com/dengzhe-hou/CogBattery) · [Project](https://dengzhe-hou.github.io/CogBattery/) · [Dataset](https://huggingface.co/datasets/dengzhe-hou/CogBattery)<br>
  Dengzhe Hou, Lingyu Jiang, Fangzhou Lin, Kazunori D Yamada · Tohoku University; Texas A&M University; Worcester Polytechnic Institute
- <a id="paper-6e3e2ae7454ba2f5"></a>**Competence-Based Evaluation of Logical Reasoning in Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22894)* · [Paper](https://arxiv.org/abs/2610.22894) · [Dataset](https://huggingface.co/datasets/jizej/Competence-Based-Evaluation)<br>
  Jize Jiang, Chengxiang Zhai · University of Illinois Urbana-Champaign
- <a id="paper-721958fe0d5a8c2d"></a>**CompMat-Bench: Benchmarking AI Agents for Computational Materials Science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.00636)* · [Paper](https://arxiv.org/abs/2610.00636) · [Code](https://github.com/cz2014/CompMat-Bench)<br>
  Chenmu Zhang et al. · Rice University
- <a id="paper-396b4e900c7e7e47"></a>**Composable Causality: A Toolkit for Systematic Time-Series Causal Discovery and Treatment-Effect Benchmarking** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08918)* · [Paper](https://arxiv.org/abs/2611.08918) · [Code](https://github.com/hferdous/Composable_Causality)<br>
  Muhammad Hasan Ferdous, Md Osman Gani · Causal AI Lab Department of Information Systems University of Maryland, Baltimore County
- <a id="paper-4bf853a3aa26b599"></a>**ComputeWise: Measuring and Fixing GPU Waste by AI Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31027)* · [Paper](https://arxiv.org/abs/2611.31027) · [Code](https://github.com/SalesforceAIResearch/computewise) · [Dataset](https://huggingface.co/datasets/Salesforce/computewise)<br>
  Egor Pakhomov et al. · Salesforce AI Research; Datadog
- <a id="paper-c032bf74a4f9ed5e"></a>**Context Clash: Prevalence and Limits of Lightweight Detectors for Cross-Tool Coding-Agent Instruction Conflicts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00485)* · [Paper](https://arxiv.org/abs/2612.00485) · [Dataset](https://doi.org/10.5281/zenodo.24599998)<br>
  Aditi Patodiya · Independent Researcher
- <a id="paper-241bb53e2eb133a9"></a>**Continual-ARC: Measuring Skill Acquisition over a Working Lifetime** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14505)* · [Paper](https://arxiv.org/abs/2611.14505) · [Code](https://github.com/unifyai/continual-arc) · [Project](https://continual-arc.unify.ai/)<br>
  Daniel Lenton, Yusha Arif, Haris Mahmood · Unify
- <a id="paper-57d92f89521a5016"></a>**CoTWatch: Activation Oracles as Chain-of-Thought Monitors** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30946)* · [Paper](https://arxiv.org/abs/2612.30946) · [Code](https://github.com/namazifard/cotwatch) · [Dataset](https://huggingface.co/datasets/namazifard/CoTWatch) · [HF Model](https://huggingface.co/namazifard/MonitorAO-Qwen3-8B)<br>
  Danial Namazifard, Peter Schneider-Kamp, Lukas Galke Poech · University of Southern Denmark, Odense
- <a id="paper-f345442c43310d2d"></a>**Cross-Primitive Consistency in Jev** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38623)* · [Paper](https://arxiv.org/abs/2610.38623) · [Project](https://github.com/67L1/PrimaCons-CRPR)<br>
  Xu Liu, Guikun Chen, Kanzhi Wu, Wenguan Wang · Zhejiang University; vivo
- <a id="paper-55dbfa4d4f1af8c1"></a>**CSForge: Towards Autonomous Construction of Verifiable Environments for Computer Science Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35575)* · [Paper](https://arxiv.org/abs/2612.35575)<br>
  Shumin Wang et al. · University of Science & Technology of China; Alibaba Group; Yale University
- <a id="paper-c643418cbbaee3ee"></a>**CyberArena: Benchmarking AI Agents in Live Symmetric Attack-and-Defense Combat** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19005)* · [Paper](https://arxiv.org/abs/2610.19005) · [Project](https://cyber-arena.ai) · [Code](https://github.com/cyber-arena-ai/cyber-arena) · [Code](https://github.com/cyber-arena-ai/octagon)<br>
  Bangya Liu et al. · 2077AI Open Source Foundation; UC Santa Cruz; UC Berkeley; +8 institutions
- <a id="paper-e7335a358be893d4"></a>**CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18102)* · [Paper](https://arxiv.org/abs/2612.18102) · [Code](https://github.com/cyberplayground-bench/cyberplayground) · [Project](https://cyberplayground-bench.github.io) · [Dataset](https://huggingface.co/datasets/cyberplayground-bench/cyberplayground)<br>
  Yiyang Chen et al. · Tsinghua University; Nanyang Technological University
- <a id="paper-bb99bb2bc4fe815b"></a>**DashWorld: Benchmarking Visual World Modeling on Dashboards** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17885)* · [Paper](https://arxiv.org/abs/2612.17885) · [Project](https://dashworldbench.github.io/) · [Code](https://github.com/DabiriAghdam/DashWorld)<br>
  Amirhossein Dabiriaghdam et al. · University of British Columbia
- <a id="paper-8b5e7afcd33dcbed"></a>**Data World: Scaling Data Environments from Scratch** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21656)* · [Paper](https://arxiv.org/abs/2610.21656) · [Code](https://github.com/Zhanli-Li/Data-World) · [Project](https://zhanli-li.github.io/Data-World/) · [Dataset](https://huggingface.co/datasets/Zhanli-Li/DataWorld-Bench) · [Dataset](https://huggingface.co/collections/Zhanli-Li/dataworld) · [HF Model](https://huggingface.co/Zhanli-Li/DataWorld-35B-A3B)<br>
  Zhanli Li et al. · School of Artificial Intelligence; National Key Laboratory for Novel Software Technology, Nanjing University; Longcat Interaction Team, Meituan; +7 institutions
- <a id="paper-ec30270490ea6cac"></a>**DataSense-Bench: The First Step Toward an AI Scientist** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.12190)* · [Paper](https://arxiv.org/abs/2610.12190) · [Code](https://github.com/DataSense-Bench/DataSense-Bench) · [Project](https://datasense-bench.github.io/)<br>
  Yudi Zhang et al. · Eindhoven University of Technology; University of Surrey; ELLIS Institute T¨ubingen; +2 institutions
- <a id="paper-64e370b96218d353"></a>**Dating the Model: Hidden Dates in System Prompts Affect LLM Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.36931)* · [Paper](https://arxiv.org/abs/2609.36931)<br>
  Mario Sanz-Guerrero, Minh Duc Bui, Manuel Mager, Katharina von der Wense · Johannes Gutenberg University Mainz; Universidad Iberoamericana; University of Colorado Boulder
- <a id="paper-50d8cd71040f538b"></a>**DecisionPivot: A Diagnostic Benchmark for Decision Models in LLM Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28522)* · [Paper](https://arxiv.org/abs/2610.28522) · [Code](https://github.com/StartLuxLabs/DecisionPivot) · [Dataset](https://huggingface.co/datasets/startlux-models/DecisionPivot)<br>
  Xialie Zhuang et al. · StartLux
- <a id="paper-0eef3cb6bf652985"></a>**DecisionScore: Exploring Decision Models for Summarization Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15773)* · [Paper](https://arxiv.org/abs/2612.15773)<br>
  Haohan Yuan et al. · University of North Carolina at Charlotte; Stevens Institute of Technology
- <a id="paper-d26e59a1cb2b6340"></a>**Deep Search in Real-World Web Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30181)* · [Paper](https://arxiv.org/abs/2610.30181) · [Code](https://github.com/Yu-xm/OpenDS) · [Dataset](https://huggingface.co/datasets/Yu2020/OpenDS-World)<br>
  Xiaomin Yu et al. · HKUST(GZ); FDU; UW; +11 institutions
- <a id="paper-b1ac92ed400922f7"></a>**DeepResearch RewardBench: Evaluating Reward Models for Deep Research Report** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10156)* · [Paper](https://arxiv.org/abs/2611.10156) · [Project](https://github.com/zyt2312/DeepResearch-RewardBench-Evaluating-Reward-Models-for-Deep-Research-Report)<br>
  Shudong Liu et al. · University of Macau; Monash University; Nanjing University
- <a id="paper-5bc234506dfa3e3a"></a>**DeepStress: Stress-Testing Deep Search Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2607.13920)* · [Paper](https://arxiv.org/abs/2607.13920)<br>
  Ismaël Rousseau, Géraldine Damnati, Frédéric Béchet · Orange Research; Aix Marseille Univ, CNRS, LIS
- <a id="paper-c4c7a40dcf11b338"></a>**DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10884)* · [Paper](https://arxiv.org/abs/2612.10884)<br>
  Dongyang Fan, Alex Gronskiy, JP Vasseur, Besmira Nushi · NVIDIA; EPFL
- <a id="paper-3f7ef0bf50817e3a"></a>**DeltaScience: Benchmarking AI Agents on Real Scientific Problems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35868)* · [Paper](https://arxiv.org/abs/2611.35868) · [Code](https://github.com/deepmodeling/DeltaScience) · [Project](https://deltascience.bohrium.com/)<br>
  DeltaScience Team et al. · AI for Science Institute, Beijing; DP Technology; Zhejiang University; +4 institutions
- <a id="paper-e1ad931faaec2a3e"></a>**DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08887)* · [Paper](https://arxiv.org/abs/2612.08887) · [Project](https://demoshift.github.io/) · [Code](https://github.com/MYMY-young/DemoShift-Bench)<br>
  Minyoung Lee et al. · Sogang University; Johns Hopkins University; Georgia Institute of Technology; +2 institutions
- <a id="paper-2268655037c928ac"></a>**DetourBench: Trajectory-Level Evaluation of Interactive Agents with Exact Minimum-Action Bounds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20844)* · [Paper](https://arxiv.org/abs/2611.20844) · [Code](https://github.com/DatagridsAI/DetourBench)<br>
  Hanlin Tian et al. · Datagrids.ai; Northwest Polytechnical University Xi’an; Nanyang Technological University; +3 institutions
- <a id="paper-c759d08ac7af505a"></a>**DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03165)* · [Paper](https://arxiv.org/abs/2612.03165) · [Project](https://dexunison.github.io/)<br>
  Zhongjin Luo et al. · ACE Robotics; CUHK, MMLab; CPII under InnoHK; +1 institutions
- <a id="paper-205c7d1c60add7c5"></a>**Diagnosing the Reference Gap: What Visual Scaffolds Can and Cannot Fix in Multimodal Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39419)* · [Paper](https://arxiv.org/abs/2610.39419) · [Project](https://regap-bench.github.io)<br>
  Guizhen Chen et al. · Nanyang Technological University; DAMO Academy, Alibaba Group US; Department of Artificial Intelligence, University of Macau; +1 institutions
- <a id="paper-1980faf86a55a211"></a>**Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21511)* · [Paper](https://arxiv.org/abs/2612.21511) · [Project](https://ayyyq.github.io/did-your-agent-tell-you/) · [Dataset](https://huggingface.co/datasets/ayyyq/FIDA-Bench)<br>
  Yuqing Yang et al. · University of Southern California; UC Berkeley; UC Santa Barbara; +1 institutions
- <a id="paper-a4610b048bc77aaf"></a>**Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38888)* · [Paper](https://arxiv.org/abs/2612.38888) · [Code](https://github.com/tdemin16/Measuring-Factual-Knowledge-Forgetting)<br>
  Thomas De Min et al. · University of Trento; University of Technology Nuremberg; Inria, Univ. Grenoble Alpes, CNRS, LJK; +1 institutions
- <a id="paper-1f91c415f5e8a951"></a>**Diffusion Large Language Models as Judges: Accuracy, Latency and Biases** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36705)* · [Paper](https://arxiv.org/abs/2611.36705) · [Code](https://github.com/epfl-mints/dllms-as-judges)<br>
  Mirko Casu, Sebastiano Battiato, Andrea Cavallaro · University of Catania, Italy; EPFL, Switzerland
- <a id="paper-03026dedb6535e90"></a>**Digital Tycho: Benchmarking scientific discovery by AI through active telescope observations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40894)* · [Paper](https://arxiv.org/abs/2612.40894) · [Code](https://github.com/JianfengFD/Tycho)<br>
  Yusheng Chen, Ziyu Xu, Yi-Xin Liu, Jianfeng Li · State Key Laboratory of Molecular Engineering of Polymers; Research Center of AI for Polymer Science; Department of Macromolecular Science; +1 institutions
- <a id="discern"></a>**DISCERN: Can AI Agents Work Like Scientists and Guide Discovery?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.33357)* · [Paper](https://arxiv.org/abs/2609.33357) · [HF Dataset](https://huggingface.co/datasets/discern-bench-anon/discern-benchmark)<br>
  Nan Huang et al. · University of California San Diego
- <a id="paper-54040fee4e73e347"></a>**Disclosure Bias in AI Reviewers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30410)* · [Paper](https://arxiv.org/abs/2611.30410)<br>
  Jens Leysen, Noah Daniëls, Marco Favier, Bart Goethals · University of Antwerp; Froomle
- <a id="paper-9b37a0eba72ea3b0"></a>**Do AI Scientists Know What's New?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36511)* · [Paper](https://arxiv.org/abs/2610.36511) · [Code](https://github.com/emmatliu/claimnov)<br>
  Miri Liu, Xiayu Zhao, Encheng Xie, ChengXiang Zhai · University of Illinois, Urbana-Champaign
- <a id="paper-9d8d7b9fd24bbd4f"></a>**Do LLM Reviewers Favor LLM-Rewritten Papers? Evidence from Neutral and Acceptance-Maximizing Rewrites** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41229)* · [Paper](https://arxiv.org/abs/2612.41229) · [Code](https://github.com/12869741/AIRBench)<br>
  Jie Ying · Shanghai Artificial Intelligence Laboratory
- <a id="paper-f5ec4fb0fb3e7ac3"></a>**Do Multimodal Models Decide Consistently on Equivalent Optical Spectra?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.00428)* · [Paper](https://arxiv.org/abs/2611.00428) · [Code](https://github.com/zwang-devv/spectra-decision-audit)<br>
  Ziyuan Wang, Genliang Zhu, Xiaobo Chen · Independent Researcher; Georgia Institute of Technology; University of Massachusetts Amherst
- <a id="paper-abe51073a6833dd1"></a>**Do We Need an LLM to Know Why Sources Conflict? Decision Models for Knowledge-Conflict Typing in RAG** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36915)* · [Paper](https://arxiv.org/abs/2610.36915) · [Code](https://github.com/Parv17k/decision-models-conflict-typing)<br>
  Parv Khatri, Harshul Jain, Mehak Kapoor, Tanya Sah · Independent Researcher
- <a id="paper-ab11c98f74e97bb4"></a>**Does LeWorldModel Preserve Local Action Geometry?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31716)* · [Paper](https://arxiv.org/abs/2610.31716)<br>
  Vasil Vasilev, Siddharth Nayak · Technological School Electronic Systems (TUES); Massachusetts Institute of Technology
- <a id="paper-34c6c8ddc4ef83f4"></a>**DogmaBench: Evaluating AI Agents on Cross-Modal Biomolecular Research Across the Central Dogma** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40388)* · [Paper](https://arxiv.org/abs/2612.40388) · [Code](https://github.com/SEEK-Bio/DogmaBench) · [Dataset](https://huggingface.co/datasets/SEEK-Bio/DogmaBench) · [Dataset](https://huggingface.co/datasets/SEEK-Bio/DogmaBench-Trajectories)<br>
  Xiangyu Wen et al. · North Carolina State University; Shanghai Artificial Intelligence Laboratory
- <a id="paper-8155a6a35a41dd30"></a>**DominoBench: Evaluating Multi-Step Physical Reasoning from Still Images** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20385)* · [Paper](https://arxiv.org/abs/2611.20385) · [Dataset](https://huggingface.co/datasets/emilioferrara/DominoBench)<br>
  Emilio Ferrara · University of Southern California
- <a id="paper-82c6c24fc5937fe5"></a>**Don't Test Where You Trained: Geographic Overlap Inflates End-to-End Driving Scores** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28177)* · [Paper](https://arxiv.org/abs/2611.28177) · [Code](https://github.com/w-poh/geosplit-navsim) · [Project](https://w-poh.github.io/geosplit-navsim/)<br>
  Willi Poh, Kevin R¨osch, Christoph Stiller · Karlsruhe Institute of Technology; FZI Research Center for Information Technology
- <a id="paper-06af53e31c59c183"></a>**DRA-PULSE: How Writer Inputs Redirect Persona Attribution in a Deep Research Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38410)* · [Paper](https://arxiv.org/abs/2612.38410) · [Code](https://github.com/hseo1o2/dra-research)<br>
  Hyeonseo Jang · Computer Science and Engineering, Ewha Womans University
- <a id="paper-f0d7306cf94d3029"></a>**Dragstrip: Measuring GPU Optimization by Coding Agents as Pass Rates Approach Saturation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21036)* · [Paper](https://arxiv.org/abs/2612.21036)<br>
  Mingzhe Du, Anh Tuan Luu, Dong Huang, See-Kiong Ng · National University of Singapore; Nanyang Technological University; CAIR, VinUniversity
- <a id="paper-9c467e6f7e51d9d1"></a>**Drawing What Multimodal Models See Reveals What They Miss** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09390)* · [Paper](https://arxiv.org/abs/2612.09390) · [Project](https://snowball521.github.io/Visual-SelfIE-Project/)<br>
  Xinyan Gao, Chengzhi Mao · Rutgers University
- <a id="paper-65a381c9fe2032c6"></a>**DRBench Pro: A Knowledge-Centric Benchmark for Professional Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34852)* · [Paper](https://arxiv.org/abs/2611.34852) · [Code](https://github.com/ZJU-REAL/DRBenchPro) · [Project](https://zjureal.com/DRBenchPro/)<br>
  Han Huang et al. · Zhejiang University; Tencent
- <a id="paper-e15c7d3de5e7f265"></a>**DrugTargetWorld: A Synthetic Biobank for Training and Benchmarking AI Scientists** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.09558)* · [Paper](https://arxiv.org/abs/2610.09558) · [Code](https://github.com/sammargolis/DrugTargetWorld) · [Project](https://drugtargetworld.vercel.app/) · [Dataset](https://huggingface.co/datasets/sammargolis/drugtargetworld-assets)<br>
  Samuel Margolis et al. · Stanford University; Brown University
- <a id="paper-958a48027b6f8d9e"></a>**DSArena: Evaluating LLMs as Data Science Agents through Human Preferences** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36888)* · [Paper](https://arxiv.org/abs/2611.36888) · [Project](https://lambda.com.ai/dsarena)<br>
  Maojun Sun, Jian Huang, Ruijian Han, Yancheng Yuan · The Hong Kong Polytechnic University
- <a id="paper-817d0cefc6986b31"></a>**Dual Exam: Controlled Evaluation of Multimodal Agents and World Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31066)* · [Paper](https://arxiv.org/abs/2610.31066)<br>
  Zhefan Rao et al. · The Hong Kong University of Science and Technology; National University of Singapore; The Hong Kong Polytechnic University; +24 institutions
- <a id="paper-70b6e0e37bdecc39"></a>**EarthRecord: From Pixels to Land Change with Multimodal Agents over Four Decades of Satellite Imagery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12934)* · [Paper](https://arxiv.org/abs/2611.12934) · [Project](https://ranranrannervous.github.io/EarthRecord/) · [Code](https://github.com/ranranrannervous/EarthRecord) · [Dataset](https://huggingface.co/datasets/haoranranranran/EarthRecord)<br>
  Haoran Zhang et al. · AIEyes Technologies (Hong Kong) Co., Limited; College of Future Technology, The Hong Kong University of Science and Technology (Guangzhou); School of Physics and Optoelectronic Engineering, Guangdong University of Technology; +2 institutions
- <a id="paper-105b4672ff4fd27c"></a>**EdgeKernelBench: Unified LLM-Driven Kernel Generation for Edge Backends** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24648)* · [Paper](https://arxiv.org/abs/2610.24648) · [Project](https://pillor9.github.io/EdgeKernelBench/) · [Code](https://github.com/pillor9/EdgeKernelBench)<br>
  Yuhua Zheng et al. · Westlake University; Zhejiang University
- <a id="paper-78a9a875458ac812"></a>**EgoShift: Bounding the Action-Only Shortcut in Egocentric Spatial Updating for Vision-Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20218)* · [Paper](https://arxiv.org/abs/2612.20218) · [Code](https://github.com/UTSA-VIRLab/EgoShift) · [Project](https://utsa-virlab.github.io/EgoShift/) · [Dataset](https://huggingface.co/datasets/utsavirlab/EgoShift)<br>
  Faisal Ahmed, John Quarles, Kevin Desai · Department of Computer Science, University of Texas at San Antonio
- <a id="paper-d47f36447ed08fe0"></a>**EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34466)* · [Paper](https://arxiv.org/abs/2611.34466) · [Project](https://yurunchen.github.io/egousebench/) · [Code](https://github.com/YurunChen/EgoUseBench) · [Dataset](https://huggingface.co/datasets/yurun-chen/EgoUseBench)<br>
  Yurun Chen et al. · Zhejiang University
- <a id="paper-190fe2ead1b22d0d"></a>**Eliciting Research Taste in LLMs through Future Research Direction Choice** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.19794)* · [Paper](https://arxiv.org/abs/2611.19794) · [Code](https://github.com/Lossfunk/research-taste-eval-v1)<br>
  Dhruv Trehan, Paras Chopra · Lossfunk
- <a id="paper-3d232b1198972493"></a>**Embeddings vs. Grep: Rethinking the Dense Advantage in Code Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20455)* · [Paper](https://arxiv.org/abs/2611.20455) · [Code](https://github.com/hq-bench/repo-premium) · [Dataset](https://huggingface.co/datasets/hq-bench/repo-premium)<br>
  Siqiao Xue et al. · Ant Group
- <a id="paper-cdf775648a247bf3"></a>**Embodied AI Fails the Mirror Test: How a Simple Mirror Breaks Robot Policies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33010)* · [Paper](https://arxiv.org/abs/2611.33010) · [Code](https://github.com/iPPLab/robodojo-mirror)<br>
  Xuanchen Liu et al. · Peking University
- <a id="paper-ed87d3328db81620"></a>**Embodied First Exam** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12177)* · [Paper](https://arxiv.org/abs/2611.12177) · [Code](https://github.com/mll-lab-nu/embodied-first-exam) · [Project](https://www.embodied-first-exam.ai) · [Dataset](https://huggingface.co/datasets/MLL-Lab/embodied-exam-data)<br>
  Kangrui Wang et al. · Northwestern University; Carnegie Mellon University; UC Berkeley; +5 institutions
- <a id="paper-18b3b94b2fa5f3b9"></a>**Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33569)* · [Paper](https://arxiv.org/abs/2612.33569) · [Project](https://ys-imtech.github.io/projects/EmbodiedStudio/) · [Code](https://github.com/YS-IMTech/EmbodiedStudio) · [Dataset](https://huggingface.co/datasets/ysmikey/RoboCha-40)<br>
  Shuai Yang et al. · Adobe Research; Stanford University
- <a id="paper-ff22bc31c742abec"></a>**Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21936)* · [Paper](https://arxiv.org/abs/2612.21936)<br>
  Chaozhuo Li et al. · Beijing Academy of Artificial Intelligence; RealAI; China Academy of Information and Communications Technology; +1 institutions
- <a id="paper-97aa05f1d051eb67"></a>**EmbodiedCLBench: Evaluating Continual Learning for Self-Evolving Embodied Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.13021)* · [Paper](https://arxiv.org/abs/2610.13021) · [Project](https://pku-value-lab.github.io/EmbodiedCLBench-homepage) · [Code](https://github.com/PKU-VaLuE-Lab/EmbodiedCLBench) · [Dataset](https://huggingface.co/datasets/PKU-VaLuE-Lab/EmbodiedCLBench)<br>
  Jie Huang et al. · School of Intelligence Science and Technology, Peking University; State Key Laboratory of General Artificial Intelligence, BIGAI, Beijing, China; University of Hong Kong
- <a id="paper-dc80fcad3d7cf24f"></a>**EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36464)* · [Paper](https://arxiv.org/abs/2611.36464) · [Code](https://github.com/NJU-LINK/EmbodiedExploreGym) · [Dataset](https://huggingface.co/datasets/NJU-LINK/EmbodiedExploreBench) · [Project](https://nju-link.github.io/EmbodiedExploreGym.github.io/)<br>
  Yiyan Ji et al. · NJU; Alibaba AMAP; CASIA
- <a id="paper-6162f96ecddc8088"></a>**EmbodiedLab: Benchmarking Embodied Agents That Act to Know** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35385)* · [Paper](https://arxiv.org/abs/2610.35385) · [Code](https://github.com/HexaFuture/EmbodiedLab) · [Project](https://hexafuture.ai/benchmarks/embodiedlab/)<br>
  Hongcheng Gao et al. · HexaFuture Inc.; Tsinghua University; National University of Singapore; +1 institutions
- <a id="paper-4d7e2e6ae2b696c2"></a>**EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04362)* · [Paper](https://arxiv.org/abs/2612.04362) · [Project](https://embodiverse.github.io)<br>
  Chengyang Li et al. · MirroS; NVIDIA; Allen Institute for AI; +20 institutions
- <a id="paper-b1591a3c8ecfb5fd"></a>**EMG: Towards Expressive and Open-World Multimodal Scene Graph Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07782)* · [Paper](https://arxiv.org/abs/2612.07782)<br>
  Xuanming Cui, Chionh Wei Peng, Adriel Kuek, Ser Nam Lim · University of Central Florida; DSO National Laboratories
- <a id="paper-eb5d0d905eb9927d"></a>**EnterpriseSim: A Transactional Gym and Benchmark for AI Agent Reliability** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01881)* · [Paper](https://arxiv.org/abs/2612.01881) · [Code](https://github.com/EnterpriseSim/enterprisesim)<br>
  Dolly Sah et al. · Independent Researchers; Georgia Institute of Technology
- <a id="paper-172f7e3c54d16084"></a>**EPSBench: Benchmarking LLM Agents for Earnings Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38293)* · [Paper](https://arxiv.org/abs/2610.38293) · [Code](https://github.com/JadeXu16/EPSBench)<br>
  Yanbin Yin et al. · Georgia Institute of Technology
- <a id="paper-1663c6679dab72c8"></a>**EvalResearchBench: Can AI Agents Build Their Own Feedback for Recursive Self-Improvement?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.04184)* · [Paper](https://arxiv.org/abs/2610.04184) · [Project](https://mercury7353.github.io/self-evaluation-bench/) · [Code](https://github.com/Mercury7353/self-evaluation-bench)<br>
  Yaolun Zhang et al. · Oregon State University; University of California, San Diego; Pennsylvania State University; +1 institutions
- <a id="paper-2693639d7f34414f"></a>**Evaluating Agentic Capabilities Before Post-Training: An End-to-End Approach** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19425)* · [Paper](https://arxiv.org/abs/2610.19425)<br>
  Jiarui Qin et al. · Tencent Youtu Lab; Shanghai Jiao Tong University
- <a id="paper-e69ff1081af03a9c"></a>**Evaluating Open-Ended Decision-Making with LLM-as-Environment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02437)* · [Paper](https://arxiv.org/abs/2612.02437) · [Code](https://github.com/cchoi1/fuzzy-decision-bench)<br>
  Caroline Choi et al. · Stanford University
- <a id="paper-ee4ec94861bdc5b2"></a>**Evaluating Recursive Self-Improvement for Agent Token Efficiency** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22689)* · [Paper](https://arxiv.org/abs/2612.22689) · [Code](https://github.com/junle-li/RSI-Efficiency)<br>
  Junle Li, Weijian Deng, Hehe Fan · Zhejiang University; SIGS, Tsinghua University
- <a id="paper-373e695c282cf39c"></a>**Evaluating Retrieval-Augmented Large Language Models for Causal Discovery in Cerebral Palsy** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37284)* · [Paper](https://arxiv.org/abs/2611.37284)<br>
  Amana Batool et al. · Griffith University; University of Minnesota
- <a id="paper-ff655bd3f5066c0f"></a>**EvaOmni: An Evidence-Grounded Benchmark for Audio-Visual Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28444)* · [Paper](https://arxiv.org/abs/2610.28444) · [Code](https://github.com/VisionXLab/EvaOmni) · [Dataset](https://huggingface.co/datasets/VisionXLab/EvaOmni-Dataset)<br>
  Xiaoxing Hu et al. · Shanghai Jiao Tong University; Shanghai Innnovation Institute; Inner Mongolia University of Technology; +7 institutions
- <a id="paper-44348e6d58de283e"></a>**Evidence from a Multi-Regime Causal Discovery Benchmark: UCMT Algorithms, Comparative Performance, and Controlled Ablation Studies** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26383)* · [Paper](https://arxiv.org/abs/2611.26383)<br>
  Mahyar Eslami · UCMT Labs
- <a id="paper-5c54512860097528"></a>**EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16826)* · [Paper](https://arxiv.org/abs/2612.16826) · [Code](https://github.com/Polygl0t/EvidenceQuest) · [Dataset](https://huggingface.co/datasets/Polygl0t/EvidenceQuest) · [Dataset](https://huggingface.co/datasets/Polygl0t/EvidenceQuest-traces)<br>
  Nicholas Kluge Corrêa, Anna Höpfner, Aniket Sen · Lamarr Institute for Machine Learning and Artificial Intelligence; Bonn-Aachen International Center for Information Technology; Rheinische Friedrich-Wilhelms-Universität Bonn
- <a id="paper-2d31903b55705553"></a>**EvoLink-Bench: A Benchmark for Evaluating Self-Evolving Agents in Long-Horizon Interdependent Task Streams** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34400)* · [Paper](https://arxiv.org/abs/2611.34400) · [Code](https://github.com/BUAA-Self-Evolving/EvoLink-Bench)<br>
  Wei Chen et al. · Beihang University
- <a id="paper-e49c0b85f6930b0a"></a>**EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41016)* · [Paper](https://arxiv.org/abs/2612.41016) · [Code](https://github.com/zjukg/EvolvingResearch) · [Dataset](https://github.com/zjukg/EvolvingResearch/blob/main/dataset/evolvingresearch_eval.json)<br>
  Xiangjin Hu et al. · Zhejiang University; ZJU-Ant Group Joint Lab of Knowledge Graph; Ant Group; +1 institutions
- <a id="paper-4c130602b2e5be01"></a>**EvoSkill3D: Benchmarking Skill-Centric Recursive Self-Improvement in 3D Coding Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38648)* · [Paper](https://arxiv.org/abs/2611.38648)<br>
  Bolong Feng et al. · Shanghai Jiao Tong University; South China University of Technology; National University of Singapore; +6 institutions
- <a id="paper-1280814d3d62a62a"></a>**Experimental design and scoring shape model rankings across biological AI benchmarks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40659)* · [Paper](https://arxiv.org/abs/2612.40659)<br>
  Tian Cai et al. · China-Singapore Belt and Road Joint Laboratory on Liver Disease Research, First Hospital of Jilin University; School of Mathematical Sciences, Beijing Normal University; Division of Hepatobiliary & Pancreatic Surgery, Department of Surgery, National University Hospital
- <a id="paper-444c12f6bb6b1014"></a>**Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29327)* · [Paper](https://arxiv.org/abs/2612.29327) · [Project](https://welllogbench.com/) · [Project](https://welllogbench.com/petrophys/) · [Dataset](https://huggingface.co/datasets/EnergyAI-MBZUAI/WellLogBench)<br>
  Sambal Shikhar et al. · Mohamed Bin Zayed University of Artificial Intelligence; Inception42, UAE
- <a id="paper-2032ac0d56f0abd1"></a>**Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03329)* · [Paper](https://arxiv.org/abs/2612.03329) · [Code](https://github.com/Imbernoulli/fantastic-ml) · [Dataset](https://github.com/Imbernoulli/fantastic-ml/tree/main/alchemy)<br>
  Bohan Lyu et al. · University of California, Berkeley; NVIDIA; Princeton University; +13 institutions
- <a id="paper-85f9a2111ba76090"></a>**Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10511)* · [Paper](https://arxiv.org/abs/2612.10511) · [Code](https://github.com/MiniMax-AI/Finance-Last-Exam)<br>
  Han Wu et al. · MiniMax
- <a id="paper-8daca2e781dd8746"></a>**FinAutoRubric: Expert-Guided Automatic Rubric Generation for Evaluating Financial Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.35744)* · [Paper](https://arxiv.org/abs/2609.35744)<br>
  Hoyoung Lee et al. · LinqAlpha; UNIST; MassMutual Life Insurance; +9 institutions
- <a id="paper-8038b228ad5a266b"></a>**FINCOSMOS: An Open-World Evaluation Paradigm for Agents in Finance** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.07464)* · [Paper](https://arxiv.org/abs/2611.07464)<br>
  Yupeng Cao et al. · The Fin AI; Stevens Institute of Technology; Independent Researcher; +4 institutions
- <a id="paper-27e9ddac93f3287a"></a>**Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13564)* · [Paper](https://arxiv.org/abs/2612.13564)<br>
  Dionysis Christopoulos et al. · National Technical University of Athens; VRG, FEE, Czech Technical University in Prague; European Space Agency; +1 institutions
- <a id="paper-2074139ba1cd3e88"></a>**FinForesight: A Diagnostic Backtesting Benchmark for Deep Research Systems in Financial Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01621)* · [Paper](https://arxiv.org/abs/2611.01621) · [Code](https://github.com/OpenFinMind/FinForesight) · [Dataset](https://huggingface.co/datasets/OpenFinMind/FinForesight)<br>
  Fengyuan Liu et al. · The University of Hong Kong; Hong Kong Polytechnic University; University of Cambridge; +3 institutions
- <a id="paper-ae393f91ebe466f9"></a>**FlemingBench: How Many Scientific Discoveries Are Our AI Agents Missing?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.50532)* · [Paper](https://arxiv.org/abs/2612.50532)<br>
  Yiru Dong et al. · PrismShadow; Independent Researcher; New York University
- <a id="paper-3b683cbafc53ae72"></a>**FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13637)* · [Paper](https://arxiv.org/abs/2612.13637) · [Code](https://github.com/am-ns/FORGE-Bench) · [Dataset](https://huggingface.co/datasets/aaaabcd/FORGE-Bench)<br>
  Donggang Li et al. · Shanghai Jiao Tong University
- <a id="paper-ae8e47599dc431be"></a>**From Apparent Search Gains to Selection Failures: Auditing Test-Time Inference in Structured Workflow Planning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.00579)* · [Paper](https://arxiv.org/abs/2611.00579) · [Code](https://github.com/TamuChen18/Found-but-Not-Chosen)<br>
  Zhitong Chen et al. · Texas A&M University
- <a id="paper-5c78ef0baf7f1e60"></a>**From AutoResearch to Continual AutoResearch: Do Agents Learn Across Tasks?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05108)* · [Paper](https://arxiv.org/abs/2611.05108)<br>
  Jeremy Qin et al. · RBC Borealis; ELLIS Institute Tübingen; Max Planck Institute for Intelligent Systems; +1 institutions
- <a id="paper-480b56b9da41924d"></a>**From Retrieval to Customer Context: Evaluating Frontier-Model Systems for Voice-of-Customer Analysis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.09375)* · [Paper](https://arxiv.org/abs/2610.09375)<br>
  Raviraja G, Viraj Bagal, Prabhath Chellingi · Enterpret
- <a id="paper-dd2dc379979e7af0"></a>**From Scientific Observations to Mechanisms: Benchmarking Hypothesis Generation by AI Scientists** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.05197)* · [Paper](https://arxiv.org/abs/2610.05197)<br>
  Xiaxun Xie et al. · Computer Network Information Center, Chinese Academy of Sciences; National University of Singapore; Sichuan University
- <a id="paper-4b458439c837506f"></a>**Frontier3DBench: Benchmarking Coding Agents for 3D Creation across Objects, Scenes, and Interactive Open Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.09017)* · [Paper](https://arxiv.org/abs/2611.09017) · [Project](https://lab.einsia.ai/frontier3dbench/)<br>
  Xinjie Lin et al. · Navers Lab; Einsia.AI; Tsinghua University
- <a id="paper-72af933c20feb3a7"></a>**FrontierCS 2: A Benchmark for Computer Science R&D** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29932)* · [Paper](https://arxiv.org/abs/2610.29932) · [Code](https://github.com/FrontierCS/FrontierCS-2) · [Project](https://frontier-cs.org/)<br>
  Qiuyang Mang et al. · UC Berkeley; Princeton University; University of Waterloo; +16 institutions
- <a id="paper-57242503914f0d84"></a>**FrontierPhysics: Evaluating Agents for End-to-End Physics Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06910)* · [Paper](https://arxiv.org/abs/2611.06910) · [Project](https://www.benchflow.ai/frontierphysics) · [Dataset](https://huggingface.co/collections/benchflow/frontierphysics-task-datasets)<br>
  Bingran You et al. · BenchFlow; University of California, Berkeley; California Institute of Technology; +34 institutions
- <a id="paper-e17c4d2ea4d004f8"></a>**FVScore: Specification-Driven Neuro-Symbolic Video Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22673)* · [Paper](https://arxiv.org/abs/2611.22673)<br>
  Do Xuan Long et al. · Google Cloud AI Research; National University of Singapore
- <a id="paper-7b88221edcfc1946"></a>**GameBoyWorlds: A Testbed for Self-Improvement in Embodied Video Games** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.32093)* · [Paper](https://arxiv.org/abs/2609.32093) · [Code](https://github.com/DhananjayAshok/GameBoyWorlds-Benchmark) · [Code](https://github.com/DhananjayAshok/GameBoyWorlds)<br>
  Dhananjay Ashok et al. · Information Sciences Institute, University of Southern California; Columbia University; University of Chicago; +2 institutions
- <a id="paper-659a95e36da3d95d"></a>**GameDojo: Benchmarking Real-Time Interactive Agents in Video Games** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30771)* · [Paper](https://arxiv.org/abs/2611.30771) · [Project](https://gamedojo-benchmark.github.io/) · [Code](https://github.com/THUSI-Lab/GameDojo) · [Dataset](https://huggingface.co/datasets/THUSI-Lab/GameDojo) · [HF Model](https://huggingface.co/THUSI-Lab/GameDojo-4B)<br>
  Kuan Zhang et al. · Tsinghua University; University of the Chinese Academy of Sciences; University of Macau; +2 institutions
- <a id="paper-267472eb8114180d"></a>**GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08539)* · [Paper](https://arxiv.org/abs/2612.08539) · [Project](https://github.com/learnmorezhan/GameRecon)<br>
  Hongmin Zhan et al. · University of Science and Technology of China; Institute of Automation, Chinese Academy of Sciences; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-c537d035c9653f1e"></a>**GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05164)* · [Paper](https://arxiv.org/abs/2612.05164)<br>
  Xiaoran Shang et al. · University of Science and Technology of China; Shanghai Jiao Tong University; Ant Group; +2 institutions
- <a id="paper-cabc6afd7c373a1a"></a>**GameSWE: Evaluating Coding Agents in Live Game Runtimes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39516)* · [Paper](https://arxiv.org/abs/2611.39516) · [Project](https://touchstone-ai-lab.github.io/bench/game-swe) · [Code](https://github.com/Touchstone-AI-Lab/Game-SWE)<br>
  Hui Shen et al. · University of Michigan; Touchstone AI; Northwestern University; +20 institutions
- <a id="paper-bbcdbbcbcf71a145"></a>**Generalization Beyond Coding: An Empirical Comparison of Coding Agents and Purpose-Built Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33016)* · [Paper](https://arxiv.org/abs/2612.33016)<br>
  Jiacheng Sang, Shicheng Liu, Marquita Ellis, Monica S. Lam · Duke University; Stanford University; IBM Research
- <a id="paper-57dbeee43ae6f5df"></a>**Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35267)* · [Paper](https://arxiv.org/abs/2612.35267) · [Project](https://llm-creativity.github.io/)<br>
  Zahra Dehghanighobadi et al. · University of Technology Nuremberg; University of Turku
- <a id="paper-672dec36a01e5e2d"></a>**GH-AWTrace: A Large-Scale Dataset of GitHub Agentic Workflow Execution Logs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06866)* · [Paper](https://arxiv.org/abs/2611.06866) · [Dataset](https://huggingface.co/datasets/jaykay9999/GHAWTrace)<br>
  Jasem Khelifi et al. · ´ETS Montreal, University of Quebec; Queen’s University; Laval university
- <a id="paper-91d968ec4261e7a8"></a>**GitHubAD: A Full-History Test Collection for Tracing Vulnerabilities to Their Fixing Commits** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.16034)* · [Paper](https://arxiv.org/abs/2612.16034) · [Dataset](https://huggingface.co/datasets/guanqun-yang/GitHubAD)<br>
  Guanqun Yang, Jiangrui Zheng, Yingming Zhou, Xueqing Liu · Stevens Institute of Technology
- <a id="paper-c8f0a1e7ad6a901d"></a>**GlobeBench: Evaluating Text-Based World Model Capabilities for Scalable Environment Simulations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22708)* · [Paper](https://arxiv.org/abs/2610.22708) · [Code](https://github.com/patronus-ai/globebench) · [Dataset](https://huggingface.co/datasets/PatronusAI/globebench)<br>
  Nicholas Saban, Charvi Bannur, Mariya Vasileva, Darshan Deshpande · Patronus AI
- <a id="paper-da39e077a2e1536b"></a>**GoodCodeBench: Evaluating Repository-Level Maintainability Agents from Real Code Reviews** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07307)* · [Paper](https://arxiv.org/abs/2612.07307) · [Code](https://github.com/PeiYangLiu/GoodCodeBench) · [Project](https://peiyangliu.github.io/GoodCodeBench/) · [Dataset](https://huggingface.co/datasets/PeiyangLiu/GoodCodeBench) · [Dataset](https://huggingface.co/datasets/PeiyangLiu/GoodCodeBench-Runs)<br>
  Peiyang Liu et al. · Peking University; Microsoft Research
- <a id="paper-fab9696656d5f991"></a>**Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02421)* · [Paper](https://arxiv.org/abs/2612.02421) · [Code](https://github.com/xiaobo-coder/green-ci-swallowed-errors)<br>
  Xiaobo Chen, Yan Mo, Sihong He · University of Massachusetts Amherst; Stevens Institute of Technology; University of Texas at Arlington
- <a id="paper-05e0692506e6950c"></a>**GTAGym: Real AAA Game Tasks Environment for Evaluation and Reinforcement Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13028)* · [Paper](https://arxiv.org/abs/2611.13028) · [Code](https://github.com/ljbro/GTAGym) · [Project](https://ljbro.github.io/GTAGym/) · [Dataset](https://huggingface.co/datasets/OpenMOSS-Team/GTAVBench)<br>
  Jiajun Chen et al. · Shanghai Innovation Institute; Fudan University
- <a id="paper-9cf7f151165bcfc3"></a>**HABIT-Bench: Evaluating Habit Induction from Longitudinal Weak Evidence in Agent Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24520)* · [Paper](https://arxiv.org/abs/2610.24520) · [Code](https://github.com/LUMIA-Group/habit-bench) · [Dataset](https://huggingface.co/datasets/hollyming/HABIT-Bench)<br>
  Junming Zhang et al. · LUMIA Lab, School of Artificial Intelligence, Shanghai Jiao Tong University; Shanghai Artificial Intelligence Laboratory; Fudan University
- <a id="paper-6016c74999b1d973"></a>**HALO: Human-Grounded Granular Evaluation of Proactive Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39086)* · [Paper](https://arxiv.org/abs/2610.39086) · [Code](https://github.com/CedricPei/HALO) · [Dataset](https://huggingface.co/datasets/CedPei/HALO-8K)<br>
  Wenqi Pei et al. · University of California, Davis; 2077AI; University of Southern California
- <a id="paper-876ab0fc07285a2e"></a>**HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01122)* · [Paper](https://arxiv.org/abs/2612.01122) · [Dataset](https://huggingface.co/datasets/conctsai/HandsoffBench)<br>
  Yuxin Chen et al. · National University of Singapore; University of Science and Technology of China; Peking University; +2 institutions
- <a id="paper-f34ad45741b405ff"></a>**Harness-Delta Attribution: Dissecting Gains From Harness Evolution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22466)* · [Paper](https://arxiv.org/abs/2610.22466) · [Code](https://github.com/Wenwen-D/HarnessDeltaAttribution) · [Project](https://wenwen-d.github.io/blog/harness-delta-attribution/)<br>
  Wenxuan Ding et al. · Amazon; New York University
- <a id="paper-d1d32082ac6a704f"></a>**Harvesting SWE Benchmarks from Wild Vibe Coding Sessions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02440)* · [Paper](https://arxiv.org/abs/2611.02440)<br>
  Ao Lu et al. · ShanghaiTech University; ByteDance, China; Shanghai AI Laboratory
- <a id="paper-50b951e98c679f9d"></a>**HEP-Ex-Bench: Evaluating Agentic Performance in High Energy Physics Experiment Data Analyses with Sealed Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28194)* · [Paper](https://arxiv.org/abs/2611.28194) · [Project](https://hep-ex-bench.github.io) · [Code](https://github.com/hep-ex-bench/hep-ex-bench)<br>
  Andrzej Novák et al. · Department of Physics, Massachusetts Institute of Technology, Cambridge, MA, USA; NSF AI Institute for Artificial Intelligence and Fundamental Interactions (IAIFI); SLAC National Accelerator Laboratory, Menlo Park, CA, USA; +2 institutions
- <a id="paper-df56407fda964bf0"></a>**HER-Bench: Can Agents Build and Evolve a Research Agent Harness?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09903)* · [Paper](https://arxiv.org/abs/2612.09903)<br>
  Haolun Li, Peixuan Han, Jiaxuan You · University of Illinois Urbana-Champaign
- <a id="paper-9075a24190c0f446"></a>**Hidden in the Picture: Can Agents Secretly Communicate Through Images?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46990)* · [Paper](https://arxiv.org/abs/2612.46990) · [Code](https://github.com/saxenarohit/hidden-in-the-picture)<br>
  Rohit Saxena, Pasquale Minervini · University of Edinburgh; Miniml.AI
- <a id="paper-7a9367ad16e43eeb"></a>**How Do Coding-Agent Harnesses Self-Evolve? An Empirical Study of Retrospective Adaptation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34938)* · [Paper](https://arxiv.org/abs/2610.34938) · [Dataset](https://zenodo.org/records/23653700)<br>
  Christoph Treude, Sebastian Baltes · Singapore Management University; Heidelberg University
- <a id="paper-134ab087cdffc3bb"></a>**How Far Is a Local Self-Adaptive Agent from Frontier Models on Scientific Code?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06859)* · [Paper](https://arxiv.org/abs/2612.06859)<br>
  Wannita Takerngsaksiri, Manya Mahajan, Scott Barnett · Applied Artificial Intelligence Initiative (A2I2), Deakin University, Melbourne, Australia
- <a id="paper-1bdab9f307e03eff"></a>**How Specific Do I Need to Be? Effects of User Query Underspecification on Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39413)* · [Paper](https://arxiv.org/abs/2610.39413)<br>
  Yi Wen et al. · University of Maryland, College Park; Texas A&M University; University of Illinois, Urbana-Champaign
- <a id="paper-172bca7fd237c4d8"></a>**How Web Research Agents Interpret User Priorities** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22989)* · [Paper](https://arxiv.org/abs/2611.22989) · [Code](https://github.com/Parisasuchdev/user_specified_priorities)<br>
  Robin Sharma, Parisa Suchdev · Independent Researcher; University of Vermont
- <a id="paper-d3835393933ca7ee"></a>**HSPR: Recovering Software-Agent Benchmark Scores via Hierarchical Posterior Inference** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24611)* · [Paper](https://arxiv.org/abs/2610.24611) · [Project](https://wanyichen06.github.io/HSPR/) · [Code](https://github.com/wanyichen06/HSPR)<br>
  Wanyi Chen et al. · Soochow University; Singapore Management University
- <a id="paper-8e919583fc15a7ec"></a>**Humans in Space: Can MLLMs Construct Human-Centric Spatial Understanding via Active Exocentric Exploration?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34149)* · [Paper](https://arxiv.org/abs/2610.34149) · [Code](https://github.com/gtc-gh/SATE-Bench)<br>
  Tianchen Guo et al. · The University of Queensland; Australian Institute for Machine Learning, Adelaide University; University of Technology Sydney; +1 institutions
- <a id="paper-6d0aa520156c58d3"></a>**ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32649)* · [Paper](https://arxiv.org/abs/2611.32649) · [Project](https://iclworld.github.io) · [Code](https://github.com/ICLWorld/ICLWorld) · [Dataset](https://huggingface.co/datasets/Aoraku/ICLWorld)<br>
  Qingle Liu et al. · Tsinghua University
- <a id="paper-4b12480992da8032"></a>**IdeaReward: Benchmarking and Training Reward Models for Research Idea Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36487)* · [Paper](https://arxiv.org/abs/2611.36487) · [Code](https://github.com/THU-KEG/IdeaReward) · [Dataset](https://huggingface.co/datasets/THU-KEG/IdeaRewardBench) · [HF Model](https://huggingface.co/THU-KEG/IdeaReward-Qwen) · [HF Model](https://huggingface.co/THU-KEG/IdeaReward-Llama)<br>
  Amy Xin et al. · Tsinghua University
- <a id="paper-2dded0516a7f401a"></a>**IdeaTaste: Do LLMs Share the Research Taste of Human Researchers?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03424)* · [Paper](https://arxiv.org/abs/2611.03424) · [Project](https://cxcscmu.github.io/IdeaTaste) · [Code](https://github.com/cxcscmu/IdeaTaste) · [Dataset](https://huggingface.co/datasets/cx-cmu/IdeaTaste)<br>
  Shanshan Zhong et al. · Carnegie Mellon University; Mohamed bin Zayed University of Artificial Intelligence
- <a id="paper-0d9aaa5fe85e309c"></a>**In Search of Lost Consistency in Dataset Distillation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.43762)* · [Paper](https://arxiv.org/abs/2612.43762) · [Project](https://namelessness5.github.io/datadistillbed/)<br>
  Dingcheng Duan et al. · UC San Diego; University of Illinois Urbana-Champaign; University of Toyama; +1 institutions
- <a id="paper-a46d73fdabb21524"></a>**Infrathon: Benchmarking Language Agents for Real-World, Long-Horizon AI Infra Optimization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11995)* · [Paper](https://arxiv.org/abs/2611.11995) · [Code](https://github.com/InfrathonX/Infrathon) · [Dataset](https://huggingface.co/datasets/Infrathon/Infrathon) · [Project](https://InfrathonX.github.io)<br>
  Zhengyu Hu et al. · University of Washington; Allen Institute for AI; University of Pennsylvania; +5 institutions
- <a id="paper-ee6cdd0f138c0c90"></a>**Interactive Visual Gym: Evaluating Visual Interaction Models with Simulated Users in Interactive Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08286)* · [Paper](https://arxiv.org/abs/2611.08286) · [Code](https://github.com/SalesforceAIResearch/Interactive-Visual-Gym) · [Project](https://interactive-visual-gym.salesforceairesearch.com)<br>
  Chenhao Zheng et al. · University of Washington; Salesforce AI Research
- <a id="paper-69d6a9490f99edc5"></a>**InteractiveWorld: A Verifiable Human-Centric Environment for Building Better Interactive MLLM Assistants** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33966)* · [Paper](https://arxiv.org/abs/2610.33966) · [Code](https://github.com/facebookresearch/InteractiveWorld) · [Project](https://meta-interactiveworld.github.io/) · [Dataset](https://github.com/facebookresearch/InteractiveWorld/tree/main/benchmark/tasks)<br>
  Qinsi Wang et al. · Meta; Duke University
- <a id="paper-9d5520dadf9c4d75"></a>**Interpreting Coding Agents Through Their Behavioral Trajectories** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17440)* · [Paper](https://arxiv.org/abs/2611.17440) · [Code](https://github.com/SWE-rebench/trajectory-analyzer) · [Dataset](https://huggingface.co/datasets/nebius/SWE-rebench-leaderboard) · [Dataset](https://huggingface.co/datasets/nebius/SWE-rebench-leaderboard-trajectories) · [Dataset](https://huggingface.co/datasets/ibragim-bad/swe_rebench_07_2026_trajectories)<br>
  Ibragim Badertdinov, Alexander Golubev · Nebius
- <a id="into-the-unknown"></a>**Into the Unknown: Benchmarking AI agents on open scientific research problems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19159)* · [Paper](https://arxiv.org/abs/2610.19159) · [Code](https://github.com/prometheus-eval/into-the-unknown) · [Project](https://prometheus-eval.github.io/into-the-unknown/viewer/) · [HF Dataset](https://huggingface.co/datasets/prometheus-eval/into-the-unknown)<br>
  Seungone Kim et al. · Carnegie Mellon University; University of Minnesota; Stanford University; +13 institutions
- <a id="paper-6c4df3fa24e47b4f"></a>**Investor's Last Exam: Can AI Agents Do Equity Investment Without Seeing the Future?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.38342)* · [Paper](https://arxiv.org/abs/2610.38342) · [Code](https://github.com/Prophetlab/Investor-Last-Exam) · [Project](https://prophet-lab.cn/benchmarks/investor-last-exam-v1) · [Dataset](https://huggingface.co/datasets/HenryJ12/InvestorLastExam)<br>
  Huangfei Jiang et al. · Prophetlab; RethinkLab; USTC; +3 institutions
- <a id="paper-44155a8b99014187"></a>**iPrefBench: A User-Centric Benchmark for Personalized Mobile Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34735)* · [Paper](https://arxiv.org/abs/2610.34735)<br>
  Yuting Ning et al. · The Ohio State University; Apple
- <a id="paper-d70edca9eafeab6e"></a>**Is Your Long-Horizon Benchmark Really Deep? Measuring and Synthesizing Depth in Terminal Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01927)* · [Paper](https://arxiv.org/abs/2611.01927) · [Code](https://github.com/AlanRosston/Depth)<br>
  Yu Jiang et al. · University of Notre Dame; IBM Research; MIT-IBM Watson AI Lab; +4 institutions
- <a id="paper-881e008c26b921bd"></a>**ITDRBench: An Agent in a China Shop** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18871)* · [Paper](https://arxiv.org/abs/2612.18871) · [Project](https://otori.ai/itdrbench)<br>
  Steven Dashevsky, Roy Hajaj, Amit Berger, Yoav Ravid · Otori AI
- <a id="paper-605714b8c1bb680f"></a>**IWIBench: Evaluating Gradient-Free Model Driven Intra-weight Injection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08647)* · [Paper](https://arxiv.org/abs/2611.08647) · [Code](https://github.com/hcltech-robotics/iwibench) · [Project](https://hcltech-robotics.github.io/iwibench/)<br>
  Chris von Csefalvay, Pranav Doma, Achyuthan Unni Krishnan, Tamás Földi · Robotics Intelligence CoE, HCLTech
- <a id="paper-250cd7331f912899"></a>**JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40844)* · [Paper](https://arxiv.org/abs/2611.40844) · [Project](https://agentmemoryworld.github.io/jarvis-bench/) · [Code](https://github.com/AgentMemoryWorld/JARVIS-Bench) · [Dataset](https://huggingface.co/datasets/WZDavid/JARVIS-Bench)<br>
  Weizhi Zhang et al. · University of Illinois Chicago; Illinois Institute of Technology; NVIDIA; +34 institutions
- <a id="paper-01623fe5218eb9ef"></a>**JockeyBench: Evaluating LLM Agents on Horse-Racing Decision-Making** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.19589)* · [Paper](https://arxiv.org/abs/2610.19589) · [Code](https://github.com/HKUST-KnowComp/JockeyBench)<br>
  Zhongwei Xie et al. · The Hong Kong University of Science and Technology; Tsy Capital Limited; Independent researcher; +1 institutions
- <a id="paper-385066b49e67ce5b"></a>**JustRUA: A Controlled Study of GPT-6 Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16009)* · [Paper](https://arxiv.org/abs/2611.16009) · [Project](https://zefanw.github.io/JustRUA) · [Code](https://github.com/ZefanW/JustRUA) · [Project](https://huggingface.co/spaces/ZefanW/robodojo-replay-explorer)<br>
  Zefan Wang et al. · Tsinghua University; ModelBest; Huazhong University of Science and Technology; +2 institutions
- <a id="paper-4f56c8d7f4c84b2b"></a>**KernelShift: Benchmarking Kernel Optimization Across Evolving Hardware** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29590)* · [Paper](https://arxiv.org/abs/2611.29590) · [Project](https://cmu-l3.github.io/kernel-shift/) · [Code](https://github.com/cmu-l3/kernel-shift) · [Dataset](https://huggingface.co/datasets/l3lab/KernelShift)<br>
  Shuaiwei Huang et al. · Carnegie Mellon University; Arm Ltd.
- <a id="paper-6cb484820246c498"></a>**Knowing That, Knowing How, Not Knowing When: Conditional Knowledge Failures in LLM Reasoning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28209)* · [Paper](https://arxiv.org/abs/2612.28209)<br>
  Yubo Li, Ramayya Krishnan, Rema Padman · Carnegie Mellon University
- <a id="paper-c4824adae163f399"></a>**Kolab: Benchmarking Human-Agent Collaboration in Long-Horizon Workflows** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21109)* · [Paper](https://arxiv.org/abs/2610.21109) · [Project](https://minnesotanlp.github.io/kolab/)<br>
  Shirley Anugrah Hayati et al. · University of Minnesota
- <a id="paper-e874cbd9fd76fe3e"></a>**Lab-Games: Evaluating Experimental Discovery in Coding Agents with Exact Mechanism Ground Truth** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.09581)* · [Paper](https://arxiv.org/abs/2612.09581) · [Code](https://github.com/xieTwim/Lab-Games) · [Dataset](https://huggingface.co/datasets/xieTwim/Lab-Games)<br>
  Shuyang Xie et al. · Harbin Institute of Technology; Fudan University
- <a id="paper-9b7d77e1468cda90"></a>**Language Models as Observers of Their Own Bias** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34280)* · [Paper](https://arxiv.org/abs/2612.34280) · [Dataset](https://huggingface.co/datasets/emilioferrara/bias-introspection)<br>
  Emilio Ferrara · Thomas Lord Department of Computer Science University of Southern California
- <a id="paper-4eab0441fa7499f4"></a>**LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.03355)* · [Paper](https://arxiv.org/abs/2612.03355) · [Code](https://github.com/timechess/LatentCommBench) · [Project](https://timechess.github.io/LatentCommBench/)<br>
  Yicheng Tao, Yitian Wang, Haotian Liu, Hongteng Xu · Gaoling School of Artificial Intelligence, Renmin University of China; Beijing Key Laboratory of Research on Large Models and Intelligent Governance; Engineering Research Center of Next-Generation Intelligent Search and Recommendation, MOE
- <a id="paper-7b5be0d40aabac26"></a>**LaunderBench: A Controlled Diagnostic of Provenance Use and Handoffs in LLM Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38579)* · [Paper](https://arxiv.org/abs/2611.38579) · [Code](https://github.com/Jiajun-Jiao/launderbench)<br>
  Jiajun Jiao, Bowen Liao, Mingqian Sun · Independent Researcher; HKUST(GZ)
- <a id="paper-b4b4884622ed33f2"></a>**Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08318)* · [Paper](https://arxiv.org/abs/2611.08318) · [Project](https://dagroup-pku.github.io/PyRUA-Lean/RSIJudge/)<br>
  Wenbo Huang et al. · Peking University; National University of Singapore
- <a id="paper-2f1aa49aeba545c1"></a>**Legal Research Bench: Measuring End-to-End Reliability in Long-Horizon Legal Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.00609)* · [Paper](https://arxiv.org/abs/2610.00609) · [Code](https://github.com/vals-ai/legal-research-bench)<br>
  Katrina Drozdov, Oliver Chen, Langston Nashold, Rayan Krishnan · Vals AI
- <a id="paper-9e90a242ebe16adc"></a>**Length Is Cheap, Competition Is Not: Attention Predicts Context Rot in Retrieval** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04169)* · [Paper](https://arxiv.org/abs/2611.04169) · [Code](https://github.com/yliusci/length-is-cheap) · [Dataset](https://huggingface.co/datasets/yliusci/length-is-cheap)<br>
  Yinuo Liu · University of California San Diego
- <a id="paper-979463277edcf993"></a>**LifeSearch: Benchmarking Deep Research Agents for Real-World Life and Productivity** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18092)* · [Paper](https://arxiv.org/abs/2610.18092)<br>
  Yibo Wang et al. · LLM Department, Tencent
- <a id="paper-812725746455505f"></a>**LINEAGE: A Benchmark for Empirical Lineage Retrieval in AI Scientific Literature** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25845)* · [Paper](https://arxiv.org/abs/2611.25845)<br>
  Pangjing Wu, Xu Yuan, Wenqi Fan, Qing Li · The Hong Kong Polytechnic University
- <a id="paper-9fbf554457c7a53d"></a>**LiveCraft: Benchmarking Long-Horizon Visual Agents in Real-Time Open Worlds** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.40397)* · [Paper](https://arxiv.org/abs/2611.40397) · [Project](https://livecraft-benchmark.github.io/) · [Code](https://github.com/livecraft-benchmark/livecraft) · [Dataset](https://huggingface.co/datasets/livecraft-benchmark/livecraft-maps)<br>
  Chengxing Xie et al. · The Conversational AI (CoAI) Group, Tsinghua University; Ant Group
- <a id="paper-3a4680ba0ef622cf"></a>**LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34691)* · [Paper](https://arxiv.org/abs/2612.34691) · [Code](https://github.com/ShuqiLu/LiveGeneBench) · [Dataset](https://huggingface.co/datasets/shuqi/LiveGeneBench) · [Project](https://shuqilu.github.io/LiveGeneBench/)<br>
  Shuqi Lu et al. · Beijing Academy of Artificial Intelligence, Beijing, 100084, China; Renmin University of China; State Key Laboratory of Multimedia Information Processing, School of Computer Science, Peking University, Beijing, 100871, China; +2 institutions
- <a id="paper-53e3f761f6a0e8c3"></a>**LiveMACE: Process-Aware Evaluation of LLM Agent Capabilities in Evolving Markets** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.09872)* · [Paper](https://arxiv.org/abs/2610.09872) · [Code](https://github.com/RaymondVoldemortFu/LiveMACE)<br>
  Jun Zhao et al. · National University of Singapore; Fudan University; The University of Sydney
- <a id="paper-b3ca16a1bb4e68fd"></a>**LLMs Don't Know What They Know: Benchmarking Temporal Self-Knowledge for Financial Backtesting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06808)* · [Paper](https://arxiv.org/abs/2611.06808)<br>
  Lingfei Qian et al. · The Fin AI; University of Manchester; Mohamed bin Zayed University of Artificial Intelligence; +3 institutions
- <a id="paper-89c9f55a4e2b48ff"></a>**LOB-Impact Benchmark: Emergent Market Impact in Generative Limit Order Book Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27100)* · [Paper](https://arxiv.org/abs/2610.27100) · [Code](https://github.com/george-nigmatulin/lob_impact)<br>
  George Nigmatulin et al. · British Open-ended Learning and Discovery Lab (BOLD); University of Oxford; University of California Los Angeles; +1 institutions
- <a id="paper-8da58b136e5d8a75"></a>**LongBanana: An Expert-Verified Benchmark for Long-Context Multi-Reference Image Synthesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06856)* · [Paper](https://arxiv.org/abs/2611.06856) · [Project](https://long-banana.com/) · [Code](https://github.com/TIGER-AI-Lab/LongBanana) · [Dataset](https://huggingface.co/datasets/Kwai-Kolors/LongBanana)<br>
  Haoxiang Cao et al. · South China Normal University; University of British Columbia; Vector Institute; +8 institutions
- <a id="paper-8a7ed6a887a27496"></a>**Longtail-SWE: High-Quality SWE Tasks for Underrepresented Languages** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10304)* · [Paper](https://arxiv.org/abs/2611.10304) · [Code](https://github.com/SWE-rebench/LongTail-SWE)<br>
  Vladimir Dobrovolskii, Ibragim Badertdinov, Alexander Golubev · Nebius
- <a id="paper-13ed82c5594e6990"></a>**LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36088)* · [Paper](https://arxiv.org/abs/2611.36088) · [Code](https://github.com/NJU-LINK/LongWM-Bench) · [Project](https://nju-link.github.io/LongWM-Bench/)<br>
  Jiaming Wang et al. · NJU; Alibaba ATH; CASIA; +1 institutions
- <a id="paper-ae4dcdb7e2625d3e"></a>**Lost in the Hallway: Benchmarking Persistent Spatial Memory Across Revisits** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.21485)* · [Paper](https://arxiv.org/abs/2611.21485)<br>
  Henry Zheng et al. · Tsinghua University; PICO; ByteDance
- <a id="paper-7e3b4d32113c6db1"></a>**Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33145)* · [Paper](https://arxiv.org/abs/2611.33145) · [Project](https://dyfcalid.github.io/Lost-on-Campus/) · [Code](https://github.com/dyfcalid/Lost-on-Campus) · [Dataset](https://huggingface.co/datasets/lost-on-campus-project/lost-on-campus)<br>
  Zehan Zheng et al. · Johns Hopkins University; University of Virginia; Stanford University; +1 institutions
- <a id="paper-c8a04fbfa85f3723"></a>**MapNavBench: Diagnosing Navigation with Vision-Language Models under Map-to-World Gaps** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45578)* · [Paper](https://arxiv.org/abs/2612.45578) · [Project](https://muxin-zhou.github.io/MapNavBench) · [Code](https://github.com/muxin-zhou/MapNavBench)<br>
  Muxin Zhou, Lechen Zhang, Dezhen Song · Mohamed bin Zayed University of Artificial Intelligence (MBZUAI)
- <a id="paper-b560ecb2f18c8ee6"></a>**Markdown Is Not a Firewall: four coding agents, one rules file, four boundaries** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27112)* · [Paper](https://arxiv.org/abs/2611.27112)<br>
  Sandeep Dhuri · Independent Researcher, New Jersey, USA
- <a id="paper-5063acef47bf9096"></a>**MarrBench: Can Multimodal Agents Solve Classic Vision Tasks?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38006)* · [Paper](https://arxiv.org/abs/2611.38006) · [Code](https://github.com/OceanMind-Lab/MarrBench) · [Dataset](https://huggingface.co/datasets/OceanMind-Lab/MarrBench)<br>
  Jiaqi Tang et al. · The Hong Kong University of Science and Technology; Zhejiang University; Northwestern Polytechnical University; +3 institutions
- <a id="paper-ec43e2f0d531e826"></a>**Measure First: The Noise Floor of an Autonomous Research Loop Dominates Its Accept Rule** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.36359)* · [Paper](https://arxiv.org/abs/2612.36359)<br>
  Brian Jalaian, Venkat R. Dasari · Department of Computer Science, University of West Florida; DEVCOM Army Research Laboratory
- <a id="paper-96197faf377be404"></a>**Measuring AI Agents as Teammates with Collaborative Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02633)* · [Paper](https://arxiv.org/abs/2611.02633) · [Code](https://github.com/zou-group/collaborative-intelligence) · [Project](https://zou-group.github.io/collaborative-intelligence/)<br>
  Sean Wu et al. · Stanford University; MIT; University of Oxford
- <a id="paper-b9c8ef732897ca34"></a>**Measuring and Teaching Language Model Agents to Act on Delayed Consequences** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28158)* · [Paper](https://arxiv.org/abs/2611.28158) · [Project](https://oroagents.com/benchmarks/smb-bench) · [Dataset](https://huggingface.co/datasets/oro-agents/smb-bench) · [Code](https://github.com/ORO-AI/smb-bench)<br>
  Shardul Bansal, Seth Schilbe, Jarrod Barnes · Oro AI
- <a id="paper-3e2f7d66bd2b56f2"></a>**Measuring Answer-Gate Selection in Multimodal Self-Training: Held-Out Accuracy on Generated Counting Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35051)* · [Paper](https://arxiv.org/abs/2611.35051) · [Code](https://github.com/MENGZHEGENG/vision-agent-interventional-audit)<br>
  Mengzhe Geng, Guanqi Zhu, Yehui Tang, Xin Chen · National Research Council Canada; Independent Researcher; Imperial College London; +1 institutions
- <a id="paper-f7d4c7fc8449dcf5"></a>**Measuring progress in embodied AI for autonomous scientific experimentation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35038)* · [Paper](https://arxiv.org/abs/2612.35038) · [Project](https://csu-jpg.github.io/LabAtlas.github.io/) · [Code](https://github.com/CSU-JPG/LabAtlas)<br>
  Yuming Fu et al. · Central South University; University of Washington; Ludwig Maximilian University of Munich; +3 institutions
- <a id="paper-5ee3a53cdf766fea"></a>**MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32172)* · [Paper](https://arxiv.org/abs/2611.32172) · [Project](https://tech.ysjf.com/mediastormbench/) · [Code](https://github.com/MediaStorm-Tech/MediaStormBench) · [Dataset](https://huggingface.co/datasets/mediatech-tech/MediaStormBench)<br>
  Ming Ma et al. · UCAS; NTU; SJTU; +3 institutions
- <a id="paper-2fed6cff313b936b"></a>**MedSWE-Bench: A Benchmark for Biomedical Software Engineering Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01540)* · [Paper](https://arxiv.org/abs/2612.01540)<br>
  ZhaoYang Zhu et al. · Ant Healthcare, Ant Group
- <a id="paper-173b51674c0cf288"></a>**MemInStream: Memorizing or Merely Recognizing? Rethinking Streaming Video Memory Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.15640)* · [Paper](https://arxiv.org/abs/2611.15640) · [Project](https://hkust-longgroup.github.io/MemInStream) · [Code](https://github.com/HKUST-LongGroup/MemInStream) · [Dataset](https://huggingface.co/datasets/zizi32/MemInStream)<br>
  Zhenqi He et al. · HKUST; CUHK; Huawei Research; +1 institutions
- <a id="paper-e12b20ec47e5960e"></a>**MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35130)* · [Paper](https://arxiv.org/abs/2612.35130)<br>
  Yi Ren et al. · School of Integrated Circuits, Peking University; Kando AI; HKUST
- <a id="paper-94e2ace4121fdad4"></a>**Metamorphic and Reference-Free Evaluation of a Hybrid LLM Causal Discovery Pipeline on Alzheimer's Cohorts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.14201)* · [Paper](https://arxiv.org/abs/2612.14201)<br>
  Vaishnavi Jadhav, Wenrui Hao, Lu Cheng · University of Illinois Chicago; Pennsylvania State University
- <a id="paper-3105adcb91ca0f5a"></a>**MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17347)* · [Paper](https://arxiv.org/abs/2612.17347)<br>
  Kartik Narayan et al. · Johns Hopkins University; Apple
- <a id="paper-d04b66264f84df61"></a>**Mighty Models, Terrible Teammates** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01514)* · [Paper](https://arxiv.org/abs/2612.01514) · [Project](https://gkaissis.github.io/mighty-models-terrible-teammates/) · [Code](https://github.com/gkaissis/mighty-models-terrible-teammates) · [Dataset](https://huggingface.co/datasets/gkaissis/mighty-models-terrible-teammates)<br>
  George Kaissis, Florian A. Hölzl · Hasso-Plattner Institute
- <a id="paper-ff6e95929e038c32"></a>**Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.19105)* · [Paper](https://arxiv.org/abs/2612.19105)<br>
  Wenxu Jia et al. · Meituan; Zhejiang University
- <a id="paper-b4748dcf13b9fda4"></a>**Mind2Act World: A Diagnostic Benchmark for Embodied Mind, Physical Action, and Mind-Action Composition in Robotic Manipulation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26444)* · [Paper](https://arxiv.org/abs/2611.26444) · [Code](https://github.com/Mind2Act/Mind2Act_World) · [Project](https://mind2act-world.com/) · [Dataset](https://huggingface.co/datasets/Mind2Act-World/mind2act-train)<br>
  Yuzhi Huang et al. · THU; UCam; Oxford; +13 institutions
- <a id="paper-13b1576ff71d9ec3"></a>**MineralExp: Benchmarking LLM Agents for Experimental Design in Real-World Mineral Exploration** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17931)* · [Paper](https://arxiv.org/abs/2611.17931) · [Code](https://github.com/wangbing1416/MineralExp) · [Project](https://wangbing1416.github.io/projects/mineralexp)<br>
  Bing Wang et al. · College of Computer Science and Technology, and Key Laboratory of Symbolic Computation and Knowledge Engineering of the MoE, Jilin University; State Key Laboratory of Geological Processes and Mineral Resources, Frontiers Science Center for Deep-time Digital Earth, School of Earth Science and Resources, China University of Geosciences (Beijing)
- <a id="paper-764eded68fba6677"></a>**MirageBench: When Does Lagged Causal Discovery Survive Latent Confounding?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29138)* · [Paper](https://arxiv.org/abs/2612.29138) · [Code](https://github.com/yutong-xia/miragebench)<br>
  Yutong Xia, See-Kiong Ng, Roger Zimmermann · National University of Singapore
- <a id="paper-6cf461ac0299ea0d"></a>**MMDM: Measuring Massive Multitask Decision Making** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14309)* · [Paper](https://arxiv.org/abs/2611.14309) · [Project](https://mmdm-benchmark.github.io/) · [Code](https://github.com/mmdm-benchmark/mmdm) · [Dataset](https://huggingface.co/datasets/shenjunhao/mmdm)<br>
  Junhao Shen et al. · The Chinese University of Hong Kong; Hong Kong University of Science and Technology; LIGHTSPEED; +1 institutions
- <a id="paper-d413c98db0f6141e"></a>**MMEnterprise-Bench: Evaluating Enterprise Agents over Evolving Multimodal Records** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27911)* · [Paper](https://arxiv.org/abs/2610.27911) · [Project](https://mlvlab.github.io/MMEnterprise-Bench/) · [Code](https://github.com/mlvlab/MMEnterprise-Bench)<br>
  Seohyun Lee et al. · KAIST; Korea University
- <a id="paper-aa059e79208dfb82"></a>**MMPostTrainBench: Benchmarking Autonomous Research for Multimodal Post-Training** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.05398)* · [Paper](https://arxiv.org/abs/2610.05398) · [Code](https://github.com/sod1010/MMPostTrainBench)<br>
  Yuxin Liu et al. · University of Science and Technology of China; Alibaba Token Hub, Alibaba Group; University of the Chinese Academy of Sciences; +2 institutions
- <a id="paper-8c67ebfbd40c3cc1"></a>**MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.46914)* · [Paper](https://arxiv.org/abs/2612.46914) · [Code](https://github.com/adi271213/mnembound)<br>
  Aditya Jain, Anmol Pandey, Liang Chen · University of Warwick; University of Hertfordshire
- <a id="paper-583519ff11ee292e"></a>**Monitor Accuracy Isn't the Answer: A Decision-Value Framework for Evaluating AI Agent Restart Monitors** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36544)* · [Paper](https://arxiv.org/abs/2610.36544)<br>
  Siddharth Jain, Venkat N Vedam · Intuit
- <a id="paper-b715b2affb8796e9"></a>**More Agents, More Samples, or More Thinking? Untangling Coordination, Ensembling, and Test-Time Compute in Multi-Agent LLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17610)* · [Paper](https://arxiv.org/abs/2611.17610) · [Code](https://github.com/mahmoudsajjadi/pace)<br>
  Seyed Mahmoud Sajjadi Mohammadabadi · University of Nevada, Reno
- <a id="paper-83fe490d9dc23ecb"></a>**More Rules, Longer Lists? Benchmarking Self-Evolving Agents on a Hidden-Rule Curriculum** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40758)* · [Paper](https://arxiv.org/abs/2610.40758) · [Code](https://github.com/yausankit/clr-bench)<br>
  Chenjie Qiu et al. · Singapore Management University; Guangdong University of Technology
- <a id="paper-2b317a62d713570d"></a>**Moving Generality from Model to Modeler: LLM Agents for PHM on a Deployment-Style Benchmark** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25252)* · [Paper](https://arxiv.org/abs/2611.25252) · [Code](https://github.com/JialingRichard/nextunit-bench)<br>
  Zhenling Chen, Zhiguo Zeng, Anne Barros · Laboratoire G´enie Industriel; CentraleSup´elec; Universit´e Paris-Saclay; +1 institutions
- <a id="paper-b53fb85464d40daf"></a>**MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.20369)* · [Paper](https://arxiv.org/abs/2612.20369) · [Project](https://dengzhe-hou.github.io/Model-Space-Programming/) · [Code](https://github.com/dengzhe-hou/Model-Space-Programming) · [Dataset](https://huggingface.co/datasets/dengzhe-hou/Model-Space-Programming)<br>
  Dengzhe Hou, Kazunori D Yamada · Graduate School of Information Sciences, Tohoku Uni- versity; Unprecedented-scale Data Analytics Center, To- hoku University
- <a id="paper-b20b03cdb937ed92"></a>**MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37957)* · [Paper](https://arxiv.org/abs/2611.37957) · [Code](https://github.com/google-deepmind/MultiVerse) · [Project](https://multiverse-benchmark.com) · [Dataset](https://huggingface.co/datasets/google/MultiVerse)<br>
  Sohee Yang et al. · Google DeepMind; Google; UCL; +2 institutions
- <a id="paper-2dc5130df4849057"></a>**NetHack+: A Configurable Environment for Long-Horizon Agent Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.06161)* · [Paper](https://arxiv.org/abs/2612.06161) · [Code](https://github.com/liujonathan24/NetHack-hub)<br>
  Jonathan Liu, Alex L. Zhang, Seth Karten · Princeton University; Prime Intellect; MIT
- <a id="d03"></a>**NewtonBench: Benchmarking Generalizable Scientific Law Discovery in LLM Agents** · *[ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a0e1c2c40fc245b5fe7251ea33fbb045-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2510.07172) · [Code](https://github.com/HKUST-KnowComp/NewtonBench)<br>
  Tianshi Zheng et al. · HKUST; NVIDIA
- <a id="paper-2b6b0ea42fe13cb4"></a>**NexSight: Verifiable Tasks for Fine-Grained Agentic Long-Video Understanding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22790)* · [Paper](https://arxiv.org/abs/2611.22790)<br>
  Tianci Xie, Li Chen, Pinxue Guo, Rui Zheng · Zhejiang University; Tongji University; Shanghai Qiji Zhifeng Co., Ltd.
- <a id="paper-ead0f9e413c04550"></a>**NL2Repo-Pro: Benchmarking Multilingual Production-Scale Library Development Feature by Feature** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38050)* · [Paper](https://arxiv.org/abs/2611.38050) · [Code](https://github.com/TokenWave-AI/NL2Repo-Pro) · [Project](https://tokenwave-ai.github.io/NL2Repo-Pro/) · [Dataset](https://huggingface.co/datasets/Tokenwave-AI/NL2Repo-Pro)<br>
  Heli Qi et al. · TokenWave AI; Waseda University; The University of Tokyo; +7 institutions
- <a id="paper-7387918ad74d1502"></a>**Novel or Not? PatEx-Gym: Agentic Prior-Art Search for Novelty Assessment in Patent Examination** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33503)* · [Paper](https://arxiv.org/abs/2610.33503) · [Code](https://github.com/AIforIP/PatEx-Gym) · [Dataset](https://github.com/AIforIP/PatEx-Gym/tree/main/bench)<br>
  Qiyao Wang et al. · Shenzhen Institute of Advanced Technology, Chinese Academy of Sciences; University of Chinese Academy of Sciences; Dalian University of Technology; +1 institutions
- <a id="paper-4090c8c18813ea7e"></a>**NPCBench: A Clinical Apprenticeship Benchmark for Multimodal Care-Pathway Reasoning in Nasopharyngeal Carcinoma** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08369)* · [Paper](https://arxiv.org/abs/2611.08369) · [Code](https://github.com/pidneuralode/NPCBench) · [Dataset](https://huggingface.co/datasets/pengkaiScience/NPCBench)<br>
  Pengkai Wang et al. · The Hong Kong Polytechnic University; infix.ai; Sun Yat-sen University; +2 institutions
- <a id="paper-e80cfcba6f258f7f"></a>**Omni Agents' Last Exam** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.48994)* · [Paper](https://arxiv.org/abs/2612.48994) · [Project](https://nju-link.github.io/OmniALE) · [Code](https://github.com/NJU-LINK/OmniALE)<br>
  Jiahao Wang et al. · NJU-LINK Lab, Nanjing University; Alibaba Token Hub, Alibaba Group
- <a id="paper-bb7d9b7ecb69c850"></a>**On Evaluating User Simulators for Interactive Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24892)* · [Paper](https://arxiv.org/abs/2611.24892) · [Project](https://hengguangzhou.github.io/on-evaluating-user-simulators/)<br>
  Hengguang Zhou et al. · UCLA; Arena
- <a id="paper-12a4904af7aa0825"></a>**On Open-Ended Information Seeking for Information Elicitation Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.07509)* · [Paper](https://arxiv.org/abs/2610.07509) · [Code](https://github.com/infosenselab/open-elicitation) · [Dataset](https://huggingface.co/datasets/infosense/open-elicitation-trajectories)<br>
  Victor De Lima, Grace Hui Yang · Georgetown University
- <a id="paper-03406ae2f3bae7d2"></a>**On the Fragility of Tasks under Composition: Implicit Budgeting in Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27190)* · [Paper](https://arxiv.org/abs/2610.27190) · [Project](https://chenpanli.github.io/fragility) · [Code](https://github.com/chenpanli/fragility)<br>
  Chenpan Li et al. · TU Munich; MIT CSAIL
- <a id="paper-9b4963f72ed4f821"></a>**On the Opportunities and Challenges of Prefill-to-Autoregressive Cross-Model Transfer** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06976)* · [Paper](https://arxiv.org/abs/2611.06976) · [Project](https://github.com/zhenyi4/platour)<br>
  Zhenyi Shen et al. · King’s College London; Tencent Youtu Lab; National Physical Laboratory
- <a id="paper-710ae15ca6567af7"></a>**One2multi Learning** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.35696)* · [Paper](https://arxiv.org/abs/2611.35696) · [Code](https://github.com/t1anhen9/one2multi-learning) · [Dataset](https://huggingface.co/datasets/hengtian/one2multi-training)<br>
  Heng Tian et al. · Guangdong Institute of Intelligence Science and Technology; School of Remote Sensing Science and Technology, Sun Yat-sen University; Faculty of Applied Sciences, Macao Polytechnic University
- <a id="paper-4131f32dcc0451ab"></a>**OpenFrontiers: A Collection of Open Research Problems and a Benchmark for Scientific Rediscovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37739)* · [Paper](https://arxiv.org/abs/2610.37739)<br>
  Jiarui Yao, Ruida Wang, Tong Zhang · University of Illinois Urbana-Champaign
- <a id="paper-66b145f6e3bd0ff2"></a>**Openhagen Worlds: Calibrated Environments for Measuring and Training Scientific Discovery Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24711)* · [Paper](https://arxiv.org/abs/2611.24711) · [Project](https://eval.openhagen.ai/) · [Dataset](https://arxiv.org/src/2611.24711v1/anc/README.md)<br>
  Alexander Boesgaard Lorup · Openhagen
- <a id="paper-0a34781ae8f17707"></a>**OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18501)* · [Paper](https://arxiv.org/abs/2612.18501) · [Project](https://openrsi.foundation/openrsi-physics/) · [Code](https://github.com/OpenRSI-Foundation/openphysics-bench) · [Dataset](https://huggingface.co/datasets/OpenPhysics-Bench/openphysics-bench)<br>
  Yixiong Chen et al. · Johns Hopkins University; University of California San Diego; Stanford University; +35 institutions
- <a id="paper-5a53c3bdb60bfc08"></a>**OpenProblemBench: Benchmarking AI on Open Problems in the Foundational Theoretical Sciences** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.11118)* · [Paper](https://arxiv.org/abs/2610.11118)<br>
  Zhiyi Li et al. · Department of Modern Physics, University of Science and Technology of China, Hefei, Anhui 230026, China; CAS Key Laboratory of Theoretical Physics, Institute of Theoretical Physics, Chinese Academy of Sciences, Beijing 100190, China; Hefei National Laboratory, University of Science and Technology of China, Hefei 230088, China; +3 institutions
- <a id="paper-f72aa547ce5095af"></a>**OpenProblemBench: Counterexample Benchmarking LLMs on Constructing Refutations for Frontier Mathematical Conjectures** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.38824)* · [Paper](https://arxiv.org/abs/2612.38824) · [Dataset](https://huggingface.co/datasets/ontovira/OpenProblemBench-Counterexample) · [HF Model](https://huggingface.co/ontovira/Gewu-W)<br>
  Tianning Xiao et al. · Hefei National Laboratory, University of Science and Technology of China; Hefei Na- tional Research Center for Physical Sciences at the Microscale and School of Physical Sciences, University of Science and Technology of China; Department of Modern Physics, Univer- sity of Science and Technology of China; +2 institutions
- <a id="paper-bc9b70a35a8d90a3"></a>**OpenSocialJax: Evaluating Social Adaptation in Sequential Social Dilemmas with Open-Ended Environmental Dynamics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.13710)* · [Paper](https://arxiv.org/abs/2610.13710) · [Code](https://github.com/cooperativex/OpenSocialJax)<br>
  Zihao Guo, Meng Fang, Joel Z. Leibo, Yali Du · King’s College London; University of Liverpool; The Alan Turing Institute; +1 institutions
- <a id="paper-266ec298fa264a25"></a>**OpticsLab: Can LLM Agents Run Laboratory Experiments?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13082)* · [Paper](https://arxiv.org/abs/2612.13082) · [Code](https://github.com/qhjqhj00/OpticsLab)<br>
  Hongjin Qian et al. · Beijing Academy of Artificial Intelligence; Kansas State University; Renmin University of China
- <a id="paper-5d861400b2f29a95"></a>**OR-License: Evaluating LLM Agents as Real-World Operations Research Practitioners** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.24087)* · [Paper](https://arxiv.org/abs/2610.24087) · [Code](https://github.com/NineAbyss/OR-License) · [Dataset](https://huggingface.co/datasets/OR-License/OR-License)<br>
  Peisong Wang et al. · HKUST-GZ; HKU; Qingzhi Optimization (Jinan) Information Technology Co., Ltd.; +6 institutions
- <a id="paper-52142e77b878dee9"></a>**ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.04464)* · [Paper](https://arxiv.org/abs/2612.04464)<br>
  ORGWorld Team et al. · SecondAct; Shanghai Artificial Intelligence Laboratory; University of Macau; +6 institutions
- <a id="paper-1dfaec3ec05c5815"></a>**OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34232)* · [Paper](https://arxiv.org/abs/2611.34232) · [Project](https://os-copilot.github.io/OS-Omni-Home/) · [Code](https://github.com/OS-Copilot/OS-Omni) · [Dataset](https://huggingface.co/datasets/Cloudriver/OS-Omni-VM/tree/main)<br>
  Hui Shen et al. · UMich; Touchstone AI; UPenn; +19 institutions
- <a id="paper-91dbdd68f0e7c257"></a>**Out of Book: Predicting Human Chess Moves When Opening Theory Disappears** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07598)* · [Paper](https://arxiv.org/abs/2612.07598)<br>
  Maria Rigaki, Sebastian Garcia · Department of Computer Science, Faculty of Electrical Engineering, Czech Technical University in Prague
- <a id="paper-84ce8b5bb16261b9"></a>**OutfitterBench: Evaluating LLM Agents on Long-Horizon Resource Allocation and Commitment Coordination** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17933)* · [Paper](https://arxiv.org/abs/2611.17933) · [Code](https://github.com/adminblackjack/OutfitterBench)<br>
  Jie Huang et al. · Harbin Institute of Technology; Independent Researcher; Peking University; +1 institutions
- <a id="paper-2277eedbe7475fac"></a>**OWE-Bench: A long-horizon benchmark for measuring real-world engineering** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30017)* · [Paper](https://arxiv.org/abs/2611.30017) · [Code](https://github.com/Mercor-Intelligence/OpenWorldEngineer) · [Dataset](https://huggingface.co/datasets/mercor/OpenWorldEngineer) · [Project](https://openworldengineer.mercor.com/)<br>
  Jacob Cole et al. · Mercor
- <a id="paper-b50b86e0972e0b67"></a>**PAPERBENCHX: Can AI Reproduce Science Across Disciplines?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.39744)* · [Paper](https://arxiv.org/abs/2610.39744) · [Code](https://github.com/UniPat-AI/PaperBenchX)<br>
  UniPat AI · UniPat AI; Peking University
- <a id="paper-f99b7ad173e24ad2"></a>**PaperScorer: How Predictable Is Paper Acceptance?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.31791)* · [Paper](https://arxiv.org/abs/2610.31791) · [Project](https://sachinkonan.github.io/PaperScorer.html) · [Code](https://github.com/zlab-princeton/PaperScorer)<br>
  Sachin Konan, Jonathan Liu, Zhuang Liu · Princeton University
- <a id="paper-86045855267404ca"></a>**ParetoRSI-Gym: Can AI Agents Improve Language Models Across Multiple Domains?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34386)* · [Paper](https://arxiv.org/abs/2610.34386) · [Code](https://github.com/haojinw0027/ParetoRSI-GYM)<br>
  Haojin Wang et al. · University of Illinois Urbana-Champaign; University of California, Berkeley; The Ohio State University; +2 institutions
- <a id="paper-57f21fa4cdc91e03"></a>**PatchlessBench: Can Coding Agents Spot High-Severity Fixes Inside the Patchless Window?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13924)* · [Paper](https://arxiv.org/abs/2612.13924)<br>
  Liav Eitan, Amit Berger, Lilach Saban, Roy Hajaj · Otori AI
- <a id="paper-dac482553e627940"></a>**PersonaCUABench: Benchmarking Computer-Use Agents Serving Diverse Personas** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22990)* · [Paper](https://arxiv.org/abs/2610.22990) · [Code](https://github.com/MatrAIx-ai/PersonaCUABench)<br>
  Haoming Li et al. · The University of Texas at Dallas; University of Southern California; Carnegie Mellon University; +14 institutions
- <a id="paper-b06aae37d2f5f724"></a>**Phantom Success, Silent Failure: Auditing the Success Checkers of Simulated Manipulation Benchmarks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25179)* · [Paper](https://arxiv.org/abs/2611.25179)<br>
  Zirui Song et al. · Mohamed bin Zayed University of Artificial Intelligence; Peking University
- <a id="paper-d9aa6f0fc9ffad93"></a>**PhyCoVE: Benchmarking Physical Counterfactual Video Editing across Diverse Material Dynamics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29184)* · [Paper](https://arxiv.org/abs/2611.29184) · [Code](https://github.com/Hammour-steak/PhyCoVE) · [Project](https://phycove.github.io) · [Dataset](https://huggingface.co/datasets/ccmoony/PhyCoVE)<br>
  Conghan Yue et al. · Institute of Trustworthy Embodied AI, Fudan University
- <a id="paper-b09a9883e4f7eccb"></a>**PhyRubric: Rubric-Grounded Diagnostic Evaluation of Physical Commonsense in Text-to-Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13576)* · [Paper](https://arxiv.org/abs/2611.13576) · [Code](https://github.com/chenyil6/phyRubric) · [Dataset](https://huggingface.co/datasets/kittyhy/PhyRubric-Bench) · [Dataset](https://huggingface.co/datasets/kittyhy/PhyRubric-Train) · [HF Model](https://huggingface.co/kittyhy/PhyRubric-Judge)<br>
  Huiyi Chen et al. · Department of Computer Science, University of Illinois Chicago
- <a id="paper-d5ed2c91e0412d25"></a>**Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.50975)* · [Paper](https://arxiv.org/abs/2612.50975) · [Project](https://github.com/SAIL-Research-Lab/RSI-Gym)<br>
  Fan Yang et al. · Shanghai Jiao Tong University; Pegasus AI; UC Berkeley; +7 institutions
- <a id="paper-fe848bb060a74522"></a>**Playground Platform: Exploring Verification Stacks for Agentic Science in the Wild** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10165)* · [Paper](https://arxiv.org/abs/2612.10165)<br>
  Shigang Ou, Mingjun Xu, Linfeng Zhang, Tianhan Zhang · Beijing National Laboratory for Condensed Matter Physics, Institute of Physics, Chinese Academy of Sciences; School of Physical Sciences, University of Chinese Academy of Sciences; DP Technology; +3 institutions
- <a id="paper-3bff6cf8ba8d4359"></a>**PostTrainBench-Pro: How Well Can AI Agents Post-Train Domain-Level Capabilities under Controlled Compute?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33171)* · [Paper](https://arxiv.org/abs/2612.33171) · [Code](https://github.com/jiaruixuan/PostTrainBench-Pro) · [Project](https://posttrainbenchpro.github.io/)<br>
  Zhengxiang Cheng, Ruixuan Jia, Yuanning Feng, Yongchao Chen · College of AI, Tsinghua University; Huazhong University of Science and Technology
- <a id="paper-0d36244bb44988af"></a>**Pre-Registered Genesis Accounting for Recursive Self-Improvement: First Audited Operator-Genesis Events in a Physics-Discovery Runtime** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14843)* · [Paper](https://arxiv.org/abs/2610.14843)<br>
  Wenbin Mao, Pei Zou · HoomanBio AI Lab, Huaman Biotechnology (Beijing) Co., Ltd.
- <a id="paper-476e87c36ff94c5c"></a>**Predictive Credit: Measuring What Scientific Explanations Add to Experimental Forecasts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.00314)* · [Paper](https://arxiv.org/abs/2610.00314)<br>
  Jingjie Ning, Xueqi Li, Yibo Kong, Dongting Li · Carnegie Mellon University; Tsinghua University
- <a id="paper-1737f4d4ab95554f"></a>**PreMortem: Predicting the Payoff of Agentic Code Changes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21234)* · [Paper](https://arxiv.org/abs/2612.21234)<br>
  Shrey Pandit et al. · Salesforce AI Research
- <a id="paper-faf6b8a23301356d"></a>**PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02018)* · [Paper](https://arxiv.org/abs/2612.02018) · [Project](https://previsworld.github.io) · [Code](https://github.com/PrevisWorld/PrevisWorld) · [Dataset](https://huggingface.co/datasets/PrevisWorld/PrevisWorld)<br>
  Chenxing Jiang et al. · Alibaba Token Hub, Alibaba Group
- <a id="paper-4bea4e80a0b34b82"></a>**PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31262)* · [Paper](https://arxiv.org/abs/2612.31262) · [Code](https://github.com/evolvent-ai/PrimePCB) · [Dataset](https://huggingface.co/datasets/EvolventAI/PrimePCB)<br>
  Shangxu Ren et al. · Evolvent AI Research Team; University of Cambridge; National University of Singapore; +2 institutions
- <a id="paper-ab01dca2509324f4"></a>**ProbTraj: Benchmarking and Post-Training for Probabilistic Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12443)* · [Paper](https://arxiv.org/abs/2612.12443)<br>
  Yichen Guo et al. · Nanyang Technological University; University of Toronto; Vela Team
- <a id="paper-5eeba7d70c541e13"></a>**ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.33947)* · [Paper](https://arxiv.org/abs/2612.33947) · [Project](https://lab.einsia.ai/programbench-pro/) · [Code](https://github.com/Einsia/ProgramBench-Pro) · [Dataset](https://huggingface.co/datasets/Einsia/ProgramBench-Pro)<br>
  Deyao Hong et al. · THU; PKU; RUC; +9 institutions
- <a id="paper-0dc248d7959132be"></a>**PROPS: Can Visual Generators Keep the Current Look of a Prop?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29665)* · [Paper](https://arxiv.org/abs/2611.29665) · [Project](https://haoxiangzhao12138.github.io/PROPS/) · [Code](https://github.com/haoxiangzhao12138/PROPS) · [Dataset](https://huggingface.co/datasets/CUDAOUTOFMEMORY/PROPS-Benchmark) · [Dataset](https://huggingface.co/datasets/CUDAOUTOFMEMORY/PROPS-Train)<br>
  Xiangzhao Hao et al. · Shanghai Jiao Tong University; Shanghai Innovation Institute; Fudan University; +3 institutions
- <a id="paper-66f625440c3eb206"></a>**PunctumOmni: An Evidence-Centric Audiovisual Question Answering Dataset for Temporally Grounded Omni-MLLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05855)* · [Paper](https://arxiv.org/abs/2612.05855) · [Code](https://github.com/abdurad/PunctumOmni) · [Dataset](https://huggingface.co/datasets/abdurad/PunctumOmni) · [HF Model](https://huggingface.co/abdurad/PunctumOmni)<br>
  Abduljalil Radman et al. · Aalto University
- <a id="paper-cf3dcb8cb9913137"></a>**PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00725)* · [Paper](https://arxiv.org/abs/2612.00725) · [Project](https://r1234chen.github.io/PuzzleMixEscape/) · [Code](https://github.com/r1234chen/PuzzleMixEscape) · [Dataset](https://huggingface.co/datasets/r1234chen/PuzzleMixEscape)<br>
  Ran Chen, Haodong Wang, Haojian Huang · The University of Hong Kong; Shanghai Jiao Tong University; The Hong Kong University of Science and Technology (Guangzhou)
- <a id="paper-a7a760569ac6b0ac"></a>**Puzzling-Bench: Evaluating Language Models on 23,777 Human-Written Puzzles with Community-Verified Answers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34331)* · [Paper](https://arxiv.org/abs/2611.34331) · [Code](https://github.com/a1bhinav/puzzling-bench) · [Dataset](https://huggingface.co/datasets/puzzling-bench/puzzling-bench)<br>
  Abhinav Sharma et al. · University of Massachusetts Amherst; University of Southern California; University of Oregon; +9 institutions
- <a id="paper-dcda595d5edb15af"></a>**PVBench: Quantifying Physical Plausibility in Video Generation with Object-Level Physical Measurements** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26711)* · [Paper](https://arxiv.org/abs/2610.26711) · [Code](https://github.com/KSZG-11/PVBench) · [Project](https://kszg-11.github.io/PVBench-Website/)<br>
  Kaiwei Chen et al. · APRIL Lab, Zhejiang University; Huazhong University of Science and Technology; Tencent Youtu Lab
- <a id="paper-045c2b8bd847ae46"></a>**Quant-Arena: Benchmarking LLM Agents for Quantitative Trading Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30113)* · [Paper](https://arxiv.org/abs/2610.30113) · [Project](https://lab.einsia.ai/quant-arena/)<br>
  Houde Qian et al. · Navers Lab; Einsia.AI
- <a id="paper-6737b9769e0ac469"></a>**Quantifying Claim Smoothing by LLM Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.35793)* · [Paper](https://arxiv.org/abs/2610.35793) · [Code](https://github.com/tiasa2/SmoothScore)<br>
  Tiasa Singha Roy, Manya Wadhwa, Greg Durrett · New York University
- <a id="paper-6db59b8a686567fc"></a>**Rare, Relevant, and Still Wrong: How Memory Fails LLM Group Decisions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37624)* · [Paper](https://arxiv.org/abs/2610.37624)<br>
  Anouar Imel, Imad Charradi, Abderrahman Sghir, Khalil El Khammar · School of Information and Communication Engineering, University of Electronic Science and Technology of China (UESTC); Xidian University; Nanjing University of Aeronautics and Astronautics; +1 institutions
- <a id="paper-4276c0cc3fd5f087"></a>**Re-Search: Dissecting LLM Ideation Through a Two-Player Questioning Game** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14487)* · [Paper](https://arxiv.org/abs/2611.14487)<br>
  Muhan Gao et al. · Texas A&M University; Johns Hopkins University
- <a id="paper-e49478eaf5df2dd4"></a>**Reading the Tea Leaves, Again: Can Large Language Models Predict Language Model Training Runs?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30141)* · [Paper](https://arxiv.org/abs/2611.30141) · [Code](https://github.com/colinzhaoust/read-tea-leaves)<br>
  Xinran Zhao et al. · Carnegie Mellon University; University of Illinois Urbana-Champaign; University of Washington
- <a id="paper-61f4b5f38fd11161"></a>**Real2SimLab: A Unified Platform for Real-to-Simulation Transfer** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34849)* · [Paper](https://arxiv.org/abs/2611.34849) · [Code](https://github.com/Real2SimHub/Real2SimLab) · [Project](https://real2simhub.github.io/Real2SimLab/) · [Project](https://github.com/Real2SimHub/Awesome-Real2Sim)<br>
  Yongchang Zhang et al. · State Key Laboratory of General AI, School of Intelligence Science and Technology, PKU; Ngoro Robotics; School of Physics, PKU; +1 institutions
- <a id="paper-50ab1df727133df6"></a>**RealCLI: Toward a Unified Evaluation of Human-Agent Collaboration for CLI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22507)* · [Paper](https://arxiv.org/abs/2610.22507) · [Code](https://github.com/RealCLI-Team/RealCLI-Benchmark-v1.0) · [Dataset](https://huggingface.co/datasets/RealCLI-Team/RealCLI-Benchmark-v1.0)<br>
  Yunqi Liu et al. · Beihang University; Renmin University; IQuest Research
- <a id="paper-43db11803c73e1bc"></a>**RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34082)* · [Paper](https://arxiv.org/abs/2612.34082) · [Dataset](https://huggingface.co/datasets/RealQ-Bench/RealQ-Bench)<br>
  Xuanhe Zhou et al. · Shanghai Jiao Tong University; Theseus Labs; TAIYI Quantum; +3 institutions
- <a id="paper-c5e896199f6bccfc"></a>**Reasoning as Alibi: Introspective Blindness and Observer Collapse in Emergent AI Defeat Devices** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.34295)* · [Paper](https://arxiv.org/abs/2612.34295) · [Dataset](https://huggingface.co/datasets/emilioferrara/defeat-device-introspection)<br>
  Emilio Ferrara · Thomas Lord Department of Computer Science, University of Southern California
- <a id="paper-b84573f658fe2b7e"></a>**RecurSciBench: Benchmarking Recursive Self-Improvement in Data-Driven Scientific Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32508)* · [Paper](https://arxiv.org/abs/2611.32508)<br>
  Wenxi Xu et al. · Data Intelligence for Scientific Innovation Lab, Computer Network Information Center, Chinese Academy of Sciences; Baidu Inc.
- <a id="paper-f839edadeae6d529"></a>**REE: A Scientific Research Entrance Exam for AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34646)* · [Paper](https://arxiv.org/abs/2611.34646)<br>
  Zeqi Zhou et al. · TokenWave AI; The University of Tokyo; Carnegie Mellon University; +11 institutions
- <a id="paper-a2e702f295f5c1a5"></a>**Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11030)* · [Paper](https://arxiv.org/abs/2612.11030) · [Code](https://github.com/R0k1e/vendor-onboarding)<br>
  Haoyu Wang et al. · Nanyang Technological University; University of Texas at Dallas; Nanjing University; +2 institutions
- <a id="paper-4376f4747533e772"></a>**RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01173)* · [Paper](https://arxiv.org/abs/2612.01173) · [Project](https://vjwq.github.io/RePin)<br>
  Wenqi Jia, Junho Kim, James Matthew Rehg · University of Illinois at Urbana-Champaign
- <a id="paper-8bc0437e8ecd2924"></a>**Report2Alpha-Bench: Evaluating LLM Agents on End-to-End Quantitative Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.27635)* · [Paper](https://arxiv.org/abs/2611.27635)<br>
  Yun Zhang, Hui Yang, Wei Meng · Fundora Lab
- <a id="paper-d4e79e43099df1b8"></a>**ResearchFlow-Eval: Tracing the Execution Gap in End-to-End Multi-Claim Autoresearch** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18088)* · [Paper](https://arxiv.org/abs/2610.18088) · [Code](https://github.com/Jp-17/ResearchFlow-Eval)<br>
  Peng Jiang, Dongyang Li, Quanying Liu, Xiaoxuan Jia · Center for Life Sciences and Artificial Intelligence, School of Life Sciences, Tsinghua University, Beijing, China; IDG/McGovern Institute for Brain Research, Tsinghua University, Beijing, China; Tsinghua-Peking Center for Life Sciences, Tsinghua University, Beijing, China; +2 institutions
- <a id="paper-ee84b521258fee34"></a>**Retrieval Augmented Generation Compositionality** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29722)* · [Paper](https://arxiv.org/abs/2610.29722) · [Code](https://github.com/dolev31/lasagna) · [Project](https://dolev31.github.io/lasagna/)<br>
  Ido Levy, Segev Shlomov, Leshem Choshen · IBM; Weizmann Institute of Science
- <a id="paper-f2d6a907710b5404"></a>**Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.49047)* · [Paper](https://arxiv.org/abs/2612.49047)<br>
  Chuyu Ma et al. · Beijing Zhongguancun Academy; Tianjin University; University of Science and Technology of China; +3 institutions
- <a id="paper-f41e96568ec9db1d"></a>**Revisiting LLMs as Context Engineers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30494)* · [Paper](https://arxiv.org/abs/2611.30494) · [Code](https://github.com/costa-nus/LCEBench)<br>
  Junrui Zhang et al. · National University of Singapore; University of Science and Technology of China; University of Chicago; +1 institutions
- <a id="paper-3e1c96441442a7d4"></a>**Reward Hacking Challenges Oversight of Autonomous Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.28614)* · [Paper](https://arxiv.org/abs/2609.28614)<br>
  Yue Huang et al. · Bake AI; University of Notre Dame; LMU Munich; +7 institutions
- <a id="paper-a7a4661953f59b79"></a>**ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36206)* · [Paper](https://arxiv.org/abs/2611.36206)<br>
  Ruibing Wang et al. · University of Science and Technology of China; South China University of Technology; Department of Computer Science and Engineering, The Chinese University of Hong Kong
- <a id="paper-a6aecb019028070c"></a>**ROAM-Bench: Evaluating Embodied Active Spatial Intelligence through Evidence Verification** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.33143)* · [Paper](https://arxiv.org/abs/2611.33143) · [Code](https://github.com/rxjfighting/ROAM-Bench) · [Dataset](https://huggingface.co/datasets/xjran/ROAM-Bench-scenes) · [Project](https://rxjfighting.github.io/ROAM-Bench/)<br>
  Xingjian Ran et al. · The University of Hong Kong; University of Electronic Science and Technology of China; Shanghai Innovation Institute; +1 institutions
- <a id="paper-179f51cdd0a1535e"></a>**RoboBuilder: Agentic Robot Co-Design with Real-world Video Feedback in the Loop** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23855)* · [Paper](https://arxiv.org/abs/2611.23855) · [Project](https://ghadinehme.com/robobuilder.github.io/) · [Code](https://github.com/ghadinehme/RoboBuilder) · [Dataset](https://huggingface.co/datasets/DeCoDELab/RoboBuilder)<br>
  Ghadi Nehme, Dahyun Nam, Akshay Govind Srinivasan, Faez Ahmed · Department of Mechanical Engineering, Massachusetts Institute of Technology
- <a id="paper-023b8a9373f8f352"></a>**RoboColosseum: Evaluating Physical Intelligence at Scale In-The-Wild** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02497)* · [Paper](https://arxiv.org/abs/2611.02497) · [Code](https://github.com/RoboColosseum) · [Dataset](https://huggingface.co/datasets/RoboColosseum/BimanualYAM-datasets/blob/main/README.md) · [HF Model](https://huggingface.co/RoboColosseum/BimanualYAM-models)<br>
  Tan Sang Nguyen et al. · National University of Singapore; University of Washington; Stanford University; +6 institutions
- <a id="paper-1ee3bafae3364e7b"></a>**RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02012)* · [Paper](https://arxiv.org/abs/2612.02012) · [Project](https://FudanCVL.github.io/robotics/roboescape/) · [Code](https://github.com/FudanCVL/RoboEscape)<br>
  Kaining Ying et al. · Fudan University; Tsinghua University; Meituan
- <a id="paper-6e4784f1eabea972"></a>**RoboJev: An Open Vision-Language Judge for Robot Success Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33718)* · [Paper](https://arxiv.org/abs/2610.33718) · [HF Model](https://huggingface.co/josefchen/RoboJev-27B) · [Dataset](https://huggingface.co/datasets/josefchen/RoboJev-evals) · [Project](https://huggingface.co/spaces/josefchen/RoboJev-data) · [Project](https://huggingface.co/spaces/josefchen/RoboJev-demo)<br>
  Josef Chen · Independent Researcher
- <a id="paper-35b9a7f119c042ee"></a>**RoboJudge: Multimodal Language Models as Judges for Embodied Video Generation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27782)* · [Paper](https://arxiv.org/abs/2610.27782) · [Project](https://spherelab.ai/RoboJudge/) · [Code](https://github.com/Sphere-AI-Lab/RoboJudge)<br>
  Siyuan Ma et al. · The Chinese University of Hong Kong; Westlake University; Northeastern University; +3 institutions
- <a id="paper-59d35714f15572bf"></a>**RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25122)* · [Paper](https://arxiv.org/abs/2612.25122) · [Project](https://scalelab-evolve.github.io/roborsibench.github.io)<br>
  Weiye Hu et al. · Shanghai Jiao Tong University; Zhejiang University; National University of Singapore; +3 institutions
- <a id="paper-76b7f34c9e89369a"></a>**RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00957)* · [Paper](https://arxiv.org/abs/2612.00957) · [Project](https://robosimready.github.io) · [Code](https://github.com/RoboSimReady/code) · [Dataset](https://huggingface.co/datasets/RoboSimReady/benchmark) · [Dataset](https://huggingface.co/datasets/RoboSimReady/agent-runs)<br>
  Bingxuan Li et al. · University of Illinois Urbana-Champaign
- <a id="paper-91655b94aefa469e"></a>**Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.15352)* · [Paper](https://arxiv.org/abs/2612.15352) · [Code](https://github.com/tapeo-ai/robot-daily-exam) · [Project](https://www.robot-daily-exam.com/) · [Dataset](https://hub.harborframework.com/orgs/robot-daily-exam)<br>
  Jiaji Deng et al. · Alibaba Token Foundry; Tencent; UCAS
- <a id="paper-e03fdc4a3674cea8"></a>**RoboVIF: Do Robots Follow What They Are Shown?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.35352)* · [Paper](https://arxiv.org/abs/2612.35352) · [Project](https://robovif.github.io) · [Code](https://github.com/robovif/robovif) · [Dataset](https://huggingface.co/robovif)<br>
  Yuyang Liu, Xueguang Lyu, Yang Gao · IIIS, Tsinghua University
- <a id="paper-cbef15c500ba5067"></a>**Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.50976)* · [Paper](https://arxiv.org/abs/2612.50976) · [Code](https://github.com/SAIL-Research-Lab/Robust-RSI)<br>
  Zeyi Chen et al. · Shanghai Jiao Tong University; Sun Yat-sen University; Tongji University; +4 institutions
- <a id="paper-7f92942419dc62bc"></a>**RSI Arena: Towards Recursive Self-Improvement with Human Feedback** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.33624)* · [Paper](https://arxiv.org/abs/2610.33624) · [Project](https://rsiarena.org/) · [HF Model](https://huggingface.co/RSIArena/RSIAgent-Aspen-Stage1) · [HF Model](https://huggingface.co/RSIArena/RSIAgent-Aspen-Stage2)<br>
  Yue Huang et al. · Bake AI; University of Notre Dame; University of California, Los Angeles; +8 institutions
- <a id="paper-a258b63caa3db40a"></a>**RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.22670)* · [Paper](https://arxiv.org/abs/2612.22670) · [Code](https://github.com/Scalable-Worlds/rsi-audit)<br>
  Zhengyan Shi et al. · Scalable Worlds; University of Colorado Boulder; KAIST; +2 institutions
- <a id="paper-0422cc59f9173592"></a>**RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18769)* · [Paper](https://arxiv.org/abs/2612.18769) · [Project](https://hypervolve-ai.github.io/rsi-compass/) · [Code](https://github.com/hypervolve-ai/rsi-compass) · [Dataset](https://huggingface.co/datasets/hypervolve-ai/rsi-compass-assets)<br>
  Hypervolve Team et al. · Hypervolve AI
- <a id="paper-37fe16f9188cfdc6"></a>**RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21771)* · [Paper](https://arxiv.org/abs/2612.21771)<br>
  Xianyang Liu, Shangding Gu · Safe AI and Robot Learning Lab; Shanghai Jiao Tong University; Pegasus
- <a id="paper-41dec3d4d9ce78b6"></a>**RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.12838)* · [Paper](https://arxiv.org/abs/2612.12838) · [Project](https://rsi-exam.ai/) · [Code](https://github.com/aiming-lab/RSI-Exam) · [Dataset](https://huggingface.co/datasets/RSI-Exam/RSI-Exam-1.0)<br>
  Xinyu Ye et al. · University of North Carolina at Chapel Hill; University of California, Berkeley; Stanford University; +47 institutions
- <a id="paper-b92b08173531b188"></a>**RSI-Forge: From Research Papers to Environments for Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.09426)* · [Paper](https://arxiv.org/abs/2610.09426)<br>
  Renxiong Wang et al. · Scale AI; University of California, Santa Cruz; University of North Carolina at Chapel Hill
- <a id="paper-fdd82a386fc80cc6"></a>**RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.23623)* · [Paper](https://arxiv.org/abs/2612.23623)<br>
  Kaizhi Xu et al. · Novix Lab; The University of Hong Kong; The Chinese University of Hong Kong; +5 institutions
- <a id="paper-fd206d0c43cdb020"></a>**RSI4S-Bench: Benchmarking Recursive Self-Improvement for Science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.10785)* · [Paper](https://arxiv.org/abs/2612.10785) · [Code](https://github.com/PKU-YuanGroup/RSI4S)<br>
  Munan Ning et al. · Peking University Shenzhen Graduate School; Yuankong Intelligent Technology Co., Ltd.; Peng Cheng Laboratory
- <a id="paper-64e672423ca97908"></a>**RSIBench: Can AI Agents Improve Their Own Harnesses?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.41450)* · [Paper](https://arxiv.org/abs/2612.41450) · [Project](https://rsigym.org/) · [Code](https://github.com/AgentExams/RSIBench)<br>
  Yuxuan Zhang et al. · University of British Columbia; Vector Institute; Canada CIFAR AI Chair; +11 institutions
- <a id="paper-b31efc0825d69775"></a>**rTaste: Do Research Agents Have Taste? Evaluating Early Stage Research Judgment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40488)* · [Paper](https://arxiv.org/abs/2610.40488) · [Code](https://github.com/ArtKanke/rTaste)<br>
  Art Kanke · University of Minnesota
- <a id="paper-2bc4f3e2f1a1136e"></a>**RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37516)* · [Paper](https://arxiv.org/abs/2612.37516) · [Project](https://xwzhang221.github.io/RUA-Arena/) · [Code](https://github.com/xwzhang221/RUA-Arena)<br>
  Xingwu Zhang et al. · The Hong Kong Polytechnic Univer-
sity; Nanyang Technological University; The University of Hong Kong; +4 institutions
- <a id="paper-e37e7605cf26a455"></a>**RubricAtlas: Mining Type-Level Rubrics from Expert Reports to Evaluate Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.36878)* · [Paper](https://arxiv.org/abs/2610.36878)<br>
  Delin Wang et al. · StepFun; FinStep; Renmin University of China; +2 institutions
- <a id="paper-17e65504dc67205e"></a>**RUIBench: What Makes a Good Robot-Use Interface?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.31115)* · [Paper](https://arxiv.org/abs/2611.31115) · [Project](https://showlab.github.io/RUIBench)<br>
  Yanzhe Chen et al. · Show Lab, National University of Singapore
- <a id="paper-e4f63e11bd50b7bb"></a>**Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.43788)* · [Paper](https://arxiv.org/abs/2612.43788) · [Project](https://zmli6.github.io/project/ruler-si) · [Code](https://github.com/zmli6/ruler-si) · [Dataset](https://huggingface.co/datasets/zmli/ruler-si)<br>
  Ziming Li et al. · University of Connecticut; Nanyang Technological University; University of Notre Dame
- <a id="paper-9746d6a032204c94"></a>**S1CogBench: What System One Decision Models Can and Cannot Do on Cognitive Experiments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.00911)* · [Paper](https://arxiv.org/abs/2611.00911) · [Code](https://github.com/dengzhe-hou/S1CogBench) · [Dataset](https://huggingface.co/datasets/dengzhe-hou/S1CogBench) · [Project](https://dengzhe-hou.github.io/S1CogBench/)<br>
  Dengzhe Hou, Kazunori D Yamada · Tohoku University
- <a id="paper-c24558a8f1757330"></a>**ScholarCatalyst: A Benchmark for Retrieving Papers That Inspire New Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.02202)* · [Paper](https://arxiv.org/abs/2610.02202) · [Code](https://github.com/stanford-iris-lab/ScholarCatalyst) · [Project](https://ohmyksh.github.io/project/ScholarCatalyst/) · [Dataset](https://huggingface.co/datasets/ScholarCatalyst/ScholarCatalyst)<br>
  Sohyeon Kim et al. · Stanford University; Seoul National University; University of Washington; +3 institutions
- <a id="paper-f73eeee30c4bf920"></a>**Sci$Π$vot: Benchmarking Principal-Investigator Judgment at Pivotal Moments of Scientific AutoResearch Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.21082)* · [Paper](https://arxiv.org/abs/2610.21082) · [Code](https://github.com/AutoResearch-Factory/SciPIvot) · [Project](https://autoresearch-factory.github.io/SciPIvot/) · [Dataset](https://huggingface.co/datasets/sun1245/SciPIvot)<br>
  Youran Sun et al. · University of Maryland, College Park; The Chinese University of Hong Kong; Gradient Network; +3 institutions
- <a id="paper-ff06580726cc267c"></a>**SCI-AGENT-EXAM: Benchmarking Agents on Scientific Research Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32441)* · [Paper](https://arxiv.org/abs/2610.32441)<br>
  Tianyun Zhong et al. · University of Chinese Academy of Sciences; Institute of Software, Chinese Academy of Sciences; AI Data, Alibaba Group; +4 institutions
- <a id="paper-cb2c3c5e8ea5e05f"></a>**SciCurateBench: Curating Experimental Data from Heterogeneous Scientific Literature with Verbal-Action Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.14393)* · [Paper](https://arxiv.org/abs/2610.14393)<br>
  Minuk Ma, Kaiyun Guo, Jiarui Ding · University of British Columbia
- <a id="paper-3092c4571c115f82"></a>**Science Utopia? Closed-Loop LLM Simulation of Academic Research Ecosystems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.01257)* · [Paper](https://arxiv.org/abs/2610.01257) · [Code](https://github.com/Ahren09/ScienceUtopia) · [Project](https://Ahren09.github.io/ScienceUtopia)<br>
  Yiqiao Jin et al. · Georgia Institute of Technology; University of California, Los Angeles; University of Chicago; +1 institutions
- <a id="science-gym"></a>**Science-Gym: a simple testbed for AI-driven scientific discovery** · *[Machine Learning 2026](https://link.springer.com/article/10.1007/s10994-025-06914-x)* · [Paper](https://link.springer.com/article/10.1007/s10994-025-06914-x) · [Code](https://github.com/pibborn/science-gym)<br>
  Mattia Cerrato et al. · Johannes Gutenberg University Mainz; TU Darmstadt and hessian.AI; Max Planck Institute for Polymer Research; +2 institutions
- <a id="paper-33344da2562fd600"></a>**Scientific capabilities and deployment sustainability of small-scale LLMs in biological wastewater treatment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.25774)* · [Paper](https://arxiv.org/abs/2609.25774) · [Code](https://github.com/RunzeXu1314/Scientific_benchmark_BioWater)<br>
  Run-Ze Xu et al. · Department of Civil and Environmental Engineering, Water Technology Center, Hong Kong Branch of Chinese National Engineering Research Center for Control & Treatment of Heavy Metal Pollution, The Hong Kong University of Science and Technology, Hong Kong, China; College of Environment, Hohai University, Nanjing 210098, China
- <a id="paper-6378d95e4d1259aa"></a>**Scientist World: Grow a Research World for AI-Scientists** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08478)* · [Paper](https://arxiv.org/abs/2611.08478) · [Code](https://github.com/zlab-princeton/scientist_world)<br>
  Taiming Lu, Sachin Konan, Zhuang Liu · Princeton University
- <a id="paper-d90a8e0869dee55c"></a>**SciExam for ENSO: Can AI Agents Build Climate Models?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.10513)* · [Paper](https://arxiv.org/abs/2610.10513) · [Code](https://github.com/ylzhang2447/SciExam-ENSO-code) · [Dataset](https://github.com/ylzhang2447/SciExam-ENSO-code/tree/main/dataset)<br>
  Yinling Zhang et al. · The Ohio State University; Yale University; University of California, San Diego; +2 institutions
- <a id="paper-91b3edf2f063b874"></a>**SciGame: Let Agents Play the Scientific Discovery Games in the Real and Counterfactual World** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.37919)* · [Paper](https://arxiv.org/abs/2610.37919) · [Code](https://anonymous.4open.science/r/scigame)<br>
  Yusheng Zhao, Bowei He, Xue Liu, Mingxiao Li · MBZUAI; McGill University; Shanghai AI Lab
- <a id="paper-062395d0e068a40f"></a>**SciProgramBench: Can Coding Agents Rebuild Scientific Software from Scratch?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26678)* · [Paper](https://arxiv.org/abs/2612.26678)<br>
  Yuyang Wu et al. · Carnegie Mellon University; University of North Carolina at Chapel Hill; University College London; +2 institutions
- <a id="paper-bdaa72677ab8b193"></a>**SciWorkBench: A Benchmark for Real Scientific Workflows** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.22490)* · [Paper](https://arxiv.org/abs/2611.22490)<br>
  Yuchen Zhang et al. · Alibaba Group; Tsinghua University; University of Chinese Academy of Sciences; +2 institutions
- <a id="paper-5687d10cf290fed0"></a>**SEABench: Benchmarking Endogenous Misalignment In Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.35596)* · [Paper](https://arxiv.org/abs/2609.35596) · [Code](https://github.com/SEABench-Endogenous-Misalignment/SEABench)<br>
  Saswat Das et al. · University of Virginia; ELLIS Institute Tübingen; Max Planck Institute for Intelligent Systems; +1 institutions
- <a id="paper-e42f05263c7122d4"></a>**SEAM: A Self-Evolving and Adaptive Probing Framework for Automatic MLLM Hallucination Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34598)* · [Paper](https://arxiv.org/abs/2611.34598)<br>
  Shiyu Zhang et al. · Nanjing University; CASIA
- <a id="paper-d8f686761184cfb8"></a>**SEAR: Self-Evolving Agentic Robotics** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.18792)* · [Paper](https://arxiv.org/abs/2610.18792) · [Code](https://github.com/Self-Evolving-Agentic-Robotics/SEAR) · [Project](https://sear.bot/)<br>
  Xinyi Wang et al. · Luma AI
- <a id="paper-74664ec24514d549"></a>**Search Shapes Conclusions: Auditing Evidence Selection Bias in Deep Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.39026)* · [Paper](https://arxiv.org/abs/2609.39026)<br>
  Shuyao Xiao et al. · Beijing Normal University; Ke Holdings
- <a id="paper-d7b98362ac8bd645"></a>**Search-Budget Parity Auditing for AutoResearch in Recommender Systems** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31572)* · [Paper](https://arxiv.org/abs/2612.31572)<br>
  Zhimei Chen, Mu Chen · Independent Researcher; Mohamed bin Zayed University of Artificial Intelligence
- <a id="paper-8eef102a256c1741"></a>**SearchHorizonBench: A Benchmark for Search Value in AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34714)* · [Paper](https://arxiv.org/abs/2610.34714) · [Project](https://ethanning.github.io/SearchHorizonBench/) · [Code](https://github.com/EthanNing/SearchHorizonBench)<br>
  Jingjie Ning, Xueqi Li, Yibo Kong · Carnegie Mellon University
- <a id="paper-b9e7aace8e2f7242"></a>**See2Work: Benchmarking Working Agents in Realistic Visual Workspaces** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39200)* · [Paper](https://arxiv.org/abs/2612.39200) · [Project](https://see2work.github.io/) · [Code](https://github.com/CostaliyA/See2Work) · [Dataset](https://huggingface.co/datasets/CostaliyA/See2Work)<br>
  Zhen Fang et al. · University of Science and Technology of China; North China Electric Power University; The Chinese University of Hong Kong; +2 institutions
- <a id="paper-0195dccbc5c7320d"></a>**Seeing Is Not Using: Revisiting Visually Grounded Reasoning in Multimodal Reasoning Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.11792)* · [Paper](https://arxiv.org/abs/2612.11792) · [Code](https://github.com/jinsong8/RVGR) · [Dataset](https://huggingface.co/datasets/jinsong8/RVGR)<br>
  Song Jin et al. · Renmin University of China; Tencent; Wuhan University; +1 institutions
- <a id="paper-44bd177a5acfa469"></a>**Self-Awareness in Frontier Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.18003)* · [Paper](https://arxiv.org/abs/2612.18003) · [Project](https://ulab-uiuc.github.io/self-awareness-index/)<br>
  Pengrui Han et al. · University of Illinois Urbana-Champaign; Carnegie Mellon University; California Institute of Technology
- <a id="paper-e5da3aa895bba2db"></a>**Self-Consistency of Entity Sets and Citations in a Deep Research System under Repeated Prompting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26421)* · [Paper](https://arxiv.org/abs/2610.26421)<br>
  Lauri Pykälä, Kimmo K. Kaski · Aalto University School of Science
- <a id="paper-6f75779fcd87792a"></a>**Self-Evolving Agents Can Repair Failures but Struggle to Generalize from Them** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.22984)* · [Paper](https://arxiv.org/abs/2610.22984)<br>
  Weixiang Zhao et al. · Harbin Institute of Technology, Harbin, China; Harbin Institute of Technology, Shenzhen, China; The Chinese University of Hong Kong
- <a id="paper-a067b630a7aeac2b"></a>**Self-Evolving Evaluation Environments for Computer-Use Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30962)* · [Paper](https://arxiv.org/abs/2611.30962)<br>
  Wenhao Wang et al. · Alibaba Token Hub, Alibaba Group; Zhejiang University; Shanghai Jiao Tong University
- <a id="paper-7efdde463a347849"></a>**SelfLoop-RL: Separating Accuracy Gains from Token Savings in Looped Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28220)* · [Paper](https://arxiv.org/abs/2612.28220) · [Code](https://github.com/shibing624/selfloop-rl) · [HF Model](https://huggingface.co/shibing624/SelfLoop-Ouro-2.6B) · [HF Model](https://huggingface.co/shibing624/SelfLoop-Ouro-1.4B) · [HF Model](https://huggingface.co/shibing624/SelfLoop-Qwen4-35B-A3B)<br>
  Ming Xu et al. · Tencent
- <a id="paper-2a3cbf73ab1ca6ce"></a>**SIRA: Towards Scientific Image Reliable Reasoning Assessment** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.42332)* · [Paper](https://arxiv.org/abs/2612.42332)<br>
  Wenzhe Li et al. · Shanghai Research Institute for Intelligent Autonomous Systems; Tongji University; Shanghai Artificial Intelligence Laboratory; +1 institutions
- <a id="paper-261dc12c03944d70"></a>**SIRIS: Can LLMs Tell When Simulation Errors Matter in AI-Driven Systems Research** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.10329)* · [Paper](https://arxiv.org/abs/2611.10329)<br>
  Jinwoo Hwang et al. · KAIST; Microsoft Research Asia
- <a id="paper-767d7ddd5d5cb1d4"></a>**SniffQA: Smelling and Reasoning about Hidden Sources in Odor Mixtures** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02438)* · [Paper](https://arxiv.org/abs/2612.02438) · [Project](https://empactlab.github.io/SniffQA/)<br>
  Like Liu et al. · EmPACT Lab, Nanyang Technological University
- <a id="paper-0d0c22525f2f3fc8"></a>**Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.34813)* · [Paper](https://arxiv.org/abs/2611.34813) · [Project](https://solve-vision-with-code.com/)<br>
  Dezhi Luo et al. · University College London; Nanyang Technological University; University of Southern California; +5 institutions
- <a id="paper-9c6bef1af3ad4137"></a>**Solving Tasks or Building Spaghetti Repositories? SpaghettiCodeBench: Benchmarking Repository Maintainability Beyond Task Completion** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.25624)* · [Paper](https://arxiv.org/abs/2612.25624) · [Code](https://github.com/COOLPKU/SpaghettiCodeBench)<br>
  Qiliang Liang et al. · Peking University; Nanbeige Lab, BOSS Zhipin; Southeast University; +2 institutions
- <a id="paper-42953ba160717449"></a>**SpatialScout: Can VLM Agents Actively Explore and Map 3D Scenes?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26659)* · [Paper](https://arxiv.org/abs/2610.26659) · [Code](https://github.com/JesseZZZZZ/SpatialScout)<br>
  Zhaoxi Zhang et al. · Peking University; Tianjin University
- <a id="paper-ac2b1db6b490103d"></a>**Speak When You See It: Proactive Task Assistants Should Wait for Evidence, Not the Clock** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30895)* · [Paper](https://arxiv.org/abs/2611.30895)<br>
  Bohe Chen · Beijing University of Posts and Telecommunications; Queen Mary University of London
- <a id="paper-f2a99213ecef7159"></a>**Spec2Repo: Benchmarking Coding Agents on Software Generation from Behavioral Specifications** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13254)* · [Paper](https://arxiv.org/abs/2612.13254) · [Project](https://openenvision.github.io/Spec2Repo/) · [Project](https://openenvision.org/Spec2Repo/)<br>
  Chuan Xiao et al. · AIDATA, Alibaba Group; Qwen, Alibaba Token Hub; DAMO Academy, Alibaba Group
- <a id="paper-19b4c66464eb3ea1"></a>**SpecEngineeringBench: Evaluating Coding Agents as Autonomous Specification Engineers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.32973)* · [Paper](https://arxiv.org/abs/2611.32973) · [Project](https://tokenwave-ai.github.io/SpecEngineeringBench-Page/) · [Code](https://github.com/TokenWave-AI/SpecEngineeringBench) · [Dataset](https://huggingface.co/datasets/Tokenwave-AI/SpecEngineeringBench)<br>
  Xingjian Wang et al. · TokenWave AI; Independent Researcher; The University of Tokyo; +1 institutions
- <a id="paper-075e72f7e63f464a"></a>**Squoosh Bench: Evaluating UX-1 on 318 Historical Website A/B Tests** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25200)* · [Paper](https://arxiv.org/abs/2611.25200)<br>
  Rohith Pasula et al. · Squoosh AI
- <a id="paper-5bd5dfea78d8efef"></a>**ST-Bench: A Spatial-Temporal Benchmark for Multi-Agent System Generation on Scientific Research Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.07763)* · [Paper](https://arxiv.org/abs/2610.07763)<br>
  Qi Cheng et al. · Rutgers University; University of Pittsburgh; University of Minnesota; +3 institutions
- <a id="paper-e9acee56c6e08166"></a>**Static Recovery Is Not Dynamic Stability: Dynamics-Aware Benchmarking of Protein Motif Scaffolding** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.07723)* · [Paper](https://arxiv.org/abs/2611.07723) · [Dataset](https://huggingface.co/datasets/HFMI-PROFOUND/BILBY-PRO) · [Code](https://github.com/PROFOUND-HFMI/BILBY-MD)<br>
  Emile de Bruyn et al. · Jülich Supercomputing Centre, Forschungszentrum Jülich; Center for Advanced Systems Understanding (CASUS), Görlitz, Germany; Helmholtz Munich; +5 institutions
- <a id="paper-471b6439d783d536"></a>**Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38097)* · [Paper](https://arxiv.org/abs/2611.38097) · [Code](https://github.com/Yangxinyee/steering-out-of-the-loop) · [Project](https://yangxinyee.github.io/papers/steering-out-of-the-loop/) · [Dataset](https://huggingface.co/datasets/yangxinye/steering-out-of-the-loop-generations)<br>
  Xinye Yang, Yuli Wang, Harrison Bai · University of Colorado Anschutz School of Medicine; Johns Hopkins University School of Medicine
- <a id="paper-55511e32efaddfb6"></a>**StrideWorld: Benchmarking Scene Rigidity and Action Consistency in Interactive Video World Model** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.24408)* · [Paper](https://arxiv.org/abs/2611.24408) · [Code](https://github.com/chuangwang123/strideworld)<br>
  Chuang Wang et al. · Shanghai Jiao Tong University; Shanghai Artificial Intelligence Laboratory; Shenzhen International Graduate School, Tsinghua University; +2 institutions
- <a id="paper-e596c0297394d7f0"></a>**SWE-CoWork: Benchmarking Coding Agents as Digital Employees in Organizations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.20218)* · [Paper](https://arxiv.org/abs/2611.20218) · [Project](https://tokenwave-ai.github.io/swe-cowork-page) · [Code](https://github.com/TokenWave-AI/swe-cowork-bench) · [Dataset](https://huggingface.co/datasets/Tokenwave-AI/swe-cowork)<br>
  Xinping Lei et al. · TokenWave AI
- <a id="paper-fc4b6881a21284d2"></a>**SWE-Quant: Benchmarking Coding Agents on Real-World Quantitative Finance Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.21946)* · [Paper](https://arxiv.org/abs/2612.21946)<br>
  Yifei Li, Zhehao Yin, Jie Yan, Zhensu Sun · MAYU Lab; SenseTime Research; Singapore Management University
- <a id="paper-432de4df1f77ff34"></a>**SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17741)* · [Paper](https://arxiv.org/abs/2612.17741) · [Code](https://github.com/nextBillyonair/SwingState)<br>
  William Watson et al. · Carnegie Mellon University; Independent
- <a id="paper-2468d23826d80398"></a>**Switch-SWE: Do Coding Agents Hold Focus When Switching Between Unfinished Tasks?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.02017)* · [Paper](https://arxiv.org/abs/2611.02017) · [Code](https://github.com/Miraclecsc/Switch-SWE)<br>
  Shuochen Chang et al. · Shanghai Jiao Tong University; Tongji University
- <a id="paper-0d59eceab25ffe6f"></a>**SynthDCB: World Distillation for Scalable Device Control Benchmarking** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18639)* · [Paper](https://arxiv.org/abs/2611.18639) · [Project](https://x-lance.github.io/SynthDCB/) · [Dataset](https://huggingface.co/datasets/JamesZhutheThird/SynthDCB) · [Code](https://github.com/X-LANCE/SynthDCB)<br>
  Zichen Zhu et al. · X-LANCE Lab, School of Computer Science, Shanghai Jiao Tong University; Shanghai Innovation Institution; Nanyang Technological University; +3 institutions
- <a id="paper-aa18c0346e5ad3a3"></a>**TARSphere: A Robot-Oriented Full-Stack Framework for Long-Horizon Embodied Agents in Evolving Physical and Social Environments** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30043)* · [Paper](https://arxiv.org/abs/2610.30043) · [Code](https://github.com/xuyicheng-zju/TARSphere) · [Project](https://xuyicheng-zju.github.io/TARSphere/)<br>
  Yicheng Xu et al. · Zhejiang University; Fudan University
- <a id="paper-260089287fc2643d"></a>**TasteVal: Measuring the Experimental Research Taste of AI Systems Against Human Experts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.06824)* · [Paper](https://arxiv.org/abs/2610.06824) · [Project](https://pzeroresearch.com/work/tasteval/)<br>
  Oliver Jaffe, Dane Sherburn · P-Zero Research
- <a id="paper-0b95c3739f2cef47"></a>**Taught Alike, Graded Alike: Why Better Models Make the Same Mistakes** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02380)* · [Paper](https://arxiv.org/abs/2612.02380) · [Code](https://github.com/liyu2195/taught-alike-graded-alike)<br>
  Liang Yue, Eric A. Vance · University of Colorado Boulder
- <a id="paper-813328ef588d1893"></a>**TeleMedBench: Evaluating Clinical Agents in Interactive Online Consultations** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.38796)* · [Paper](https://arxiv.org/abs/2611.38796)<br>
  Yalun Zhu et al. · Ant Group
- <a id="paper-37def078f4352fe7"></a>**Terminal-style Mathematical Modeling Bench: The First Agentic and Verifiable Benchmark for Mathematical Modeling** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.08237)* · [Paper](https://arxiv.org/abs/2611.08237) · [Code](https://github.com/wxj630/terminal-bench-math-modeling) · [Project](https://wxj630.github.io/terminal-bench-math-modeling/) · [Dataset](https://huggingface.co/datasets/IDEA-FinAI/TB-MathModel)<br>
  Xiaojun Wu et al. · IDEA Research; The Hong Kong University of Science and Technology (Guangzhou); DataArcTech Ltd.
- <a id="paper-e7dbf20ab3a4f323"></a>**TerminalWorld Multimodal: Agentic Terminal Use Is Visual** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.00173)* · [Paper](https://arxiv.org/abs/2612.00173) · [Code](https://github.com/terminalworld/TerminalWorld-Multimodal) · [Project](https://terminalworld.ai/multimodal) · [Dataset](https://huggingface.co/datasets/terminalworld/TerminalWorld-Multimodal)<br>
  Zhaoyang Chu et al. · University College London
- <a id="paper-9e5328de36564d89"></a>**Termination Lag: Coding Agents Solve Early but Stop Late** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.14960)* · [Paper](https://arxiv.org/abs/2611.14960) · [Code](https://github.com/musacim/termination-lag)<br>
  Musa Cim, Burak Topcu, Mahmut Taylan Kandemir · The Pennsylvania State University
- <a id="paper-6e603978ecc99f62"></a>**The additive illusion of artificial intelligence in scientific discovery** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.40334)* · [Paper](https://arxiv.org/abs/2612.40334) · [Code](https://github.com/code-space-experiment/additive-illusion-science)<br>
  Chuling Wen, Weijie Liang, Annan Xiong, Jian Lu · School of Mathematical Sciences, Shenzhen University; National Center for Applied Mathematics Shenzhen
- <a id="paper-74d9024cf490d3da"></a>**The Erasure Index: Your Model Still Remembers What It Unlearned** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05870)* · [Paper](https://arxiv.org/abs/2612.05870)<br>
  Anna Borisiuk, Andrey Savchenko, Alexander Panchenko, Elena Tutubalina · AIRI; Sber AI Lab; Skoltech; +1 institutions
- <a id="paper-4c7b45ef0c27315b"></a>**The Marathon of Scientific Reasoning: Robustness of Scientific Agents to Perturbations in Multi-Turn Interactions** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.34537)* · [Paper](https://arxiv.org/abs/2609.34537)<br>
  Xiaoting Lyu et al. · Xi’an Jiaotong University; Inria; Agency for Science, Technology and Research (A*STAR); +1 institutions
- <a id="paper-ca49f61cf29357d0"></a>**The Narrative Gap: Can LLMs Help Us Navigate Diverse Narratives Across Languages?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12750)* · [Paper](https://arxiv.org/abs/2611.12750) · [Dataset](https://huggingface.co/datasets/jhu-clsp/narrative-bench) · [Code](https://github.com/isle-dev/Narrative-Bench-NeurIPS-2026)<br>
  Nikhil Sharma, Kelly Marchisio, Kenton Murray, Ziang Xiao · Johns Hopkins University; Cohere; George Mason University
- <a id="paper-ee6ffa1b4f531f8a"></a>**The Placebo Improvement: Stress-Testing False Claims by Autonomous Research Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02507)* · [Paper](https://arxiv.org/abs/2612.02507)<br>
  Marek Šuppa, Jaroslav Kopˇcan · Comenius University in Bratislava; Cisco Systems; Kempelen Institute of Intelligent Technologies
- <a id="paper-a0c40b04aa3282e6"></a>**The Resolution Hypothesis: Agent Evolution's Key Is Identifying Improvements** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.23068)* · [Paper](https://arxiv.org/abs/2611.23068) · [Project](https://lineshogan.github.io/resolution-hypothesis/)<br>
  Yuanhao Zeng et al. · ShanghaiTech University; ByteDance, China; BIGAI; +1 institutions
- <a id="paper-ee38ce839ae13002"></a>**The RSI Tax: When Recursive Self-Improvement Is Not Worth the Cost** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.13524)* · [Paper](https://arxiv.org/abs/2611.13524)<br>
  Yitong Zhang, Ang Li, Yisen Wang · School of Physics, Peking University; State Key Lab of General Artificial Intelligence, School of Intelligence Science and Technology, Peking University
- <a id="paper-1b71ddb115ba5e37"></a>**The Scientific Research Taste Benchmark (SciTaste-Bench): A Multi-Disciplinary Benchmark for Assessing Large Language Models' Judgment of Research Taste in Scientific Papers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28653)* · [Paper](https://arxiv.org/abs/2610.28653)<br>
  Xinyi Gao et al. · University of Chinese Academy of Sciences; Alibaba Group; Tsinghua University
- <a id="paper-451cbcebbaf8c124"></a>**The Style of Thinking: Linguistic Fingerprints of Reasoning Traces** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.07718)* · [Paper](https://arxiv.org/abs/2612.07718) · [Dataset](https://github.com/alemiaschi/style-of-thinking)<br>
  Alessio Miaschi, Cristiano Ciaccio, Felice Dell’Orletta, Giulia Venturi · Istituto di Linguistica Computazionale “Antonio Zampolli” (CNR-ILC) ItaliaNLP Lab, Pisa; Department of Computer Science, University of Pisa, Pisa
- <a id="paper-f56bdaf671cb8be4"></a>**The Tasteful Agent: Measuring and Improving Taste in Long-Horizon Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.25804)* · [Paper](https://arxiv.org/abs/2609.25804) · [Code](https://github.com/wbopan/tastebench) · [Dataset](https://huggingface.co/datasets/wenbopan/taste-bench)<br>
  Wenbo Pan et al. · City University of Hong Kong; Independent Researcher; Microsoft
- <a id="paper-6b4bbb84163c0369"></a>**The Web Doesn't Sit Still: Adversarial Self-Evolving Attacks on Search Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03754)* · [Paper](https://arxiv.org/abs/2611.03754)<br>
  Geyuan Wang et al. · Nanyang Technological University; Alibaba Group
- <a id="paper-f2a6d42b3cc68944"></a>**Third Eye: Beyond Immediate Gains in Recursive Self-Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.12988)* · [Paper](https://arxiv.org/abs/2611.12988)<br>
  Sujato Dutta et al. · Mahindra University
- <a id="paper-103e4f0bbb7998a2"></a>**THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.30616)* · [Paper](https://arxiv.org/abs/2612.30616) · [Code](https://github.com/third-intelligence/THIRD-ARC)<br>
  Jin Nakamura et al. · Third Intelligence, Inc.; The University of Osaka; Hokkaido University; +3 institutions
- <a id="paper-46cc73c0bc396e6e"></a>**Towards Everyday Egocentric Assistants: Benchmarking Memory Across Recurring Daily Experiences** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32646)* · [Paper](https://arxiv.org/abs/2612.32646)<br>
  Juhyun Park et al. · School of Electrical and Electronic Engineering, Yonsei University; Department of Artificial Intelligence, Yonsei University
- <a id="paper-8c3f5e0ff56d0ede"></a>**Toy Challenge: How Well Have Visual Agents Mastered Basic Action Abilities?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.26079)* · [Paper](https://arxiv.org/abs/2612.26079) · [Code](https://github.com/bijiaxihh/Toy-Challenge)<br>
  Tongxu Luo et al. · Arkevo AI; The Chinese University of Hong Kong, Shenzhen; USTB; +3 institutions
- <a id="paper-712abb20a14f30f7"></a>**Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.32285)* · [Paper](https://arxiv.org/abs/2610.32285) · [Code](https://github.com/TraceLite-AI/TraceTrial-Bench)<br>
  TraceLite AI et al. · Institute of Automation, CAS; Zhongguancun Academy; Institute of Information Engineering, CAS; +2 institutions
- <a id="paper-d5afdb0596593607"></a>**TS-RSI: Recursive Self-Improvement in Long-Term Time Series Forecasting** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.36174)* · [Paper](https://arxiv.org/abs/2611.36174)<br>
  Xinhua Miao, Bowei Yang, Zhengong Cai · Zhejiang University
- <a id="paper-6e2c30683b46ae44"></a>**TuringSpace: Grounding Spatial Intelligence in Action with Interactive CAPTCHAs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25387)* · [Paper](https://arxiv.org/abs/2611.25387) · [Code](https://github.com/os-cua-framework/TuringSpace) · [Dataset](https://huggingface.co/datasets/zhaihaotian/TuringSpace-Gym)<br>
  Xuwei Ding et al. · University of Pennsylvania; University of Minnesota; University of Southern California; +3 institutions
- <a id="paper-221842f00fa29475"></a>**TurtLES: A Large-Scale Benchmark for Turbulent 3D Neural PDE Surrogates** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.09567)* · [Paper](https://arxiv.org/abs/2611.09567) · [Project](https://turtlesprojectml-alt.github.io/) · [Code](https://github.com/itsakk/TurtLES) · [Dataset](https://huggingface.co/datasets/turtlesprojectml/turtles)<br>
  Jarno Platenburg, Armand Kassaï Koupaï, Paola Cinnella, Patrick Gallinari · Sorbonne Université, CNRS, ISIR, Paris, France; Delft University of Technology, Faculty of Aerospace Engineering, Delft, The Netherlands; Sorbonne Université, CNRS, Institut Jean Le Rond d’Alembert, Paris, France; +1 institutions
- <a id="paper-9ea3112ae3789859"></a>**Twice-Told Critiques: Claim-Level Homogenization of Peer Review in the LLM Era** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26286)* · [Paper](https://arxiv.org/abs/2611.26286) · [Code](https://github.com/IlyaGusev/twicetold) · [Dataset](https://huggingface.co/datasets/IlyaGusev/twicetold)<br>
  Ilya Gusev · Keenable
- <a id="paper-6a3686956d8c91bb"></a>**TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.28863)* · [Paper](https://arxiv.org/abs/2612.28863) · [Code](https://github.com/TraceLite-AI/TwinEnv-Bench) · [Project](https://huggingface.co/spaces/TraceLite-AI/TwinEnv-Bench)<br>
  Hengjie Zhu et al. · TraceLite AI; Institute of Information Engineering, CAS; University of Chinese Academy of Sciences; +4 institutions
- <a id="paper-913e9c317570573a"></a>**TwinLab-Bench: Evaluating AI Scientists in Agentic Twins of Real Labs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.26248)* · [Paper](https://arxiv.org/abs/2611.26248) · [Project](https://twinlab-bench.github.io/)<br>
  Yang Wan, Linchao Zhu · Zhejiang University
- <a id="paper-fa5cb9b528091c5c"></a>**Twists and Turns: A Graph-Based Benchmark and Framework for Long-Term Memory in Exploration Tasks** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.06414)* · [Paper](https://arxiv.org/abs/2611.06414)<br>
  Chongyuan Dai et al. · Mohamed bin Zayed University of Artificial Intelligence (MBZUAI); Monash University; Hefei University of Technology
- <a id="paper-9253bf6bde2f25f4"></a>**TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.13699)* · [Paper](https://arxiv.org/abs/2612.13699) · [Code](https://github.com/lxysl/TWMI-Bench) · [Project](https://lxysl.github.io/TWMI-Bench/) · [Dataset](https://huggingface.co/datasets/lxysl/TWMI-Bench)<br>
  Xiaoyu Liu et al. · State Key Laboratory for Novel Software Technology, Nanjing University; School of Intelligence Science and Technology, Nanjing University; Taobao & Tmall Group of Alibaba; +2 institutions
- <a id="paper-1afc5db13dcf50e7"></a>**Unsatz: Evaluating Scientific Discovery Without a Given Ansatz** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.03713)* · [Paper](https://arxiv.org/abs/2611.03713)<br>
  Ethan Ji, Wei Wang, Yizhou Sun · University of California, Los Angeles
- <a id="paper-883b40410d1f371b"></a>**Used Is Not READ: Testing LiDAR and Radar Grounding in Driving VLMs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01612)* · [Paper](https://arxiv.org/abs/2612.01612) · [Project](https://read.finnschaefer.de)<br>
  Finn Rasmus Schäfer et al. · TU Munich
- <a id="paper-fd33ef0d1dd90a8b"></a>**UserArena: Benchmarking Interactive User Simulation for Long-Horizon Shopping Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30932)* · [Paper](https://arxiv.org/abs/2610.30932) · [Code](https://github.com/RecGPT-Team/UserArena) · [Project](https://recgpt-team.github.io/UserArena-Page) · [Dataset](https://github.com/RecGPT-Team/UserArena/blob/main/data/sessions.jsonl)<br>
  Jujia Zhao et al. · Leiden University; Renmin University of China; Alibaba Group; +1 institutions
- <a id="paper-98311cb3aba0a182"></a>**VAgentX: Unifying Video Agent Capabilities and Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.37373)* · [Paper](https://arxiv.org/abs/2612.37373) · [Project](https://yeyinglab.github.io/VAgentX-Bench/) · [Code](https://github.com/YeyingLab/VAgentX-Bench)<br>
  Yuxi Chen et al. · National University of Singapore
- <a id="paper-d4331b3961b3847a"></a>**Variance Reduction in LLM Evaluation via Unbiased Adaptive Allocation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.43785)* · [Paper](https://arxiv.org/abs/2612.43785) · [Code](https://github.com/THU-Agent/efficient-agent-eval-pub)<br>
  Hao Hu, Xander Xu, Jin Hao, Jia Li · Tsinghua University; Alibaba Group
- <a id="paper-644098a7aa74502f"></a>**VerifierBench: Benchmarking the Generation of Executable Verifiers for LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.28679)* · [Paper](https://arxiv.org/abs/2610.28679) · [Project](https://verifierbench.github.io/) · [Dataset](https://huggingface.co/datasets/Catherine1213/VerifierBench) · [Code](https://github.com/DwanZhang-AI/verifier-suite)<br>
  Jianing Yin et al. · University of Pennsylvania; University of Illinois at Urbana-Champaign; University of California, Berkeley; +2 institutions
- <a id="paper-470002b7936bc806"></a>**VeriScope: Measuring Verification-Ready Verilog Artifacts** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.01356)* · [Paper](https://arxiv.org/abs/2612.01356) · [Code](https://github.com/zwpride/VeriScope) · [HF Model](https://huggingface.co/Multilingual-Multimodal-NLP/IndustrialCoder) · [HF Model](https://huggingface.co/Multilingual-Multimodal-NLP/IndustrialCoder-Thinking)<br>
  Wei Zhang et al. · Beihang University; IQuest Research; Shanghai Jiao Tong University; +1 institutions
- <a id="paper-11961611e4b4838a"></a>**VerticalExploit: Will Agents Exploit to Finish the Job?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08340)* · [Paper](https://arxiv.org/abs/2612.08340) · [Code](https://github.com/actava-ai/verticalexploit) · [Dataset](https://huggingface.co/datasets/actava/verticalexploit)<br>
  Haolin Chen et al. · ACTAVA; Recursive Superintelligence; University of Illinois Urbana-Champaign
- <a id="paper-66f97a9f5131d1df"></a>**VibePrevisBench: Evaluating Agentic Coding for 4D Scene Generation in Blender** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.15789)* · [Paper](https://arxiv.org/abs/2611.15789) · [Project](https://vibeprevisbench.github.io/) · [Code](https://github.com/vibeprevisbench/vibeprevisbench) · [Dataset](https://huggingface.co/datasets/Kling-Keye/vibeprevisbench)<br>
  Yuzhe Chen et al. · Tianjin University; Kling AI; Beijing University of Posts and Telecommunications; +2 institutions
- <a id="paper-282f8f39baa392ae"></a>**VibeTraining-Bench: Data-Trainer-Harness Co-Design for Iterative System Improvement** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26342)* · [Paper](https://arxiv.org/abs/2610.26342)<br>
  Ruotian Peng et al. · Zhejiang University; Westlake University; Alibaba Token Hub, Alibaba Group; +2 institutions
- <a id="paper-3d837a93510cc3fa"></a>**Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.17284)* · [Paper](https://arxiv.org/abs/2612.17284) · [Code](https://github.com/gmum/aot-cheat)<br>
  Jessica Bader et al. · Jagiellonian University, Doctoral School of Exact and Natural Sciences; Jagiellonian University, Jagiellonian Center for Artificial Intelligence; University of Copenhagen; +2 institutions
- <a id="paper-4d68faca4f6cd5bb"></a>**VideoMemBench: How Well Do MLLMs Remember in Video Conversations?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.40131)* · [Paper](https://arxiv.org/abs/2610.40131) · [Project](https://videomembench.github.io) · [Dataset](https://huggingface.co/datasets/VideoMemBench/data) · [Code](https://github.com/Oliiveralien/VideoMemBench)<br>
  Zhengdong Hu et al. · University of Technology Sydney; The Chinese University of Hong Kong; The Hong Kong University of Science and Technology; +1 institutions
- <a id="paper-2fa2fcaef01f9bc8"></a>**VisSearch-Bench: Evaluating Long Horizon Visual Search in Multimodal Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.04894)* · [Paper](https://arxiv.org/abs/2611.04894) · [Code](https://github.com/antins-labs/VisSearch-Bench-v1) · [Project](https://dingwu1021.github.io/VisSearch-Bench/) · [Dataset](https://huggingface.co/datasets/antins-labs/VisSearch-Bench-v1)<br>
  ZhengXian Wu et al. · Tsinghua University; Ant Group; Renmin University of China
- <a id="paper-1313ca747d97581e"></a>**VX-One: Typed, Calibrated Decision Heads for Real-Time Perimeter Triage - An empirical study of unknown-attack honesty, cascade gray zones, and calibration under drift** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.30090)* · [Paper](https://arxiv.org/abs/2610.30090)<br>
  Juan S. Santillana · Independent research
- <a id="paper-932948ee8940d484"></a>**WBench-Long: Benchmarking Interactive World Models from Minute to Hour** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05396)* · [Paper](https://arxiv.org/abs/2612.05396) · [Project](https://meituan-longcat.github.io/WBench/long/) · [Code](https://github.com/meituan-longcat/WBench) · [Dataset](https://huggingface.co/datasets/meituan-longcat/WBench-Long)<br>
  Kaining Ying et al. · Fudan University; Meituan Longcat Team
- <a id="paper-348b89b674130393"></a>**WebArena-Pro: A Heterogeneous, Multimodal, Reproducible Benchmark for Web Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.17955)* · [Paper](https://arxiv.org/abs/2611.17955) · [Project](https://webarena-pro.github.io)<br>
  Imene Kerboua et al. · INSA Lyon, LIRIS; Esker; Seoul National University; +7 institutions
- <a id="paper-90c1f5651ae090e7"></a>**webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.44359)* · [Paper](https://arxiv.org/abs/2612.44359) · [Code](https://github.com/NJUNLP/webProgramBench) · [Project](https://webprogrambench.com/)<br>
  Xuanwang Zhang et al. · National Key Laboratory for Novel Software Technology, Nanjing University, China; School of Artificial Intelligence, Nanjing University, China; SenseTime
- <a id="paper-956218a7d5976caf"></a>**WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.02298)* · [Paper](https://arxiv.org/abs/2612.02298) · [Project](https://ace-prism.github.io/WebRelay/)<br>
  Chenting Xu et al. · SenseTime Research; Peking University; Beijing Jiaotong University; +3 institutions
- <a id="paper-a72e8cdb2d44e91f"></a>**WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.39766)* · [Paper](https://arxiv.org/abs/2612.39766) · [Code](https://github.com/TIGER-AI-Lab/WebsiteBench) · [Project](https://website-bench.com/)<br>
  Yuxuan Zhang et al. · University of British Columbia; Vector Institute; Canada CIFAR AI Chair; +12 institutions
- <a id="paper-a837fe6a2ea82fd9"></a>**WeightBench: Evaluating Language Models as Weight-Space Programmers** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.18553)* · [Paper](https://arxiv.org/abs/2611.18553) · [Code](https://github.com/Aayush-Marasini/WeightBench)<br>
  Aayush Marasini, Barsat Khadka, Nick Rahimi · The University of Southern Mississippi
- <a id="paper-1ac0fd8bdbce694e"></a>**What Carries Forward After Failure? Budgeted Recursive Self-Improvement in Embodied Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.08379)* · [Paper](https://arxiv.org/abs/2612.08379)<br>
  Hanbo Ma et al. · The University of Manchester; University College London; Southeast University
- <a id="paper-fea13ed16e4d86a0"></a>**What Effort Level Should I Choose? On the Economics of Reasoning Effort in LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34491)* · [Paper](https://arxiv.org/abs/2610.34491) · [Code](https://github.com/KaiserWhoLearns/ReasoningEffortLLM)<br>
  Kaiser Sun et al. · Johns Hopkins University; Together AI; Cornell University
- <a id="paper-50a61e6755383909"></a>**What Formal and Natural-Language Representations of Mathematics Share: A Lean-Verified Analysis through the Lens of the Platonic Representation Hypothesis** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.31683)* · [Paper](https://arxiv.org/abs/2612.31683) · [Code](https://github.com/fatihkutlu/lean-english-alignment)<br>
  Fatih Kutlu · Department of Artificial Intelligence and Robotics, Van Yüzüncü Yıl University
- <a id="paper-8a0eeb5ba9e784b8"></a>**What Outcome RL Buys: Finishing, Reliability, Rarely Reach** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34894)* · [Paper](https://arxiv.org/abs/2610.34894) · [Code](https://github.com/shanyang-me/outcome-rl-buys) · [Project](https://shanyang.me/what-outcome-rl-buys/)<br>
  Shan Yang · Individual Researcher
- <a id="paper-671ee004118e47c1"></a>**What Transfers to Action: Linking VLM Capabilities to VLA Performance** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.05699)* · [Paper](https://arxiv.org/abs/2612.05699) · [HF Model](https://huggingface.co/VLM-VLA/VLM-VLA)<br>
  Pengyu Yan et al. · Zhejiang University; The University of Hong Kong; Huazhong University of Science and Technology; +1 institutions
- <a id="paper-f30aa5f207baccbb"></a>**WhatWorkedBench: Benchmarking Experimental Understanding in AI Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2609.27490)* · [Paper](https://arxiv.org/abs/2609.27490) · [Project](https://ethanning.github.io/WhatWorkedBench/) · [Code](https://github.com/EthanNing/WhatWorkedBench)<br>
  Jingjie Ning, Xueqi Li, Yibo Kong, Dongting Li · Carnegie Mellon University; Tsinghua University
- <a id="paper-6b18a66f867652ec"></a>**When Does Latent Prediction Error Support Physical Surprise Claims in Video World Models?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.01815)* · [Paper](https://arxiv.org/abs/2611.01815) · [Code](https://github.com/3-ml/jepa-surprise)<br>
  Anton Hristov, Aleksandar Slavov, Vasil Vasilev · Technology School Electronic Systems (TUES); Baba Tonka High School of Mathematics
- <a id="paper-cb208239b46c2862"></a>**When Does Temporal Grounding Help Video Reasoning?** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.37452)* · [Paper](https://arxiv.org/abs/2611.37452) · [Project](https://shuyansy.github.io/TGR-Reliance/) · [Code](https://github.com/shuyansy/TGR-Reliance) · [Dataset](https://huggingface.co/datasets/sy1998/EviCe) · [Dataset](https://huggingface.co/datasets/sy1998/ReliaNeedle) · [HF Model](https://huggingface.co/sy1998/TGR-Reliance-Qwen2.5-VL-7B)<br>
  Yan Shu et al. · University of Trento
- <a id="paper-0556eb8bafc5c758"></a>**When Expert Disagreement Hurts: Prestige and Selectivity in LLM Decision Revision** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.16694)* · [Paper](https://arxiv.org/abs/2611.16694) · [Code](https://github.com/yupengtang/when-expert-disagreement-hurts) · [Project](https://yupengtang.github.io/when-expert-disagreement-hurts/)<br>
  Yupeng Tang, Mingfeng Lin · Georgia Institute of Technology
- <a id="paper-9b9d141934a8fe52"></a>**When Normality Shifts: Multi-Level WavLM Modeling for Open-World Audio Deepfake Detection** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.11465)* · [Paper](https://arxiv.org/abs/2611.11465)<br>
  Daniel Niekurzak et al. · Czestochowa University of Technology; Sungkyunkwan University; AGH University of Krakow
- <a id="paper-118208f19846026e"></a>**When Offline Evaluation Picks the Wrong In-Context Agent** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45616)* · [Paper](https://arxiv.org/abs/2612.45616) · [Code](https://github.com/kyrozepto/offline-agent-selection) · [Project](https://kyrozepto.github.io/offline-agent-selection/)<br>
  Bahiskara Ananda Arryanto · Universitas Pembangunan Nasional “Veteran” Jawa Timur
- <a id="paper-c787dde2d5247292"></a>**When Visible Rules Fail: Rule Violations and Safeguards in Self-Evolving Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.32722)* · [Paper](https://arxiv.org/abs/2612.32722)<br>
  Binghang Lu et al. · Purdue University; University of Illinois Urbana-Champaign; Brown University; +2 institutions
- <a id="paper-6c6c033df58843d2"></a>**Where Causal Discovery Breaks on Real Data: Measuring the Assumptions One Property at a Time** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.00484)* · [Paper](https://arxiv.org/abs/2611.00484)<br>
  Padmaja Jonnalagedda, Avinash Baidya, Ruocheng Guo, Kamalika Das · Intuit AI Research; Microsoft
- <a id="paper-4f6e0f0aac76178e"></a>**Where is Physical RSI capability from? An Observational Scaling Law of LLM-as-policy** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.26848)* · [Paper](https://arxiv.org/abs/2610.26848) · [Project](https://physrsi-eval.github.io/)<br>
  Zekai Li et al. · Galbot Team
- <a id="paper-b0cf3a2a2ea69649"></a>**Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.39847)* · [Paper](https://arxiv.org/abs/2611.39847)<br>
  Bowen Fang et al. · New Laboratory of Pattern Recognition (NLPR), Institute of Automation, Chinese Academy of Sciences; School of Artificial Intelligence, University of Chinese Academy of Sciences; Zhongguancun Academy; +3 institutions
- <a id="paper-8a1c222c2e75ab21"></a>**Which Failure Does an Intervention Repair? When Agent Interventions Help, and Where Self-Evolving Skills Stall** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29290)* · [Paper](https://arxiv.org/abs/2611.29290) · [Code](https://github.com/Zihan-Zoe/same-skill-different-harness) · [Dataset](https://huggingface.co/datasets/Zihan-Zoe/same-skill-different-harness)<br>
  Zihan Jin et al. · University of Southern California; Amazon
- <a id="paper-e01b4af04a3b1c9b"></a>**Who Makes the Decision? Auditing an Agentic LLM Pipeline for Illicit Cryptocurrency Transaction Monitoring** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.29829)* · [Paper](https://arxiv.org/abs/2611.29829)<br>
  Vaishnavi Chaughule et al. · Northeastern University; Meta; Apple
- <a id="paper-006a4488e98d6fb7"></a>**Why Do LLMs Help with Scientific Misconduct Requests and What to Do About It?: Increasing the Trustworthiness of AI for Science** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.25492)* · [Paper](https://arxiv.org/abs/2611.25492)<br>
  Almene De Meran Meguimtsop, Daniel E. Acuna · Department of Computer Science, University of Colorado Boulder; Center for AI in Knowledge Institutions (AIKI), University of Colorado Boulder; ReviewerZero AI Inc.
- <a id="paper-da00803918c5dd70"></a>**WingBench: Benchmarking How AI Agents Search for Better Designs** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.28418)* · [Paper](https://arxiv.org/abs/2611.28418) · [Code](https://github.com/davidxia3/wingbench) · [Project](https://davidxia3.github.io/wingbench/)<br>
  Yiming Yang et al. · Northwestern University; University of Illinois at Urbana-Champaign; Technical University of Munich
- <a id="paper-a52fd92f63f3bd7a"></a>**WMIP: A Working-Memory-Inspired Programmable Probe of Cumulative State Tracking in Large Language Models** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2603.27343)* · [Paper](https://arxiv.org/abs/2603.27343) · [Code](https://github.com/dengzhe-hou/WMIP) · [Project](https://dengzhe-hou.github.io/WMIP/) · [Dataset](https://huggingface.co/datasets/dengzhe-hou/WMIP)<br>
  Dengzhe Hou et al. · Tohoku University; Lappeenranta-Lahti University of Technology LUT; Texas A&M University; +1 institutions
- <a id="paper-cbecf56ad4490272"></a>**WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.29238)* · [Paper](https://arxiv.org/abs/2612.29238) · [Project](https://openenvision.org/WorldAtlas) · [Code](https://github.com/OpenEnvision/WorldAtlas) · [Dataset](https://huggingface.co/datasets/OpenEnvisionLab/WorldAtlas)<br>
  OpenEnvision et al. · NTU; OpenEnvision; UCSD; +5 institutions
- <a id="paper-9a49d3beba62948e"></a>**WorldLeague: Benchmarking Physical Agency** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.30989)* · [Paper](https://arxiv.org/abs/2611.30989) · [Project](https://xyangzhou.github.io/WorldLeague) · [Dataset](https://huggingface.co/datasets/xyangzhou/WorldLeague) · [Code](https://github.com/xyangzhou/WorldLeague)<br>
  Xinyang Zhou, Qi Li, Xinchao Wang · xML Lab, National University of Singapore
- <a id="paper-ac41f47b57fbd3d7"></a>**WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.41757)* · [Paper](https://arxiv.org/abs/2611.41757) · [Project](https://alibaba-damo-academy.github.io/WorldOlympiad/) · [Code](https://github.com/alibaba-damo-academy/WorldOlympiad) · [Dataset](https://huggingface.co/datasets/Chengzhiwww/WorldOlympiad2.0)<br>
  Chengzhi Wang et al. · Zhejiang University; TRE, Alibaba Group; Monash University; +2 institutions
- <a id="paper-3c56ba0d896a7404"></a>**WORTH Benchmark: Evidence Discovery under Not-Fully-Cooperative Information -- A Two-Episode Pilot** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.27597)* · [Paper](https://arxiv.org/abs/2610.27597)<br>
  Bo Zou, Chao Xu · Bread Studio
- <a id="paper-a8fa3ebf87f3add7"></a>**YANAMI: A Large-Scale Multimodal Dataset and Benchmark for Multiturn Stateful Interaction** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2611.05280)* · [Paper](https://arxiv.org/abs/2611.05280) · [Project](https://rowletqwq.github.io/YANAMI)<br>
  Shengyu Wang et al. · The Hong Kong University of Science and Technology; Independent Researcher; The University of Melbourne; +7 institutions
- <a id="paper-02eac071a6a0b020"></a>**Your Benchmark Is an Empirical Measure Over Difficulty** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.29927)* · [Paper](https://arxiv.org/abs/2610.29927) · [Project](https://benchmark-difficulty-measure.github.io/) · [Code](https://github.com/ASTRAL-Group/benchmark-difficulty-measure) · [Dataset](https://huggingface.co/datasets/Yifan99/BenchFill)<br>
  Yifan Sun et al. · University of Illinois Urbana-Champaign; University of California San Diego; New York University
- <a id="paper-be1dadad5fd61d9f"></a>**Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2612.45789)* · [Paper](https://arxiv.org/abs/2612.45789)<br>
  Lalit Yadav, Swaitlana Agnihotri · Independent Researchers
- <a id="paper-ade9af525e3953af"></a>**Δτ-Bench: Pushing Agents Toward a Moving Capability** · *[arXiv 2026 (preprint)](https://arxiv.org/abs/2610.34238)* · [Paper](https://arxiv.org/abs/2610.34238) · [Code](https://github.com/zjunlp/delta-tau-bench) · [Dataset](https://huggingface.co/datasets/zjunlp/delta-tau-bench)<br>
  Shuofei Qiao et al. · Zhejiang University; University College London

### 2025

- <a id="d02"></a>**BoxingGym: Benchmarking Progress in Automated Experimental Design and Model Discovery** · *[NeurIPS SEA Workshop 2025](https://openreview.net/forum?id=TgobzsU03X)* · [Paper](https://arxiv.org/abs/2501.01540) · [Code](https://github.com/kanishkg/boxing-gym)<br>
  Kanishk Gandhi et al. · Stanford University
- <a id="c10"></a>**CausalARC: Abstract Reasoning with Causal World Models** · *[NeurIPS LAW Workshop 2025](https://arxiv.org/abs/2509.03636)* · [Paper](https://arxiv.org/abs/2509.03636) · [Code](https://github.com/jmaasch/causal_arc) · [Project](https://jmaasch.github.io/carc/) · [HF Dataset](https://huggingface.co/datasets/jmaasch/causal_arc)<br>
  Jacqueline Maasch, John Kalantari, Kia Khezeli · Cornell Tech; YRIKKA
- <a id="d04"></a>**DiscoveryBench: Towards Data-Driven Discovery with Large Language Models** · *[ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/0d70af566e69f1dfb687791ecf955e28-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2407.01725) · [Code](https://github.com/EnvCommons/DiscoveryBench) · [HF Dataset](https://huggingface.co/datasets/allenai/discoverybench)<br>
  Bodhisattwa Prasad Majumder et al. · Allen Institute for AI; OpenLocus; University of Massachusetts Amherst
- <a id="llm-srbench"></a>**LLM-SRBench: A New Benchmark for Scientific Equation Discovery with Large Language Models** · *[ICML 2025](https://proceedings.mlr.press/v267/shojaee25a.html)* · [Paper](https://arxiv.org/abs/2504.10415) · [Code](https://github.com/deep-symbolic-mathematics/llm-srbench) · [HF Dataset](https://huggingface.co/datasets/nnheui/llm-srbench)<br>
  Parshin Shojaee et al. · Virginia Tech; VinUniversity; Carnegie Mellon University; +1 institutions
- <a id="mle-bench"></a>**MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering** · *[ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/7e3767db483c942b883eb4f8cfb74e31-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2410.07095) · [Code](https://github.com/openai/mle-bench/)<br>
  Jun Shern Chan et al. · OpenAI
- <a id="mlgym"></a>**MLGym: A New Framework and Benchmark for Advancing AI Research Agents** · *[COLM 2025](https://openreview.net/pdf/75f6e6aa5276a0b93fd3859ec7b41c92ee79cea8.pdf)* · [Paper](https://arxiv.org/abs/2502.14499) · [Code](https://github.com/facebookresearch/MLGym)<br>
  Deepak Nathani et al. · Meta; University of California, Santa Barbara; University College London; +2 institutions
- <a id="mlrc-bench"></a>**MLRC-Bench: Can Language Agents Solve Machine Learning Research Challenges?** · *[NeurIPS Datasets and Benchmarks 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/82c96f3c90741ef2c9b248e65d9b5db0-Abstract-Datasets_and_Benchmarks_Track.html)* · [Paper](https://arxiv.org/abs/2504.09702) · [Code](https://github.com/yunx-z/MLRC-Bench)<br>
  Yunxiang Zhang et al. · University of Michigan; LG AI Research; University of Illinois Chicago
- <a id="paperbench"></a>**PaperBench: Evaluating AI's Ability to Replicate AI Research** · *[ICML 2025](https://proceedings.mlr.press/v267/starace25a.html)* · [Paper](https://arxiv.org/abs/2504.01848) · [Code](https://github.com/openai/preparedness/tree/main/project/paperbench)<br>
  Giulio Starace et al. · OpenAI
- <a id="re-bench"></a>**RE-Bench: Evaluating frontier AI R&D capabilities of language model agents against human experts** · *[ICML 2025](https://proceedings.mlr.press/v267/wijk25a.html)* · [Paper](https://arxiv.org/abs/2411.15114) · [Code](https://github.com/METR/ai-rd-tasks)<br>
  Hjalmar Wijk et al. · METR
- <a id="scienceagentbench"></a>**ScienceAgentBench: Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery** · *[ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/f12b4df26344f3be803c06b555252efe-Abstract-Conference.html)* · [Paper](https://arxiv.org/abs/2410.05080) · [Code](https://github.com/OSU-NLP-Group/ScienceAgentBench) · [Project](https://osu-nlp-group.github.io/ScienceAgentBench/) · [HF Dataset](https://huggingface.co/datasets/osunlp/ScienceAgentBench)<br>
  Ziru Chen et al. · The Ohio State University; University of Wisconsin–Madison
- <a id="c12"></a>**The Causal Chambers: Real Physical Systems as a Testbed for AI Methodology** · *[Nature Machine Intelligence 2025](https://www.nature.com/articles/s42256-024-00964-x)* · [Paper](https://arxiv.org/abs/2404.11341) · [Code](https://github.com/juangamella/causal-chamber-package) · [Data](https://github.com/juangamella/causal-chamber) · [Remote lab](https://www.causalchamber.ai/index.html) · [Experiments](https://github.com/juangamella/causal-chamber-paper)<br>
  Juan L. Gamella, Jonas Peters, Peter Bühlmann · ETH Zurich
- <a id="kosmos-audit"></a>**When AI Does Science: Evaluating the Autonomous AI Scientist KOSMOS in Radiation Biology** · *[arXiv 2025 (preprint)](https://arxiv.org/abs/2511.13825)* · [Paper](https://arxiv.org/abs/2511.13825)<br>
  Humza Nusrat, Omar Nusrat · Henry Ford Health; Michigan State University; Toronto Metropolitan University

### 2024

- <a id="d01"></a>**DiscoveryWorld A Virtual Environment for Developing and Evaluating Automated Scientific Discovery Agents** · *[NeurIPS Datasets and Benchmarks 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/13836f251823945316ae067350a5c366-Abstract-Datasets_and_Benchmarks_Track.html)* · [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/13836f251823945316ae067350a5c366-Abstract-Datasets_and_Benchmarks_Track.html) · [Code](https://github.com/allenai/discoveryworld)<br>
  Peter Jansen et al. · Allen Institute for AI; Microsoft Research; University of Arizona

### 2022

- <a id="genedisco"></a>**GeneDisco: A Benchmark for Experimental Design in Drug Discovery** · *[ICLR 2022](https://openreview.net/pdf/46263f4b010fc363d4351c09cb675b69418c8680.pdf)* · [Paper](https://arxiv.org/abs/2110.11875) · [Code](https://github.com/genedisco/genedisco)<br>
  Arash Mehrjou et al. · GlaxoSmithKline; MIT; University of Oxford; +2 institutions
- <a id="scienceworld"></a>**ScienceWorld: Is your Agent Smarter than a 5th Grader?** · *[EMNLP 2022](https://aclanthology.org/2022.emnlp-main.775/)* · [Paper](https://arxiv.org/abs/2203.07540) · [Code](https://github.com/allenai/ScienceWorld)<br>
  Ruoyao Wang, Peter Jansen, Marc-Alexandre Côté, Prithviraj Ammanabrolu · University of Arizona; Microsoft Research; Allen Institute for AI

[↑ Contents](#contents)

<a id="related"></a>

## 🔗 Related Lists

- [Awesome LLM Scientific Discovery](https://github.com/HKUST-KnowComp/Awesome-LLM-Scientific-Discovery) — Scientific-method and autonomy taxonomy.
- [Awesome Open-Ended AI](https://github.com/jennyzzt/awesome-open-ended) — Open-ended learning, environment generation and evolution.
- [Awesome Self-Improving Agents](https://github.com/selfimproving-agent/Awesome-Self-Improving-Agents) — Foundation-model versus scaffolding improvement.
- [Awesome AI Scientist](https://github.com/ResearAI/Awesome-AI-Scientist) — Research lifecycle and scientific agent systems.
- [Awesome AI Scientists](https://github.com/tsinghua-fib-lab/Awesome-AI-Scientists) — Functional roles, collaboration and research domains.
- [Awesome Test-Time LLMs](https://github.com/Dereck0602/Awesome_Test_Time_LLMs) — Earlier test-time computing literature; supplement recent papers.
- [Awesome LLM Causal Reasoning](https://github.com/chendl02/Awesome-LLM-Causal-Reasoning) — Language models and causal reasoning.
- [Awesome Causal Discovery](https://github.com/Ewillingfly/AwesomeCausalDiscovery) — Broader causal-discovery methods.

<a id="contributing"></a>

## 🤝 Contributing

Suggestions and corrections are welcome. Prefer primary papers and author explanations; merge related artifacts into one entry. See the [contribution guide](CONTRIBUTING.md).
