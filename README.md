### Hi there 👋

I'm George, an MSc Computer Science student at **ETH Zurich** (Machine Intelligence, with a minor in Theoretical Computer Science) and a part-time **AI Researcher at FHNW**. I've been writing code since 2016, starting as a software engineering apprentice in payments at UBS.

I'm interested in all of **machine learning**. That includes the basics like linear classifiers, regression and decision trees, neural networks like MLPs, CNNs and RNNs, and newer models like transformers, linear attention, autoencoders and diffusion models. I've also worked on graph neural networks, reinforcement learning and robotics. I enjoy the maths behind it all, and the systems needed to train large models, like data, tensor and pipeline parallelism and mixed precision.

I also love **algorithms**, especially dynamic programming, greedy algorithms, graph algorithms, and linear and integer programming. At heart, I'm still a **software engineer** who cares about clean, simple code and good tooling.

<a href="https://www.georgerowlands.ch">
  <img src="https://img.shields.io/badge/My_Website-7f39fb?style=for-the-badge&logo=googlechrome&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/georgerowlands/">
  <img src="https://img.shields.io/badge/linkedin-0077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="https://scholar.google.com/citations?user=_NDsCqkAAAAJ&hl=en">
  <img src="https://img.shields.io/badge/Google_Scholar-4285F4.svg?style=for-the-badge&logo=googlescholar&logoColor=white"/>
</a>

<p align="center">
  <img src="assets/scatter-plot.gif" alt="Animated ASCII scatter plot: points land one by one, then a trend line is drawn through them">
</p>

### 🔬 Projects

| | Project | |
|---|---|---|
| ⚡ | **[Linear Attention Architectures](https://arxiv.org/abs/2607.07953)** | DeltaNet, Gated DeltaNet, Kimi Delta Attention and Gated DeltaNet-2 vs. softmax attention at up to 3B parameters / 60B tokens. Custom Triton kernels and new cross-layer routing (CLER, CLVR). |
| 🔁 | **What Gradient Descent Misses** *(coming soon)* | Looped transformers and weight programming. |
| 🤖 | **Open Cloth** | Teaching an SO-101 robot arm to fold towels with a diffusion policy. |
| 🕵️ | **MicroScope** | Runtime monitoring of AI agents: catching hidden sabotage in long-horizon tool-use trajectories with open, locally deployable models across scales, compared with frontier models. |
| 🎓 | **FHNW AI Tutor** | An AI tutor for FHNW students, built as a production multimodal RAG system over 2k+ course sources (Docling, VLM descriptions of images and tables, hybrid retrieval, vLLM): +15.7% answer correctness over text-only RAG and +40.5% over GPT-5 with web search. |
| 🚀 | **Efficient Training and Serving of an 8B LLM** | Pretraining an 8B model with Megatron-LM on 32 GPUs. FP8 training and fused attention kernels gave a 77% throughput speedup, and with it a lower loss in the same time budget. We also compared AdamW with Muon. For serving, TurboQuant KV-cache compression allowed 1.4–1.5× longer context while keeping long-context recall. |
| 🦕 | **Dinosaurs Sinking in the Deep End** | Monocular depth estimation with a frozen DINOv3 encoder and DPT, UNet++ and MLP decoders, compared against Depth Anything V2 and V3, both zero-shot and fine-tuned. We also tried data filtering and pseudo-labels from Depth Anything V2. For sharper depth edges at object boundaries, we built a mask-aware decoder with a custom mask head, FiLM conditioning and an edge alignment loss. |
| 🚗 | **YOCO: You Only Crash Once** | Computer vision for autonomous driving: semantic segmentation with DeepLabV3+ and 3D point-cloud perception with PointNet++. |

<p align="center"><img src="./assets/separator.png" alt="" width="100%"/></p>

### 🌱 My Digital Garden

My [digital garden](https://georgerowlands.ch/notes) holds hundreds of interlinked notes on machine learning, algorithms and computer science, and the maths that holds it all together. Unlike a blog, nothing in it is ever finished: notes are rewritten, split and linked as I learn, and every link becomes an edge in a knowledge graph you can wander.

It has been rebuilt a few times:

- **2021 · [MkDocs](https://www.mkdocs.org/)** ([source](https://github.com/DarthVeigar/digital-garden-mkdocs)): notes written in [Obsidian](https://obsidian.md/) and published with the Material theme.
- **2022 · [Docusaurus](https://docusaurus.io/)** ([source](https://github.com/DarthVeigar/digital-garden-docusaurus)): the notes moved into my personal website. Jupyter notebooks were converted into pages automatically, and I started drawing diagrams with PlantUML.
- **2023 · [Nextra](https://nextra.site/)** ([source](https://github.com/DarthVeigar/digital-garden-nextra)): markdown with JSX components, custom callouts, and "the hound", my own notebook converter that barked whenever it converted a changed notebook.
- **2026 · LLM wiki** ([source](https://github.com/DarthVeigar/georgerowlands.ch)): a complete rebuild around Andrej Karpathy's [LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern, tended by me and an AI gardener. The notes are back in an Obsidian vault of plain markdown, so the garden has come full circle.

The tooling behind the current version:

- 🔎 **Hybrid search for agents:** BM25 and vector search fused into one ranking, with a local Qwen3 embedding model on the GPU and a LanceDB index.
- 🧹 **A linter** that checks every link, figure and notebook embed, so nothing silently breaks.
- 🕸️ **A SvelteKit site** with KaTeX maths rendered at build time, callouts, a knowledge graph, instant Pagefind search, and notebook cells that run live in the browser.
- 🎞️ **Figures drawn in code** with manim, using the same LaTeX notation as the notes.

<p align="center"><img src="./assets/separator.png" alt="" width="100%"/></p>

### 🧑‍🏫 Teaching

I've taught the Programming in Python course at FHNW and supported the Natural Language Processing course there. I also created and ran the hands-on [Cleantech RAG](https://github.com/DarthVeigar/Cleantech-RAG) workshop at [SwissText](https://www.swisstext.org/) and [SDS](https://sds2024.ch/). At the I4DS journal club, I've led sessions on Segment Anything, decision models, graph neural networks, and efficient ML such as quantization and pruning.

<p align="center"><img src="./assets/separator.png" alt="" width="100%"/></p>

### 🏠 Self-hosting

I run my own infrastructure. At home, a TrueNAS server runs Jellyfin for films and series and Immich for my photo library, amongst other things. In the cloud, a Hetzner server hosts my digital garden and the modded Minecraft servers I build and maintain for friends.

<p align="center"><img src="./assets/separator.png" alt="" width="100%"/></p>

### 🛠️ Toolbox

**Languages:** Python, TypeScript, JavaScript, Java, C++, C, C#, SQL<br/>
**Machine learning:** PyTorch, Hugging Face Transformers, scikit-learn, pandas, Weights & Biases, multimodal RAG, LLM evaluation<br/>
**Systems for ML:** distributed training (DP/TP/PP), Megatron-LM, FP8, Triton, vLLM, SLURM<br/>
**Web & software:** SvelteKit, React, Next.js, Node.js, Bun, Tailwind CSS, Spring, Django, uv, TDD, Scrum<br/>
**Infrastructure:** Docker, Linux, TrueNAS, Portainer, Hetzner Cloud, Git, CI/CD

<p align="center">
  <img src="assets/page-404.gif" alt="Animated ASCII 404 page: a lost satellite drifting through the stars" width="720">
</p>
