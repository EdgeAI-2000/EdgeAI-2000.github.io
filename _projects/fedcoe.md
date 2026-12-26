---
layout: project_paper
lang: zh
permalink: /zh/project/fedcoe/
title: "FedCoE：通过联邦协同双层 MoE 连接泛化与个性化"
title_en: "FedCoE: Bridging Generalization and Personalization via Federated Coordinated Dual-level MoEs"
description: "FedCoE 用共享门控网络和相关性驱动的专家聚合，在非独立同分布联邦学习中协同全局泛化、本地个性化与冷启动。TMC 2026。"
short_name: FedCoE
paper_title: "FedCoE: Bridging Generalization and Personalization via Federated Coordinated Dual-level MoEs"
paper_title_zh: "FedCoE：通过联邦协同双层混合专家连接泛化与个性化"
date: 2026-12-20
status: active
year: 2026
venue: "IEEE Transactions on Mobile Computing (TMC 2026, CCF-A)"
authors:
  - name: Penglin Dai
    name_zh: 戴朋林
    slug: dai-penglin
  - name: Fulian Li
    name_zh: 李富连
    slug: li-fulian
  - name: Xincao Xu
    name_zh: 许新操
    slug: xu-xincao
    corresponding: true
  - name: Junhua Wang
  - name: Lixin Duan
  - name: Xiao Wu
affiliations_zh: "西南交通大学计算机与人工智能学院；电子科技大学（深圳）高等研究院；东北大学计算机科学与工程学院"
affiliations_en: "School of Computing and Artificial Intelligence, Southwest Jiaotong University; Shenzhen Institute for Advanced Study, University of Electronic Science and Technology of China; School of Computer Science and Engineering, Northeastern University"
pdf: /assets/resources/fedcoe/FedCoE.pdf
paper: https://arxiv.org/abs/2605.21264
code: https://github.com/EdgeAI-2000/FedCoE
arxiv: https://arxiv.org/abs/2605.21264
badges:
  - key: paper
    label_en: Paper PDF
    label_zh: 论文 PDF
    detail_en: Open
    detail_zh: 打开
  - key: tmc
    label_en: TMC 2026
    label_zh: TMC 2026
    detail_en: Accepted
    detail_zh: 已录用
    href: "#abstract"
  - key: pdf
    label_en: PDF
    label_zh: PDF
    detail_en: Download
    detail_zh: 下载
  - key: code
    label_en: Code
    label_zh: 代码
    detail_en: GitHub
    detail_zh: GitHub
key_results:
  - value: "85.47%"
    label_zh: "全局准确率"
    label_en: "Global accuracy"
    detail_zh: "CIFAR-10，α=0.5"
    detail_en: "CIFAR-10, α=0.5"
  - value: "90.77%"
    label_zh: "个性化准确率"
    label_en: "Personalized accuracy"
    detail_zh: "CIFAR-10，α=0.5"
    detail_en: "CIFAR-10, α=0.5"
  - value: "77.27%"
    label_zh: "冷启动准确率"
    label_en: "Cold-start accuracy"
    detail_zh: "CIFAR-10，无本地微调"
    detail_en: "CIFAR-10, without fine-tuning"
summary_zh: "FedCoE 是一个联邦协同双层混合专家框架。共享门控网络建立客户端与专家之间的统一路由参照，相关性驱动的双向聚合同时维护全局专家和个性化客户端模型，并为新客户端提供无需微调的冷启动初始化。"
summary_en: "FedCoE is a federated coordinated dual-level mixture-of-experts framework. A shared gating network provides a consistent routing reference, correlation-driven bidirectional aggregation maintains global experts and personalized client models, and an adaptive initializer gives new clients a zero-shot start without local fine-tuning."
hero_tagline_zh: "以共享门控协调全局专家，在非 IID 联邦学习中兼顾泛化、个性化与冷启动。"
hero_tagline_en: "A shared gate coordinates global experts for generalization, personalization, and cold start under non-IID federated learning."
themes:
  - 联邦学习
  - 个性化学习
  - 混合专家
  - 边缘智能
themes_en:
  - Federated Learning
  - Personalized Learning
  - Mixture of Experts
  - Edge Intelligence
highlights:
  - "在评测的非 IID 异质性水平上平均达到 79.22% 全局准确率和 89.23% 个性化准确率，相比 FedAvg 分别提升 6.41 和 29.47 个百分点。"
  - "共享服务器门控网络统一专家路由，客户端—专家相关矩阵只把语义匹配的更新聚合到对应专家，缓解专家漂移与门控不一致。"
  - "冷启动客户端仅用本地样本生成路由画像，服务器据此组装个性化专家模型；CIFAR-10、Tiny-ImageNet、Office-Home 分别达到 77.27%、35.13%、49.20%，无需本地梯度更新。"
