---
permalink: /
title: "About Me"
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
Hello! I am an Assistant Professor (ZJU-100 Young Professor) and doctoral supervisor at Zhejiang University, with joint affiliations in the **Guanghua Law School** and the **School of Artificial Intelligence**. I received my Ph.D. from Zhejiang University under the supervision of Prof. [Kun Kuang](https://kunkuang.github.io/) and Prof. [Fei Wu](https://mypage.zju.edu.cn/wufei), and my doctoral dissertation was selected as one of Zhejiang University’s Outstanding Doctoral Dissertations. I also earned my B.S. degree from Zhejiang University.

I actively collaborate with Prof. [Xiaozhong Liu](https://www.wpi.edu/people/faculty/xliu14) at Worcester Polytechnic Institute and Prof. [Adam Jatowt](https://adammo12.github.io/aj/) at the University of Innsbruck.

My research interests include LegalAI, Large Language Models, and Natural Language Processing. I have published more than 30 papers in leading conferences and journals, including ACL, EMNLP, NAACL, SIGIR, AAAI, KDD, WWW, AI&Law, and AI Review.

I am the lead contributor to the open-source legal LLM project [wisdomInterrogatory](https://github.com/zhihaiLLM/wisdomInterrogatory), which led to an invitation for me to participate in the [Yunqi Conference](https://yunqi.aliyun.com/).

❗️I am currently recruiting graduate students. If you are interested in applying to join my group or collaborating with me, please feel free to [contact me](mailto:wuyiquan@zju.edu.cn).

# 🔥 News
- *2026.12*: &nbsp;🎉🎉 **Two** papers have been accepted to AAAI 2027: LKMBench (Main Track) and CourtSim (Demo Track)!
- *2026.08*: &nbsp;🎉🎉 **Two** papers have been accepted to EMNLP 2026!
- *2026.05*: &nbsp;🎉🎉 **One** paper has been accepted by KDD'26!
- *2026.04*: &nbsp;🎉🎉 **Three** papers have been accepted to ACL'26!
- *2026.04*: &nbsp;🎉🎉 **One** paper has been accepted by ICAIL'26! 
- *2026.01*: &nbsp;🎉🎉 **One** paper has been accepted by AI Review (IF=13.9)! 
- *2026.01*: &nbsp;🎉🎉 We successfully organized the AILaw Bridge (Bridge between Artificial Intelligence and Law) at AAAI 2026!  
- *2025.11*: &nbsp;🎉🎉 **Two** papers have been accepted to AAAI'26! 

# 📝 Projects and Publications

## Projects

<div class='paper-box'><div class='paper-box-image'><div><div class="badge"></div><img src='../images/luwen.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[**wisdomInterrogatory**](https://github.com/zhihaiLLM/wisdomInterrogatory) \| [![](https://img.shields.io/github/stars/zhihaiLLM/wisdomInterrogatory?style=social&label=Stars)](https://github.com/zhihaiLLM/wisdomInterrogatory) (智海-录问 in Chinese) is an open-source Legal LLM that involves constructing training data, accelerating model training, integrating knowledge bases, and developing evaluation metrics. The model offers legal assistance services such as QA, case analysis, and legal document generation. It has garnered over 400 stars, more than 6,730 downloads, and over 110,000 uses. As the **project leader**, I was invited to participate in the [Yunqi Conference](https://yunqi.aliyun.com/). Technical Report is [here](https://arxiv.org/pdf/2604.06737).

The model can also be accessed [online](https://modelscope.cn/studios/wisdomOcean/wisdomInterrogatory/summary).
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge"></div><img src='../images/platform.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[**ZJU LAW Agent Platform**](https://zjughls.jinriyuefa.com/login) is a digital legal education platform of Zhejiang University Guanghua Law School. It integrates legal knowledge bases, intelligent agents for teaching, research, and administration, aiming to build a domestically leading, internationally first-class system.

The platform can be accessed [here](https://zjughls.jinriyuefa.com/login).

</div>
</div>

## Publications

\* Corresponding author. Papers are grouped by year; journal papers are listed by their first online publication year.

### 2027

- **LKMBench: A Comprehensive Unit-Level Analysis of Legal Knowledge Mastery in Large Language Models**  
  Wei Wang, Minyuan Weng, Sheng Jin, Yi Liu, Yi Wang, Kun Kuang, **Yiquan Wu**.  
  *AAAI 2027 (Main Track, accepted)*.
  <!-- TODO: Add the verified publication or preprint URL. -->

- **CourtSim: An End-to-End Speech-Enabled Multi-Agent System for Simulating Courtroom Proceedings**  
  Yuting Huang, Fangling Qin, Meitong Guo, Yuxin Wang, Zhangyin Tang, Kaihan Xu, Yinghao Hu, Xiaozhong Liu, Changlong Sun, Jun Zhao, Minghui Xiong, Fei Wu, Kun Kuang, **Yiquan Wu** 
  *AAAI 2027 (Demo Track, accepted)*.

### 2026

- **[ChJGBench: A Comprehensive Benchmark for Chinese Legal Judgment Generation with Diagnostic Evaluation](https://aclanthology.org/2026.emnlp-main.1601/)**  
  Yinghao Hu, Linggang Kong, Qian Xiao, Yuting Huang, Yunlong Zhang, Yujie Zhang, **Yiquan Wu**\*, Fei Duan, Kaisong Song, Jun Lin, Kun Kuang, Fei Wu.  
  *EMNLP 2026*.

- **[Towards Better Legal Reasoning LLMs: Signal Balancing and Reward Scheduling](https://aclanthology.org/2026.findings-emnlp.1273/)**  
  Yinghao Hu, Qian Xiao, Yuting Huang, Kaisong Song, **Yiquan Wu**\*, Ang Li, Junjie Cao, Jun Lin, Kun Kuang, Fei Wu.  
  *EMNLP 2026 Findings*.

- **[GraTAG: Production AI Search via Graph-Based Query Decomposition and Triplet Aligned Generation with Rich Multimodal Representations](https://doi.org/10.1145/3770855.3818426)**  
  Bo Tang, Junyi Zhu, Ang Li, **Yiquan Wu**, Kun Kuang, Beihong Jin, Jiahao Wu, Hao Wang, Chenyang Xi, Yuchen Feng, Wenqiang Wei, Chunyu Li, Zehao Lin, Zhiyu Li, Feiyu Xiong, Beibei Li, Kaiwen Wei, Jingrun Chen.  
  *KDD 2026*.

- **[‘I Don't Know What to Say’: A Fact-Filling Questionnaire Method to Help Non-Experts Talk to LegalAI Assistant](https://aclanthology.org/2026.findings-acl.592/)**  
  Yuting Huang, **Yiquan Wu**\*, Meitong Guo, Ang Li, Xiaozhong Liu, Keting Yin, Fei Wu, Kun Kuang.  
  *ACL 2026 Findings*.

- **[SplitThenMerge: Token-Level Skill-Compositional Sparse Mixture-of-Experts for Complex Domain-Specific Tasks](https://aclanthology.org/2026.findings-acl.606/)**  
  Yuting Huang, Jiawen Zhang, **Yiquan Wu**\*, Yinghao Hu, Fei Wu, Kun Kuang.  
  *ACL 2026 Findings*.

- **[SAFO: Stable Adaptive Fairness Optimization for LLM-Based Social Survey Simulation](https://aclanthology.org/2026.acl-long.1458/)**  
  Chenxi Lin, Zhuoren Jiang, Kaisong Song, **Yiquan Wu**.  
  *ACL 2026*.

- **Retrieval, Discrimination, and Execution: A Synergistic LLM Framework for Legal Mathematical Reasoning Task**  
  Jiawen Zhang, Bowen Tan, Yuting Huang, Xiao Chi, Bin Wei, Minghui Xiong, **Yiquan Wu**\*.  
  *ICAIL 2026*.
  <!-- TODO: Add the verified publication or preprint URL. -->

- **[LegalAI Research in LLM Era: Data, Modeling and Evaluation](https://link.springer.com/article/10.1007/s10462-026-11514-9)**  
  Xiao Chi, Wei Wang, Ziyao Zhang, Ang Li, Yuting Huang, **Yiquan Wu**\*, Kun Kuang, Changlong Sun, Xiaozhong Liu, Fei Wu, Minghui Xiong.  
  *Artificial Intelligence Review*.

- **[Think Then Rewrite: Reasoning Enhanced Query Rewriting for Domain Specific Retrieval](https://ojs.aaai.org/index.php/AAAI/article/view/38527)**  
  Ang Li, Yufei Shi, Yuxuan Si, **Yiquan Wu**\*, Ming Cai, Xu Tan, Yi Wang, Changlong Sun, Xiaozhong Liu, Kun Kuang.  
  *AAAI 2026 (Oral)*.

- **[P2S: Probabilistic Process Supervision for General-Domain Reasoning Question Answering](https://arxiv.org/abs/2601.20649)**  
  Wenlin Zhong, Chengyuan Liu, **Yiquan Wu**\*, Bovin Tan, Changlong Sun, Yi Wang, Xiaozhong Liu, Kun Kuang.  
  *AAAI 2026*.

### 2025

- **[CoEvo: Coevolution of LLM and Retrieval Model for Domain-Specific Information Retrieval](https://aclanthology.org/2025.emnlp-main.757/)**  
  Ang Li, **Yiquan Wu**\*, Yinghao Hu, Lizhi Qing, Shihang Wang, Chengyuan Liu, Tao Wu, Adam Jatowt, Ming Cai, Fei Wu, Kun Kuang.  
  *EMNLP 2025*.

- **[ClaimGen-CN: A Large-scale Chinese Dataset for Legal Claim Generation](https://aclanthology.org/2025.findings-emnlp.658/)**  
  Siying Zhou, **Yiquan Wu**, Hui Chen, Xueyu Hu, Kun Kuang, Adam Jatowt, Chunyan Zheng, Fei Wu.  
  *EMNLP 2025 Findings*.

- **[Enhancing charge prediction through the collaboration of large and small models](https://www.sciencedirect.com/science/article/pii/S2212473X25000410)**  
  Bin Wei, Yaoyao Yu, Jiawen Zhang, **Yiquan Wu**\*.  
  *Computer Law & Security Review*.

- **[UniLR: Unleashing the Power of LLMs on Multiple Legal Tasks with a Unified Legal Retriever](https://aclanthology.org/2025.acl-long.584/)**  
  Ang Li, **Yiquan Wu**\*, Yifei Liu, Ming Cai, Lizhi Qing, Shihang Wang, Yangyang Kang, Chengyuan Liu, Fei Wu, Kun Kuang.  
  *ACL 2025*.

- **[Rewrite to Jailbreak: Discover Learnable and Transferable Implicit Harmfulness Instruction](https://aclanthology.org/2025.findings-acl.189/)**  
  Yuting Huang, Chengyuan Liu, Yifeng Feng, **Yiquan Wu**, Chao Wu, Fei Wu, Kun Kuang.  
  *ACL 2025 Findings*.

- **[Specialized or general AI? a comparative evaluation of LLMs’ performance in legal tasks](https://link.springer.com/article/10.1007/s10506-025-09460-y)**  
  Xue Guo, Yuting Huang, Bin Wei, Kun Kuang, **Yiquan Wu**, Leilei Gan, Xianshan Huang, Xianglin Dong.  
  *Artificial Intelligence and Law*.

- **[Deep Interaction Timing: FOL-based Complexity Differentiation for Legal Queries](https://doi.org/10.1145/3769126.3769248)**  
  Tong Zhang, **Yiquan Wu**\*, Rujing Yao, Qianyu Zhang, Changlong Sun, Chenghao Wang, Xiaozhong Liu.  
  *ICAIL 2025*.

- **[Universal Legal Article Prediction via Tight Collaboration between Supervised Classification Model and LLM](https://arxiv.org/abs/2509.22119)**  
  Xiao Chi, Wenlin Zhong, **Yiquan Wu**\*, Wei Wang, Kun Kuang, Fei Wu, Minghui Xiong.  
  *ICAIL 2025*.

- **[Intelligent Legal Assistant: An Interactive Clarification System for Legal Question Answering](https://arxiv.org/abs/2502.07904)**  
  Rujing Yao, **Yiquan Wu**, Tong Zhang, Xuhui Zhang, Yuting Huang, Yang Wu, Jiayin Yang, Changlong Sun, Fang Wang, Xiaozhong Liu.  
  *WWW 2025 (Demo)*.

- **[Legal Judgment Prediction based on Knowledge-enhanced Multi-Task and Multi-Label Text Classification](https://aclanthology.org/2025.naacl-long.355/)**  
  Ang Li, **Yiquan Wu**\*, Ming Cai, Adam Jatowt, Xiang Zhou, Weiming Lu, Changlong Sun, Fei Wu, Kun Kuang.  
  *NAACL 2025*.

### 2024

- **[Xinyu: An Efficient LLM-based System for Commentary Generation](https://arxiv.org/abs/2408.11609)**  
  **Yiquan Wu**, Bo Tang, Chenyang Xi, Yu Yu, Pengyu Wang, Yifei Liu, Kun Kuang, Haiying Deng, Zhiyu li, Feiyu Xiong, Jie Hu, Cheng Peng, Zhonghao Wang, WangYi, Yi Luo, Mingchuan Yang.  
  *KDD 2024 (Oral)*.

- **[Chain-of-Quizzes: Pedagogy-inspired Example Selection in In-Context-Learning](https://aclanthology.org/2024.findings-acl.603/)**  
  **Yiquan Wu**, Anlai Zhou, Yuhang Liu, Yifei Liu, Adam Jatowt, Weiming Lu, Jun Xiao, Kun Kuang.  
  *ACL 2024 Findings*.

- **[Latent Learningscape Guided In-context Learning](https://aclanthology.org/2024.findings-acl.482/)**  
  Anlai Zhou, Sunshine Jiang, Yifei Liu, **Yiquan Wu**, Kun Kuang, Jun Xiao.  
  *ACL 2024 Findings*.

- **[Unlocking authentic judicial reasoning: A Template-Based Legal Information Generation framework for judicial views](https://www.sciencedirect.com/science/article/abs/pii/S0950705124008669)**  
  Xiang Zhou, Yudong Wu, Ang Li, Ming Cai, **Yiquan Wu**, Kun Kuang.  
  *Knowledge-Based Systems*.

- **[DuaPIN: Auxiliary task enhanced dual path interaction network for civil court view generation](https://www.sciencedirect.com/science/article/abs/pii/S0950705124003630)**  
  Nayu Liu, Luyao Ma, **Yiquan Wu**, Kaiwen Wei, Cunhang Fan, Yating Zhang.  
  *Knowledge-Based Systems*.

- **[De-biased Attention Supervision for Text Classification with Causality](https://ojs.aaai.org/index.php/AAAI/article/view/29897)**  
  **Yiquan Wu**, Yifei Liu, Ziyu Zhao, Weiming Lu, Yating Zhang, Changlong Sun, Fei Wu, Kun Kuang.  
  *AAAI 2024*.

- **[Unleashing the Power of LLMs in Court View Generation by Stimulating Internal Knowledge and Incorporating External Knowledge](https://aclanthology.org/2024.findings-naacl.177/)**  
  Yifei Liu, **Yiquan Wu**\*, Ang Li, Yating Zhang, Changlong Sun, Weiming Lu, Fei Wu, Kun Kuang.  
  *NAACL 2024 Findings*.

- **[Enhancing Court View Generation with Knowledge Injection and Guidance](https://aclanthology.org/2024.lrec-main.522/)**  
  Ang Li, **Yiquan Wu**, Yifei Liu, Kun Kuang, Fei Wu, Ming Cai.  
  *LREC-COLING 2024*.

- **[From Graph to Word Bag: Introducing Domain Knowledge to Confusing Charge Prediction](https://aclanthology.org/2024.lrec-main.659/)**  
  Ang Li, Qiangchao Chen, **Yiquan Wu**, Xiang Zhou, Kun Kuang, Fei Wu, Ming Cai.  
  *LREC-COLING 2024*.

### 2023

- **[Precedent-Enhanced Legal Judgment Prediction with LLM and Domain-Model Collaboration](https://aclanthology.org/2023.emnlp-main.740/)**  
  **Yiquan Wu**, Siying Zhou, Yifei Liu, Weiming Lu, Xiaozhong Liu, Yating Zhang, Changlong Sun, Fei Wu, Kun Kuang.  
  *EMNLP 2023 (Oral)*.

- **[Focus-aware Response Generation in Inquiry Conversation](https://aclanthology.org/2023.findings-acl.797/)**  
  **Yiquan Wu**, Weiming Lu, Yating Zhang, Adam Jatowt, Jun Feng, Changlong Sun, Fei Wu, Kun Kuang.  
  *ACL 2023 Findings*.

- **[ML-LJP: MultiLaw Aware Legal Judgment Prediction](https://doi.org/10.1145/3539618.3591731)**  
  Yifei Liu, **Yiquan Wu**\*, Yating Zhang, Changlong Sun, Weiming Lu, Fei Wu, Kun Kuang.  
  *SIGIR 2023*.

- **[LK-IB: a hybrid framework with legal knowledge injection for compulsory measure prediction](https://link.springer.com/article/10.1007/s10506-023-09362-x)**  
  Xiang Zhou, Qi Liu, **Yiquan Wu**, Qiangchao Chen, Kun Kuang.  
  *Artificial Intelligence and Law*.

### 2022

- **[Towards Interactivity and Interpretability: A Rationale-based Legal Judgment Prediction Framework](https://aclanthology.org/2022.emnlp-main.316/)**  
  **Yiquan Wu**, Yifei Liu, Weiming Lu, Yating Zhang, Jun Feng, Changlong Sun, Fei Wu, Kun Kuang.  
  *EMNLP 2022*.

- **[De-Bias for Generative Extraction in Unified NER Task](https://aclanthology.org/2022.acl-long.59/)**  
  Shuai Zhang, Yongliang Shen, Zeqi Tan, **Yiquan Wu**, Weiming Lu.  
  *ACL 2022*.

- **[Similar Case Based Prison Term Prediction](https://link.springer.com/chapter/10.1007/978-3-031-20503-3_23)**  
  Siying Zhou, Yifei Liu, **Yiquan Wu**\*, Kun Kuang, Chunyan Zheng, Fei Wu.  
  *CICAI 2022*.

### 2020

- **[De-biased Court’s View Generation with Causality](https://aclanthology.org/2020.emnlp-main.56/)**  
  **Yiquan Wu**, Kun Kuang, Yating Zhang, Xiaozhong Liu, Changlong Sun, Jun Xiao, Yueting Zhuang, Luo Si, Fei Wu.  
  *EMNLP 2020*.

<!-- - SIGIR 2020 Workshop: Automatic Text Revision with Application to Legal Documents. https://legalai2020.github.io/file/wuyiquan.pdf -->

# 📑 Academic Service

- **Journal Reviewer:** Nature Communications, Computing Law, Information Processing and Management, Artificial Intelligence and Law, Knowledge-Based Systems, Pattern Recognition.
- **Area Chair:** ACL, EMNLP, NAACL.
- **Program Committee Member:** AAAI, ICLR, NeurIPS.
- **Conference Organization:** [Internal Communication Chairs, ACL 2025](https://2025.aclweb.org/organization/); [Forum Chair, ChinaLLM 2025](https://www.itdks.com/Home/Act/apply?id=8346); [Committee, AILaw at AAAI 2026](https://bridge-ai-law.github.io/).

- Talk:

<div style="display: flex; align-items: center; gap: 15px;">
  <img src="../images/hku_talk.png" alt="HKU Talk" width="25%">
    <p>  2025.09 @ HKU Faculty of Law <a href="https://www.law.hku.hk/events/legalai-research-via-a-technological-perspective/">[Link]</a></p>

</div>


# 📖 Education
-  Ph.D., Computer Science, Zhejiang University, Hangzhou, China.

-  Visiting student, University of Innsbruck, Innsbruck, Austria.

-  B.S., Computer Science, Zhejiang University, Hangzhou, China.

<!-- - *2012.09 - 2015.06*, Yuyao High School, Ningbo, China. -->


<!-- # 🎖 Honors and Awards -->
<!-- - ``2019`` Zhejiang Province Excellent Graduate (Top 3%) -->
<!-- - ``2023`` BOC Fundamental Subjects Scholarship (Top 1%) -->
<!-- - ``2017,2022`` Sports and Arts Scholarship (Top 1%) -->
<!-- - ``2016,2017,2018,2020,2021,2023`` Excellent Student of Zhejiang University (Top 8%)  -->

# 🏃 Sports
<div align="center">
<img src='/images/basketball.png' alt="basketball" width="60%">
</div>

<!-- ![Image](../images/basketball.png "basketball") -->

- ``2024 - Present`` Assistant Coach of the Zhejiang University Men's Basketball Team.

- ``2019 - 2024`` Captain of the Zhejiang University Men's Basketball Team.

- ``2019, 2020, 2021`` Outstanding Athlete of Chinese University Basketball Association League (CUBAL).

- ``2021`` 🥈 Second Place in the Chinese University Basketball Association (CUBAL).

- ``2020`` 🥉 Third Place in the Chinese University Basketball Association (CUBAL).

- ``2016, 2018, 2019, 2020, 2022, 2025`` 🥇🥇🥇🥇🥇 First Place in the Zhejiang Province University Basketball Association (ZUBA).

- ``2019`` 🥇🥇 First Place in both the Men's 100 meters and Javelin throw at the school sports meeting.


# 💻 Internships
- *2018.11 - 2024.05*, [DAMO Academy (Tongyi Lab)](https://damo.alibaba.com/), Hangzhou.
