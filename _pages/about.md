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

My research interests include **LLM knowledge editing, knowledge updating, and inference optimization**, with a focus on meta-learning-driven editing, causal-guided multi-layer editing, ripple-effect neighborhood optimization, and coverage-calibrated KV cache compression. My work has been accepted at **NeurIPS** and **ACL**. I am also exploring how efficient memory and knowledge-updating mechanisms can empower reliable, continually evolving LLM and agentic systems.

**I am currently seeking LLM / Agent Algorithm Internship opportunities. Please feel free to contact me via email ([liushuxin25@mails.ucas.ac.cn](mailto:liushuxin25@mails.ucas.ac.cn)).**

# 🔥 News

- *2026.09*: 🏅 Received the **First-Class Scholarship** at the University of Chinese Academy of Sciences (UCAS).
- *2026.09*: 🎉 One paper (**MetaKE**) accepted at **NeurIPS 2026**. *(Bilevel Meta-Learning for Knowledge Editing)*
- *2026.04*: 🎉 One paper (**CAKE**) accepted at **ACL 2026** (Main Conference, Long Paper). *(Causal-Guided Adaptive Knowledge Editing)*
- *2025.09*: 🎓 Began my M.S. studies in Artificial Intelligence at the **HIAS, UCAS**.
- *2025.06*: 🎓 Graduated from **Hefei University of Technology** with a B.Eng. in Automation.
- *2024.09*: 🎉 Received a recommendation-based admission to the **HIAS, UCAS**, to pursue graduate study under Prof. Ou Wu.

# 📝 Publications

*(* denotes equal contribution.)*

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">NeurIPS 2026</div>
<img src='images/metake.png' alt="MetaKE framework" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

**[MetaKE: Meta-Learning for Knowledge Editing Toward a Better Accuracy-Editability Trade-off](https://neurips.cc/virtual/2026/loc/sydney/poster/149932) (<span style="color: #d93025; font-weight: bold;">CCF-A</span>, First Author)** [[Code]](https://github.com/zhutizi23-coder/MetaKE)

**Shuxin Liu**, Di Gao, Ou Wu

**Keywords:** Knowledge Editing · Bilevel Optimization · Meta-Learning

- Proposed **MetaKE**, a bilevel meta-learning framework for locate-then-edit knowledge editing that bridges upstream representation optimization and downstream constrained parameter updates via a structured gradient surrogate with virtual lookahead feedback, replacing association-blind uniform regularization with request-adaptive editing.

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

**[CAKE: Causal-Guided Adaptive Knowledge Editing for LLMs](https://aclanthology.org/2026.acl-long.918/) (<span style="color: #d93025; font-weight: bold;">CCF-A</span>, Co-first Author)**

**Shuxin Liu**<sup>*</sup>, Jianhao Zhang<sup>*</sup>

**Keywords:** Knowledge Editing · Causal Tracing · Adaptive Allocation

- Proposed **CAKE**, a causal-guided multi-layer editing framework extending LSAE to **Locate–Weight–Assign–Edit (LWAE)**, which estimates layer-wise causal efficacy via causal tracing and formulates adaptive residual allocation as constrained quadratic optimization with generalized error bounds to mitigate recursive error accumulation.

</div>
</div>

<div class='paper-box'>
<div class='paper-box-image'>
<div>
<div class="badge">Under Review</div>
<img src='images/core.png' alt="CORE framework" width="100%">
</div>
</div>
<div class='paper-box-text' markdown="1">

**[One Distribution, Two Channels: Coverage-Calibrated KV Retention and Compensation](https://arxiv.org/abs/2610.02235) (Co-first Author)** [[Code]](https://github.com/zhutizi23-coder/CORE)

**Shuxin Liu**<sup>*</sup>, Qing Liu<sup>*</sup>, Yi Du, Ou Wu

**Keywords:** KV Cache Compression · Coverage Calibration · Long-Context Inference

- Proposed **CORE**, a unified fixed-budget KV cache compression framework grounded in exact eviction-error decomposition, distilling query utility and set-level coverage into a single allocation distribution that jointly drives Top-B state retention and evicted-mass conditional memory write-back compensation.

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

Haoben Huang<sup>*</sup>, **Shuxin Liu**<sup>*</sup>, Ou Wu, Di Gao

**Keywords:** Knowledge Editing · Ripple Effects · Neighborhood Optimization

- Proposed **JNO**, a dual-neighborhood joint optimization framework for ripple-effect knowledge editing that couples editable-side propagation and preserved-side leakage via **Pressure-Aware Coordination (PAC)**, paired with a semantic pre-execution gate to reject high-risk updates.

</div>
</div>

# 📝 Patents

- **A Lightweight LLM Inference Method, System, and Medium Based on Dictionary-level Token Masking**, <span style="color: #d93025; font-weight: bold;">Invention Patent Application (Accepted)</span>, P.R. China Patent Application No. 202610607888.8 (2026.05).

  Ou Wu, **Shuxin Liu**, Xinrui Chen, Yi Du

# 💻 Project Experience

- *2025.06 – 2025.09*, **Multimodal Knowledge Graph and Link Reasoning for Intelligence Events**, *Institute of Automation, Chinese Academy of Sciences (CASIA)*.
  - Unified multimodal representations via contrastive learning with class weighting to mitigate modality imbalance and noise, achieving **84%** unified representation accuracy.
  - Textualized key knowledge graph paths and combined LLM reasoning with custom rules for KG link prediction and completion, reaching **86%** link reasoning accuracy.

# 🏅 Honors and Awards

- *2026.09*, First-Class Scholarship, University of Chinese Academy of Sciences (UCAS).
- *2024.09*, First-Class Scholarship, Hefei University of Technology (HFUT).
- *2023.09*, Second-Class Scholarship, Hefei University of Technology (HFUT).
- *2022.09*, Third-Class Scholarship, Hefei University of Technology (HFUT).

# 📖 Education

- **2025.09 – 2028.06 (Expected):** M.S. in Artificial Intelligence, Hangzhou Institute for Advanced Study, University of Chinese Academy of Sciences (UCAS).
- **2021.09 – 2025.06:** B.Eng. in Automation, School of Electrical Engineering and Automation, Hefei University of Technology (HFUT).
