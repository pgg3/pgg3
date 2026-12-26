# Ping Guo (郭平)

**Chief AI Scientist**, [Hong Kong Yuwin Technology Co., Ltd.](https://yuyi-hk.com/)  
Formerly Postdoctoral Fellow & Ph.D. in Computer Science, City University of Hong Kong (supervised by Prof. Qingfu Zhang, IEEE Fellow)

[**Website (`guo-ping.com`)**](https://guo-ping.com/) · [**CV (PDF)**](https://guo-ping.com/cv.pdf) · [**Project Pages (`papers.guo-ping.com`)**](https://papers.guo-ping.com/) · [**Google Scholar**](https://scholar.google.com/citations?user=bFWv-bAAAAAJ) · [**Hugging Face**](https://huggingface.co/pgg3) · [**ORCID**](https://orcid.org/0000-0001-5412-914X) · [**DBLP**](https://dblp.org/pid/33/5440-7.html) · [**LinkedIn**](https://www.linkedin.com/in/ping-guo-47730b280)

---

### Research Focus

> *I study how foundation models can reason over long sequences with **constant memory**.*

My research focuses on the **architecture and mathematical optimization theory of constant-memory foundation models**—unifying information theory, high-dimensional manifold geometry, and nonconvex Pareto optimization to compress unbounded long-horizon reasoning and multimodal perception into fixed capacity budgets:

- **Constant-Memory Sequence Architectures** — Spherical-cap zero-drift selective erasure, survival-time positional geometry, and $\mathcal{O}(1)$-memory scaling laws across 256K+ contexts.
- **Rate-Adaptive Representations & Bounded-Budget Synthesis** — Maximum-entropy shaping, closed-form spectral alignment, and LLM-driven symbolic/kernel/RTL synthesis under strict evaluation budgets.
- **Nonconvex Pareto Optimization & Embodied Edge Systems** — Shared-bottleneck Pareto optimization without multiplying model copies, validated on edge LLM runtimes and autonomous robots.

---

### Open-Source Software, Models & Embodied Systems

| Project | Stack / Scope | Highlights & Links |
| :--- | :--- | :--- |
| [**Delta-Softmax**](https://github.com/pgg3/delta-softmax) | `CUDA Triton · Metal · Qwen3.5-9B` | Key-selective erasure achieving **0.0 B/tok** memory growth across **262K** tokens (+0.38% params, beating full KV on LongBench v2) · [HF Models](https://huggingface.co/pgg3/Qwen3.5-9B-DeltaSoftmax) · [Interactive Demo](https://papers.guo-ping.com/delta-softmax/) |
| [**vLLM-Orin**](https://github.com/YuyiRobotLab/vllm-orin-release) | `vLLM 0.19 · CUDA 12.6 · Jetson Orin` | High-throughput edge LLM inference runtime, pre-built wheels & Docker images for NVIDIA Jetson Orin (SM 8.7) · [Hugging Face](https://huggingface.co/YuyiRobot/vllm-jetson-orin) |
| [**EvoToolkit**](https://github.com/pgg3/evotoolkit) | `Python · MIT License` | Unified library for evolutionary search and LLM-driven symbolic, algorithmic, and kernel synthesis · [Documentation](https://evotoolkit.readthedocs.io/) |
| [**YuYiDuck**](https://yuyi-hk.com/#yuyiduck) | `MuJoCo RL · Sim-to-Real Biped` | Compact bipedal robot with staged sim-to-real gait validation, walking, turning, and autonomous fall recovery · [3D & Hardware Demo](https://yuyi-hk.com/#yuyiduck) |
| [**Yuwin Y7**](https://yuyi-hk.com/robots/y7/) & [**U7**](https://yuyi-hk.com/robots/u7/) | `Embodied Infrastructure Robotics` | Urban rail security robot (X-ray assistance, stereo depth, 60 Hz safety shield) & 24/7 substation inspection robot (±20 mm LiDAR SLAM, ≥16 MP optical array) |

---

### Selected Publications

*\* Equal contribution; † Corresponding author. Full list of publications & BibTeX: [guo-ping.com/publications.html](https://guo-ping.com/publications.html)*

- **[arXiv 2026]** **Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling**  
  **P. Guo**, T. Zhang, R. Zhang, X. Song, X. Lin†, M. Yuan · [[arXiv]](https://arxiv.org/abs/2612.20844) [[Project Page]](https://papers.guo-ping.com/delta-softmax/) [[Code]](https://github.com/pgg3/delta-softmax) [[Models]](https://huggingface.co/pgg3/Qwen3.5-9B-DeltaSoftmax)
- **[CVPR 2026]** **Few-for-Many Personalized Federated Learning**  
  **P. Guo**, T. Zhang, X. Lin, X. Li, Z.-R. Tang, Q. Zhang · [[arXiv]](https://arxiv.org/abs/2603.11992) [[CVF]](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_Few-for-Many_Personalized_Federated_Learning_CVPR_2026_paper.html) [[Code]](https://github.com/pgg3/FedFew)
- **[NeurIPS 2026]** **Quality-Diversity Optimization as Multi-Objective Optimization**  
  X. Lin\*, **P. Guo**\*, Y. Liu, B. Xue, Q. Zhang, J. Sun · [[arXiv]](https://arxiv.org/abs/2602.00478) [[OpenReview]](https://openreview.net/forum?id=Mh007MnyEG)
- **[NeurIPS 2026]** **Tree Sampling for Reinforcement Learning in Automated Algorithm Design with LLMs**  
  R. Zhang, **P. Guo**†, L. Lin, Z. Lu, Q. Zhang · [[arXiv]](https://arxiv.org/abs/2611.39893) [[OpenReview]](https://openreview.net/forum?id=Doxqy5ndUy) [[Code]](https://github.com/RayZhhh/atpo-aad)
- **[AAAI 2026]** **CoEvo: Continual Evolution of Symbolic Solutions Using Large Language Models**  
  **P. Guo**, Q. Zhang, X. Lin · [[arXiv]](https://arxiv.org/abs/2412.18890) [[DOI]](https://doi.org/10.1609/aaai.v40i3.37160) [[Code]](https://github.com/pgg3/CoEvo)
- **[NeurIPS 2025]** **SymRTLO: Enhancing RTL Code Optimization with LLMs and Neuron-Inspired Symbolic Reasoning**  
  Y. Wang\*, W. Ye\*, **P. Guo**\*, Y. He\*, et al., Q. Zhang, G. Qu, A. Li · [[arXiv]](https://arxiv.org/abs/2504.10369) [[Code]](https://github.com/NellyW8/SymRTLO)
- **[CVPR 2025]** **MOS-Attack: A Scalable Multi-Objective Adversarial Attack Framework**  
  **P. Guo**, C. Gong, X. Lin, F. Liu, Z. Lu, Q. Zhang, Z. Wang · [[arXiv]](https://arxiv.org/abs/2501.07251) [[DOI]](https://doi.org/10.1109/CVPR52734.2025.00475) [[Code]](https://github.com/pgg3/MOS-Attack)
