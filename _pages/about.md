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

Hello! I am **Shuxin Liu (刘舒馨)**, a master's student in Artificial Intelligence at the **Hangzhou Institute for Advanced Study, University of Chinese Academy of Sciences (UCAS)**, under the supervision of Professor [Ou Wu](https://www.scholat.com/wuou). I received my bachelor's degree in Automation from the **Hefei University of Technology (HFUT)** in 2025.

My research interests focus on **Large Language Model (LLM) Knowledge Editing, Knowledge Updating, and Inference Optimization (KV Cache Compression)**. My work has been accepted at top-tier conferences including **NeurIPS** and **ACL**.

**I am currently seeking LLM / Agent Algorithm Internship opportunities. Please feel free to contact me via email ([liushuxin25@mails.ucas.ac.cn](mailto:liushuxin25@mails.ucas.ac.cn)).**

# 🔥 News

- *2026.09*: 🎉 One paper (**MetaKE**) accepted at **NeurIPS 2026**! *(Meta-Learning for Knowledge Editing)*
- *2026.04*: 🎉 One paper (**CAKE**) accepted at **ACL 2026** (Main Conference, Long Paper)! *(Causal-Guided Adaptive Knowledge Editing)*
- *2025.09*: 🎓 Began my M.S. studies in Artificial Intelligence at **HIAS, UCAS** (recommended admission).
- *2025.06*: 🎓 Graduated from **Hefei University of Technology** with a B.Eng. in Automation, and joined **CASIA** for a research project on multimodal knowledge graphs.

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

- Formulated locate-then-edit knowledge editing as bilevel optimization and introduced **MetaKE** with a structured gradient surrogate to bridge upstream representation optimization and downstream constrained parameter updates.
- Achieved a **+7.61 pp** generalization gain over AlphaEdit on GPT2-XL (ZsRE), aligned positively with true hypergradients on **96%** of edits, and preserved general capabilities over **3,000 sequential edits**.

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

**Keywords:** Knowledge Editing · Causal Tracing · Adaptive Residual Allocation

- Extended Locate–Select–Assign–Edit (LSAE) to **Locate–Weight–Assign–Edit (LWAE)** by estimating layer importance via causal tracing and formulating adaptive residual allocation as constrained quadratic optimization to mitigate recursive error accumulation.
- Achieved consistent gains across GPT2-XL, GPT-J, and LLaMA3 on CounterFact and ZsRE, improving GPT2-XL CounterFact specificity by **+9.97%** relative to AlphaEdit while preserving general capabilities over **3,000 sequential edits**.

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

**Keywords:** KV Cache Compression · Long-Context Inference · Coverage Calibration

- Proposed **CORE**, which distills query utility and set-level coverage into a single allocation distribution that jointly drives Top-B state retention and evicted-mass memory write-back compensation under fixed memory budgets.
- Outperformed the strongest baselines on **RULER** by **+2.25 pp** on average (up to **+3.78 pp**) at 90% compression across three backbones, and led **LongBench** by **+2.30 pp** at 75% compression.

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

- Proposed **JNO**, jointly modeling editable-side propagation and preserved-side leakage via Pressure-Aware Coordination (PAC) and a semantic pre-execution gate to reject high-risk updates.
- Delivered **+7.0%–30.9%** relative improvements on propagation and preservation metrics over the strongest baselines on RippleEdits across Qwen2.5-1.5B-Instruct, GPT-J, and LLaMA3, while maintaining **95.9%+** edit reliability.

</div>
</div>

# 💻 Project Experience

- *2025.06 – 2025.09*, **Multimodal Knowledge Graph and Link Reasoning for Intelligence Events**, *Institute of Automation, Chinese Academy of Sciences (CASIA)*.
  - Unified multimodal representations via contrastive learning with class weighting to mitigate modality imbalance and noise, achieving **84%** unified representation accuracy.
  - Textualized key knowledge graph paths and combined LLM reasoning with custom rules for KG link prediction and completion, reaching **86%** link reasoning accuracy.

# 🏅 Honors and Awards

- First-Class Scholarship (一等奖学金).

# 📖 Education

- **2025.09 – 2028.06 (Expected):** M.S. in Artificial Intelligence, Hangzhou Institute for Advanced Study, University of Chinese Academy of Sciences (UCAS).
- **2021.09 – 2025.06:** B.Eng. in Automation, School of Electrical Engineering and Automation, Hefei University of Technology (HFUT).