highlights_en:
  - "Across the evaluated non-IID levels, FedCoE averages 79.22% global and 89.23% personalized accuracy, improving over FedAvg by 6.41 and 29.47 percentage points."
  - "A shared server-side gate provides a common routing reference, while a client–expert correlation matrix sends aligned updates to each expert to reduce expert drift and gating inconsistency."
  - "A cold-start client builds a routing profile from local samples, and the server assembles a personalized expert model. Accuracy reaches 77.27%, 35.13%, and 49.20% on CIFAR-10, Tiny-ImageNet, and Office-Home without local gradient updates."
cover: /assets/images/projects/fedcoe/overview3.png
cover_width: 2400
cover_height: 1312
figure_concept: /assets/images/projects/fedcoe/overview3.png
figure_concept_width: 2400
figure_concept_height: 1312
figure_concept_alt_zh: "FedCoE 双层混合专家框架总览，展示服务器全局专家池、共享门控网络和客户端个性化模型之间的协同。"
figure_concept_alt_en: "FedCoE dual-level mixture-of-experts overview, showing coordination between the server expert pool, shared gate, and personalized client models."
concept_zh: "传统 FedAvg 在非 IID 数据上平均参数，容易产生客户端漂移；个性化联邦学习虽然适应本地数据，却可能削弱全局泛化并让新客户端从不合适的模型开始。FedCoE 将混合专家分成服务器全局层和客户端个性化层。共享门控网络提供统一的专家选择信号，相关性矩阵把客户端的预测置信度与门控概率结合起来，使每个专家吸收语义匹配的更新，同时让客户端按列归一化权重组合专家。"
concept_en: "FedAvg averages parameters under non-IID data and suffers client drift. Personalized federated learning adapts to local data but can weaken global generalization and give new clients a poor initialization. FedCoE separates a server-side global expert level from a client-side personalized level. The shared gate supplies a common expert-selection signal, and the correlation matrix combines routing probabilities with client confidence so each expert absorbs semantically aligned updates while each client receives a tailored expert mixture."
figure_concept_caption_zh: "服务器全局专家池与客户端个性化模型通过共享门控网络和双向聚合保持协调。"
figure_concept_caption_en: "The server expert pool and personalized client models stay coordinated through a shared gate and bidirectional aggregation."
demo_video: https://lfulian97-bit.github.io/fedcoe-project/static/videos/tmc_fedcoe.mp4
demo_poster: /assets/images/projects/fedcoe/fedcoe-demo-poster.jpg
demo_heading_zh: "演示视频"
demo_heading_en: "Teaser video"
demo_lead_zh: "FedCoE 维护服务器端的多个独立全局专家，并通过共享门控网络动态建模客户端—专家相关性，在聚合时缓解专家漂移与门控不一致。"
demo_lead_en: "FedCoE maintains multiple independent global expert models on the server and uses a shared gate to model client–expert correlations during aggregation, reducing expert drift and gating inconsistency."
demo_caption_zh: "16 秒项目演示视频。"
demo_caption_en: "16-second project teaser."
method_zh: "FedCoE 采用两个阶段。预训练阶段在服务器保留的辅助数据集上独立初始化多个全局专家，再以专家置信度产生的软标签训练共享门控网络。联邦优化阶段向客户端分发专家组合，客户端在私有数据上训练并上传模型；服务器在辅助数据集上计算门控概率与客户端预测置信度的外积，得到客户端—专家相关矩阵。行归一化矩阵用于选择性更新全局专家，列归一化矩阵用于把更新后的专家按客户端分布重新组合。共享门控网络周期性微调，维持路由一致性。"
method_en: "FedCoE has two phases. During pretraining, multiple global experts are initialized on disjoint portions of a server-side auxiliary dataset, and a shared gate is trained with soft labels derived from expert confidence. During federated optimization, clients receive expert mixtures, train on private data, and upload their models. The server computes an outer product of gate probabilities and client prediction confidence on the auxiliary set to form a client–expert correlation matrix. Row-normalized weights selectively update global experts, while column-normalized weights redistribute the updated experts to each client. Periodic gate fine-tuning keeps routing consistent."
figure_method: /assets/images/projects/fedcoe/weighted_update3.png
figure_method_width: 2400
figure_method_height: 1064
figure_method_alt_zh: "FedCoE 相关性驱动的双向更新流程，展示客户端模型、相关矩阵和全局专家之间的选择性聚合。"
figure_method_alt_en: "FedCoE correlation-driven bidirectional update, showing selective aggregation among client models, the correlation matrix, and global experts."
figure_method_caption_zh: "先依据客户端—专家相关性更新全局专家，再按客户端归一化权重分发个性化模型。"
figure_method_caption_en: "Global experts are updated from client–expert affinities first, then personalized models are redistributed with client-normalized weights."
results_table_lead_zh: "关键结果来自论文在 CIFAR-10、CIFAR-100、Tiny-ImageNet 和 Office-Home 上的三随机种子实验。在 α=0.5 的 CIFAR-10 设置下，FedCoE 同时达到 85.47% 全局准确率和 90.77% 个性化准确率；每轮通信量为 171.1 MB，仅比 FedAvg 的 169.1 MB 高 1.18%。冷启动实验对三个具有未见分布的新客户端进行严格零样本评测，不执行本地微调。"
results_table_lead_en: "The paper evaluates three random seeds on CIFAR-10, CIFAR-100, Tiny-ImageNet, and Office-Home. On CIFAR-10 with α=0.5, FedCoE reaches 85.47% global accuracy and 90.77% personalized accuracy, with 171.1 MB communicated per round, only 1.18% above FedAvg's 169.1 MB. Cold-start experiments use three clients with unseen distributions and perform strict zero-shot evaluation without local fine-tuning."
figure_results:
  - src: /assets/images/projects/fedcoe/corr-matrix3.png
    width: 2400
    height: 1176
    lead_zh: "客户端—专家相关矩阵将共享门控的路由概率与客户端在辅助数据上的预测置信度结合，为后续的专家聚合与客户端重组提供统一信号。"
    lead_en: "The client–expert correlation matrix combines shared-gate routing probabilities with client confidence on the auxiliary set, providing a common signal for expert aggregation and client redistribution."
    alt_zh: "FedCoE 客户端—专家相关矩阵构建流程。"
    alt_en: "FedCoE client–expert correlation matrix construction."
    caption_zh: "相关矩阵构建流程。"
    caption_en: "Construction of the client–expert correlation matrix."
  - src: /assets/images/projects/fedcoe/cold_start2.png
    width: 1692
    height: 1348
    lead_zh: "冷启动客户端下载轻量共享门控网络，用本地输入平均得到路由画像；服务器按画像组装专家，客户端收到个性化模型后即可推理。"
    lead_en: "A cold-start client downloads only the lightweight shared gate, averages routing probabilities over local inputs, and receives a server-assembled personalized model for immediate inference."
    alt_zh: "FedCoE 自适应冷启动的五步流程。"
    alt_en: "Five-step adaptive cold-start workflow in FedCoE."
    caption_zh: "自适应冷启动在没有本地梯度更新的情况下组装个性化模型。"
    caption_en: "Adaptive cold start assembles a personalized model without local gradient updates."
  - src: /assets/images/projects/fedcoe/convergence_p_acc.png
    width: 2400
    height: 2328
    lead_zh: "不同数据异质性水平下的个性化准确率曲线显示，FedCoE 在训练后期保持稳定，并在 α=0.1、0.5、1.0 设置下达到强竞争力。"
    lead_en: "Personalized-accuracy curves under different heterogeneity levels show stable late-stage performance for FedCoE and strong results at α=0.1, 0.5, and 1.0."
    alt_zh: "不同数据异质性下 FedCoE 与联邦学习基线的个性化准确率收敛曲线。"
    alt_en: "Personalized-accuracy convergence curves for FedCoE and federated-learning baselines under different heterogeneity levels."
    caption_zh: "不同数据异质性水平下的个性化准确率收敛。"
    caption_en: "Convergence of personalized accuracy under different data heterogeneity levels."
  - src: /assets/images/projects/fedcoe/gate_heatmap2.png
    width: 2400
    height: 1135
    lead_zh: "门控热图展示专家路由概率与类别表现之间的对应关系，说明共享门控能够学习具有语义区分度的专家选择。"
    lead_en: "The gate heatmap links routing probabilities with class-wise performance, indicating that the shared gate learns semantically meaningful expert selection."
    alt_zh: "FedCoE 门控网络专家选择有效性热图。"
    alt_en: "Heatmap validating expert-selection effectiveness of the FedCoE gate."
    caption_zh: "门控网络选择有效性验证。"
    caption_en: "Validation of the gate network's selection effectiveness."
bibtex: |
  @ARTICLE{fedcoe2026,
    author={Dai, Penglin and Li, Fulian and Xu, Xincao and Wang, Junhua and Duan, Lixin and Wu, Xiao},
    journal={IEEE Transactions on Mobile Computing},
    title={FedCoE: Bridging Generalization and Personalization via Federated Coordinated Dual-level MoEs},
    year={2026},
    note={Accepted for publication}
  }
---
