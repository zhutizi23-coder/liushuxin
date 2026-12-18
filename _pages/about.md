---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# 👋🏻 Welcome!

Hello! I am **Shuxin Liu (刘舒馨)**, a master's student in Artificial Intelligence at the **Hangzhou Institute for Advanced Study, University of Chinese Academy of Sciences (UCAS)**, under the supervision of Professor [Ou Wu](https://www.scholat.com/wuou). I received my bachelor's degree in Automation from **Hefei University of Technology (HFUT)**.

My research interests include **efficient LLM post-training, knowledge updating, and inference optimization**, with a focus on meta-learning-driven knowledge editing, causal-guided multi-layer editing, ripple-effect control, and coverage-calibrated KV cache compression. My work has been accepted at **NeurIPS, ACL, and ICLR**. I am also actively exploring **self-improving multimodal GUI agents**, reward modeling, and iterative training through multi-step interaction.

**I am currently seeking LLM / Agent Algorithm Internship opportunities. Please feel free to contact me via email ([liushuxin25@mails.ucas.ac.cn](mailto:liushuxin25@mails.ucas.ac.cn)).**

# 🔥 News

- *2026.12*: 🎉 One paper (**CORE**) accepted at **ICLR 2027**. *(Coverage-Calibrated KV Cache Retention and Compensation)*
- *2026.09*: 🏅 Received the **First-Class Scholarship** at the University of Chinese Academy of Sciences (UCAS).
- *2026.09*: 🎉 One paper (**MetaKE**) accepted at **NeurIPS 2026**. *(Bilevel Meta-Learning for Knowledge Editing)*
- *2026.04*: 🎉 One paper (**CAKE**) accepted at **ACL 2026** (Main Conference, Long Paper). *(Causal-Guided Adaptive Knowledge Editing)*
- *2025.09*: 🎓 Began my M.S. studies in Artificial Intelligence at the **HIAS, UCAS**.
- *2025.06*: 🎓 Graduated from **Hefei University of Technology** with a B.Eng. in Automation.
- *2024.09*: 🎉 Received a recommendation-based admission to the **HIAS, UCAS**, to pursue graduate study under Prof. Ou Wu.

# 📝 Publications

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">NeurIPS 2026</div>
<img src='images/metake.png' alt="MetaKE framework" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

