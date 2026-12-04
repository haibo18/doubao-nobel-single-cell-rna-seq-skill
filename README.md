# 单细胞 RNA 测序（scRNA-seq）：单细胞分辨率转录组、细胞图谱与疾病异质性

- 日期 / date: 2026-12-04 12:10 (Asia/Shanghai)
- 学科 / field: 生理学或医学 / Physiology or Medicine
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

传统批量测序把成千上万个细胞混合后求平均，掩盖了组织内部的细胞间异质性。单细胞 RNA 测序（single-cell RNA sequencing, scRNA-seq）在单个细胞水平测定转录组，从而区分相近但状态不同的细胞类型、稀有细胞群与疾病相关状态。

公开可追溯的关键进展包括：

- **2009 年首个单细胞 mRNA 全转录组测序**：Tang Fuchou（汤富酬）在英国剑桥大学 Gurdon 研究所博士后期间，与 Barbacioru、Wang、Nordman、Lee、Xu、Wang、Bodeau、Tuch、Siddiqui、Lao 及导师 Azim Surani 等合作，在《Nature Methods》（2009-04-06）发表 "mRNA-Seq whole-transcriptome analysis of a single cell"，以单个小鼠卵裂球/卵母细胞检测到比芯片更多的表达基因，并在单细胞水平识别出新的可变剪接连接。该工作被视为单细胞转录组测序时代的起点。
- **2010 年代初多种扩增与定量方案**：围绕全长转录本覆盖、定量灵敏度与通量，出现了多种单细胞 cDNA 扩增与文库构建方案。
- **高通量化**：2015 年前后，液滴微流控路线（Drop-seq）与基于组合条形码的路线（如 Shendure 团队的 sci-RNA-seq，华盛顿大学，曹俊越等）把可同时分析的细胞规模从数百个提升到数万乃至百万级；组合标记方法不依赖细胞分离与特殊仪器，成本显著下降。
- **细胞图谱计划**：Aviv Regev 与 Sarah Teichmann（英国惠康桑格研究所，Wellcome Sanger Institute）等倡议人类细胞图谱（Human Cell Atlas），目标是在单细胞分辨率系统刻画人体主要细胞类型、状态及其发育轨迹。
- **发育与疾病应用**：汤富酬团队与乔杰团队 2019 年在《Nature》合作，利用单细胞转录组与 DNA 甲基化组图谱重构人类胚胎着床过程；同类方法被广泛用于发育生物学、肿瘤微环境、免疫细胞状态、干细胞分化与稀有细胞群研究。

公开记载的荣誉方面，汤富酬相关研究成果先后入选 2014、2015 年度中国科学十大进展，以及 2015、2019 年度中国生命科学领域十大进展。本仓库未在本轮检索中核实到 Regev、Teichmann 等人的具体国际奖项记录，因此不将其写成已获某奖。

## 待解命题

朴素表述：能否在单细胞分辨率下，把可重复测量的转录组状态聚合为可解释、可跨样本复现的细胞类型与状态分类，以及连贯的发育/分化轨迹，并据此解释肿瘤、免疫与其他疾病中的细胞异质性？

本仓库 `Topic.lean` 以开放命题 stub 表达这一目标：`candidateStatement : Prop`，当前为占位真值，证明以 `sorry` 标记。这里的形式化只是研究占位，不代表上述生物学命题已被严格证明。

## 预期贡献

- 在细胞类型与状态层面更精细地理解组织构成、发育分化与疾病进程；
- 识别被批量测序平均掉的稀有细胞群、恶性细胞状态与免疫细胞亚群；
- 为药物靶点发现、患者分层、治疗反应与耐药机制研究提供细胞分辨率证据；
- 与空间转录组、单细胞基因组/表观组、蛋白质组数据互补，推动多模态细胞图谱。

## 局限与风险

- **终点快照**：常规 scRNA-seq 需裂解细胞提取 RNA，测量的是某一时刻的静态转录组，不能直接跟踪同一细胞的连续动态变化；动态推断多依赖拟时序等计算假设。
- **捕获偏差与 dropout**：低表达基因在单细胞扩增中容易漏检，不同方案的灵敏度与捕获率存在差异。
- **批次效应与标准化**：跨样本、跨平台数据整合时存在批次差异，聚类与注释结果受分析流程影响。
- **解离与空间信息缺失**：组织解离可能改变细胞状态，且常规单细胞测序丢失细胞在组织中的空间位置信息。
- **临床转化早期**：技术成本、样本可及性、可重复性与监管评价体系仍在完善中，不应把单细胞图谱直接表述为成熟临床诊断标准。

## 关键资料 References

- 北京大学生命科学学院：汤富酬课题组单细胞转录组三代单分子测序方法（含 2009 Tang et al. 起点说明）：https://www.bio.pku.edu.cn/homes/Index/news_cont/4/15266.html
- 澎湃新闻人物聚焦：汤富酬与单细胞组学（2009 年《Nature Methods》首篇单细胞 mRNA 测序）：https://m.thepaper.cn/baijiahao_4037115
- Tang F. et al., 2009, Nature Methods, "mRNA-Seq whole-transcriptome analysis of a single cell" 论文摘要：http://www.shturl.cc/5dddf3f4add02ff06dbf82f7d13350631
- 生命科学联合中心：汤富酬教授讲座与个人简介（含早期单细胞技术体系与荣誉）：http://www.cls.edu.cn/info/1175/3460.htm
- 科学网/今日头条：sci-RNA-seq 高通量单细胞转录组技术（曹俊越，Jay Shendure 实验室，华盛顿大学）：http://m.toutiao.com/group/6897119017899704839/
- 科学网/今日头条：小鼠胚胎单细胞图谱与 Sarah Teichmann（人类细胞图谱联合创始人，Wellcome Sanger Institute）相关评述：http://m.toutiao.com/group/7357617823184765490/
- 北京大学生物医学前沿创新中心：汤富酬团队携手乔杰团队 2019 年《Nature》人类着床过程单细胞图谱：https://biopic.pku.edu.cn/xwzx/kyjz/107bdswyxqycxzxgb509505.htm

## 仓库结构

- `README.md`：中文摘要（本文件）
- `README.en.md`：英文摘要，与中文章节逐条对齐
- `Topic.lean`：Lean 4 开放命题 stub（namespace `NobelDaily`）
- `lakefile.toml`：Lake 项目配置，目标库名 `NobelDaily`
- `lean-toolchain`：固定 Lean 工具链版本
- `.gitignore`：忽略构建产物
- `CHANGELOG.md`：版本变更记录（中英双语）

## 诚实边界

- 本仓库的"有望获奖"判断基于公开研究热度、影响力与既有学术评价，**不构成诺贝尔奖获奖预测**，也不代表本仓库产出了原创科研成果。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，**不保证 `lake build` 通过**；`Topic.lean` 中的 `sorry` 不代表已完成证明。
- 文中人物、机构、年份与结论均以上述可追溯资料为准；未在检索中核实的奖项归属与精确卷期页码未予写入。
- 请勿将任何访问凭证、token 或密码写入本仓库文件或提交信息。

## 许可 / License

本仓库内容以 Apache-2.0 许可证发布，详见对应开源许可条款。