**[MetaKE: Meta-Learning for Knowledge Editing Toward a Better Accuracy-Editability Trade-off](https://neurips.cc/virtual/2026/loc/sydney/poster/149932) (<span style="color: #d93025; font-weight: bold;">CCF-A</span>, First Author)** [[Code]](https://github.com/zhutizi23-coder/MetaKE)

**Shuxin Liu**, Di Gao, Ou Wu<sup>*</sup>

**Keywords:** Knowledge Editing · Bilevel Optimization · Meta-Learning

- Proposed **MetaKE**, a bilevel optimization framework for locate-then-edit knowledge editing that constructs a structured gradient surrogate from closed-form last-layer updates and injects downstream constraint feedback via virtual lookahead and feedback correction, enabling request-adaptive editing beyond uniform KL regularization.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">ACL 2026</div>
<img src='images/cake.png' alt="CAKE framework" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

**[CAKE: Causal-Guided Adaptive Knowledge Editing for LLMs](https://aclanthology.org/2026.acl-long.918/) (<span style="color: #d93025; font-weight: bold;">CCF-A</span>, First Author)**

**Shuxin Liu**, Jianhao Zhang

**Keywords:** Knowledge Editing · Causal Tracing · Adaptive Residual Allocation

- Proposed **CAKE** and the **Locate–Weight–Assign–Edit (LWAE)** paradigm for multi-layer knowledge editing, which quantifies layer-wise importance via causal tracing, adaptively allocates cross-layer residuals through constrained quadratic optimization to suppress recursive error accumulation, and derives a generalized weight-shift error bound.

</div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">ICLR 2027</div>
      <img src='images/core.png' alt="CORE framework" width="100%">
    </div>
  </div>
  <div class='paper-box-text' markdown="1">

**[One Distribution, Two Channels: Coverage-Calibrated KV Retention and Compensation](https://arxiv.org/abs/2610.02235) (<span style="color: #d93025; font-weight: bold;">CCF-A</span>, First Author)**

[[Code]](https://github.com/zhutizi23-coder/CORE)

**Shuxin Liu**, Qing Liu, Yi Du, Ou Wu<sup>*</sup>

**Keywords:** KV Cache Compression · Coverage Calibration · Long-Context Inference

- Proposed **CORE**, a fixed-budget KV cache compression framework that integrates query utility and log-determinant set coverage into a unified allocation distribution, jointly guiding Top-B KV retention and latent memory compensation.
- Derived a four-term pre-compensation error certificate and a mass-preserving write stability bound. Achieved average gains of **2.25 points** on RULER at 90% KV eviction and **2.30 points** on LongBench at 75% KV eviction over the strongest baselines.

  </div>
</div>

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Under Review</div>
<img src='images/jno.png' alt="JNO framework" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

**[Revisiting Ripple Effects in Knowledge Editing through Pressure-Aware Joint Neighborhood Optimization](https://arxiv.org/abs/2606.01610) (Co-first Author)**

Haoben Huang<sup>‡</sup>, **Shuxin Liu**<sup>‡</sup>, Ou Wu, Di Gao

**Keywords:** Knowledge Editing · Ripple Effects · Neighborhood Optimization

- Proposed **JNO**, a dual-neighborhood joint optimization framework for ripple-effect knowledge editing that constructs editable and preserved neighborhoods, jointly optimizes target representations via **Pressure-Aware Coordination (PAC)** across cooperative and leakage pressures, and deploys a semantic pre-execution gate to reject high-risk updates.

</div>
</div>

# 📝 Patents

- **A Lightweight LLM Inference Method, System, and Medium Based on Dictionary-level Token Masking**, <span style="color: #d93025; font-weight: bold;">Invention Patent Application (Accepted)</span>, P.R. China Patent Application No. 202610607888.8 (2026.05).

  Ou Wu, **Shuxin Liu**, Xinrui Chen, Yi Du

# 💻 Project Experience

- *2026.11 – Present*, **Self-Improvement and Iterative Training of Multimodal GUI Agents**, *Independent Research Project*.

  - **Background:** Reproduced the UI-Genie self-improvement pipeline to address action verification and scalable high-quality trajectory generation.

  - **Reward Modeling:** Constructed an image-text interleaved reward model based on Qwen2.5-VL-7B, unifying action-level and task-level rewards through rule-based verification, trajectory corruption, and hard-negative mining.

  - **Reward-Guided Exploration:** Sampled 10 candidate actions per step, retained the Top-5 paths based on cumulative rewards, and selected successful trajectories through terminal outcome verification.

  - **Joint Iterative Training:** Expanded agent training data with successful trajectories and sampled five continuation paths from failed intermediate steps. Conducted agent SFT using ms-swift through three rounds of increasing task complexity.

  - **Official Reference Results:** The 7B model achieves action success rates of **94.3%** and **74.2%** on AndroidControl low- and high-level tasks, respectively. The reward model achieves step-level and task-level F1 scores of **79.6%** and **82.1%**.

# 🏅 Honors and Awards

- *2026.09*, First-Class Scholarship, University of Chinese Academy of Sciences (UCAS).
- *2024.09*, First-Class Scholarship, Hefei University of Technology (HFUT).
- *2023.12*, National Third Prize, National College Computer Competency Challenge (Undergraduate).
- *2023.09*, Second-Class Scholarship, Hefei University of Technology (HFUT).
- *2022.09*, Third-Class Scholarship, Hefei University of Technology (HFUT).

# 📖 Education

- **2025.09 – 2028.06 (Expected):** M.S. in Artificial Intelligence, Hangzhou Institute for Advanced Study, University of Chinese Academy of Sciences (UCAS).
- **2021.09 – 2025.06:** B.Eng. in Automation, School of Electrical Engineering and Automation, Hefei University of Technology (HFUT).
