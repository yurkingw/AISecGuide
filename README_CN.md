<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="AISecGuide：面向企业 LLM、RAG 与 Agent 系统的结构化、可审计安全指引。右侧为第 01–10 章三层纵深架构，并映射 OWASP LLM、OWASP Agentic 与 MITRE ATLAS。" src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center"><b>企业级 AI 安全指引</b> · 面向组织的结构化、可审计 AI 安全框架</p>

<p align="center">
  <a href="#文档索引"><img alt="版本 0.1" src="https://img.shields.io/badge/%E7%89%88%E6%9C%AC-0.1-1E4D8C?style=flat-square&labelColor=1F2937"></a>
  <a href="#框架概览"><img alt="结构：10 章与 5 附录" src="https://img.shields.io/badge/%E7%BB%93%E6%9E%84-10%E7%AB%A0%20%2B%205%E9%99%84%E5%BD%95-1D6F63?style=flat-square&labelColor=1F2937"></a>
  <a href="#标准与映射"><img alt="映射：OWASP 与 MITRE ATLAS" src="https://img.shields.io/badge/%E6%98%A0%E5%B0%84-OWASP%20%C2%B7%20MITRE%20ATLAS-2E667A?style=flat-square&labelColor=1F2937"></a>
  <a href="#文档索引"><img alt="格式：Markdown 与 PDF" src="https://img.shields.io/badge/%E6%A0%BC%E5%BC%8F-Markdown%20%C2%B7%20PDF-B4691E?style=flat-square&labelColor=1F2937"></a>
  <a href="LICENSE"><img alt="协议：MIT" src="https://img.shields.io/badge/%E5%8D%8F%E8%AE%AE-MIT-4B5563?style=flat-square&labelColor=1F2937"></a>
</p>

<p align="center">
  <a href="#文档索引"><b>文档索引</b></a>&nbsp;·&nbsp;
  <a href="#框架概览">框架概览</a>&nbsp;·&nbsp;
  <a href="#标准与映射">标准与映射</a>&nbsp;·&nbsp;
  <a href="#参考资料">参考资料</a>&nbsp;·&nbsp;
  <a href="#许可证">许可证</a>&nbsp;·&nbsp;
  <a href="README.md">English</a>
</p>

---

## 文档索引

AISecGuide 为企业落地 LLM、RAG 与 Agent 系统提供结构化、可审计的安全框架。版本 `0.1`，日期 `05/30/2026`。

| 文件 | 语言 | 格式 | 用途 |
| --- | --- | --- | --- |
| [Enterprise-AI-Security-Guidance.md](Enterprise-AI-Security-Guidance.md) | 中英 | Markdown | 双语主文档 |
| [Enterprise-AI-Security-Guidance.en.md](Enterprise-AI-Security-Guidance.en.md) | 英文 | Markdown | 英文版 |
| [Enterprise-AI-Security-Guidance.zh.md](Enterprise-AI-Security-Guidance.zh.md) | 中文 | Markdown | 中文版 |
| [Enterprise-AI-Security-Guidance.en.pdf](Enterprise-AI-Security-Guidance.en.pdf) | 英文 | PDF | 英文印刷版 |
| [Enterprise-AI-Security-Guidance.zh.pdf](Enterprise-AI-Security-Guidance.zh.pdf) | 中文 | PDF | 中文印刷版 |

正文插图位于 [`Enterprise-AI-Security-Guidance.assets/`](Enterprise-AI-Security-Guidance.assets/)。起草阶段使用的原始材料位于 [`Ref/`](Ref/)。

## 框架概览

本指引面向大型企业编写，第 10 章叠加金融行业强化要求。控制措施在完成用例分类、影响分级并形成书面适用性判定后实施。

| 层级 | 章节 | 覆盖范围 |
| --- | --- | --- |
| 基础层 | 01–05 | 引言、范围、治理、数据与知识、模型与供应链 |
| 运行层 | 06–07 | 应用、提示、上下文、输出、代理、工具与行动 |
| 保证层 | 08–10 | 身份与基础设施、可观测性与响应、金融强化 |

第 1–2 章用于界定范围与分类，第 3–9 章给出分域控制，第 10 章适用于客户、市场或审慎监管影响显著的场景。

<details>
<summary>完整目录：10 章与附录 A–E</summary>

| 章节 | 中文 | 英文 |
| --- | --- | --- |
| 1 | [引言与目的](Enterprise-AI-Security-Guidance.zh.md#1-引言与目的) | [Introduction and Purpose](Enterprise-AI-Security-Guidance.en.md#1-introduction-and-purpose) |
| 2 | [范围框架与分类](Enterprise-AI-Security-Guidance.zh.md#2-范围框架与分类) | [Scope Framework and Classification](Enterprise-AI-Security-Guidance.en.md#2-scope-framework-and-classification) |
| 3 | [治理、问责与风险承受](Enterprise-AI-Security-Guidance.zh.md#3-治理问责与风险承受) | [Governance, Accountability, and Risk Acceptance](Enterprise-AI-Security-Guidance.en.md#3-governance-accountability-and-risk-acceptance) |
| 4 | [数据、隐私与知识安全](Enterprise-AI-Security-Guidance.zh.md#4-数据隐私与知识安全) | [Data, Privacy, and Knowledge Security](Enterprise-AI-Security-Guidance.en.md#4-data-privacy-and-knowledge-security) |
| 5 | [模型、组件与供应链安全](Enterprise-AI-Security-Guidance.zh.md#5-模型组件与供应链安全) | [Model, Component, and Supply Chain Security](Enterprise-AI-Security-Guidance.en.md#5-model-component-and-supply-chain-security) |
| 6 | [应用、提示、上下文与输出安全](Enterprise-AI-Security-Guidance.zh.md#6-应用提示上下文与输出安全) | [Application, Prompt, Context, and Output Security](Enterprise-AI-Security-Guidance.en.md#6-application-prompt-context-and-output-security) |
| 7 | [代理、工具与行动安全](Enterprise-AI-Security-Guidance.zh.md#7-代理工具与行动安全) | [Agent, Tool, and Action Security](Enterprise-AI-Security-Guidance.en.md#7-agent-tool-and-action-security) |
| 8 | [身份、基础设施与运行环境安全](Enterprise-AI-Security-Guidance.zh.md#8-身份基础设施与运行环境安全) | [Identity, Infrastructure, and Environment Security](Enterprise-AI-Security-Guidance.en.md#8-identity-infrastructure-and-environment-security) |
| 9 | [可观测性、保证、韧性与事件响应](Enterprise-AI-Security-Guidance.zh.md#9-可观测性保证韧性与事件响应) | [Observability, Assurance, Resilience, and Incident Response](Enterprise-AI-Security-Guidance.en.md#9-observability-assurance-resilience-and-incident-response) |
| 10 | [金融行业强化要求](Enterprise-AI-Security-Guidance.zh.md#10-金融行业强化要求) | [Financial Sector Overlay](Enterprise-AI-Security-Guidance.en.md#10-financial-sector-overlay) |
| A | [参考标准映射](Enterprise-AI-Security-Guidance.zh.md#附录-a-参考标准映射) | [Reference Mapping](Enterprise-AI-Security-Guidance.en.md#appendix-a-reference-mapping) |
| B | [场景风险与控制细则](Enterprise-AI-Security-Guidance.zh.md#附录-b-场景风险与控制细则) | [Scenario Risk and Control Profiles](Enterprise-AI-Security-Guidance.en.md#appendix-b-scenario-risk-and-control-profiles) |
| C | [OWASP LLM 映射](Enterprise-AI-Security-Guidance.zh.md#附录-c-owasp-top-10-for-llm-applications-映射) | [OWASP Top 10 for LLM Applications Mapping](Enterprise-AI-Security-Guidance.en.md#appendix-c-owasp-top-10-for-llm-applications-mapping) |
| D | [OWASP Agentic 映射](Enterprise-AI-Security-Guidance.zh.md#附录-d-owasp-top-10-for-agentic-applications-映射) | [OWASP Top 10 for Agentic Applications Mapping](Enterprise-AI-Security-Guidance.en.md#appendix-d-owasp-top-10-for-agentic-applications-mapping) |
| E | [MITRE ATLAS 矩阵](Enterprise-AI-Security-Guidance.zh.md#附录-e-mitre-atlas-攻击技术与缓解控制矩阵) | [MITRE ATLAS Technique and Mitigation Matrix](Enterprise-AI-Security-Guidance.en.md#appendix-e-mitre-atlas-technique-and-mitigation-matrix) |

双语主文档 [`Enterprise-AI-Security-Guidance.md`](Enterprise-AI-Security-Guidance.md) 保持相同章节顺序。

</details>

## 标准与映射

附录 A–E 将各章控制连接到起草与评审时使用的公开框架。

| 附录 | 映射 | 主要用途 |
| --- | --- | --- |
| A | 参考标准映射 | NIST AI RMF、NIST IR 8596、ISO/IEC 42001、ISO/IEC 23894、NCSC、NVIDIA AI Factory |
| B | 场景画像 | 十二类企业场景，覆盖内部助手到 GPU 集群 |
| C | OWASP LLM | OWASP Top 10 for LLM Applications 2025 |
| D | OWASP Agentic | OWASP Top 10 for Agentic Applications 2026 |
| E | MITRE ATLAS | 用于威胁驱动测试的优先技术与缓解措施 |

## 参考资料

`Ref/` 保存起草时引用的原始材料。下列文件名与磁盘文件一致，包含空格。

<details>
<summary>参考资料清单：根目录文件与 NVIDIA 单元</summary>

[`Ref/`](Ref/) 根目录：

- [atlas.xlsx](Ref/atlas.xlsx)
- [international-ai-safety-report-2026.pdf](Ref/international-ai-safety-report-2026.pdf)
- [LLMAll_en-US_FINAL.pdf](Ref/LLMAll_en-US_FINAL.pdf)
- [NIST.AI.100-1.pdf](Ref/NIST.AI.100-1.pdf)
- [NIST.IR.8596.iprd.pdf](Ref/NIST.IR.8596.iprd.pdf)
- [OWASP-Top-10-for-Agentic-Applications-2026-12.6-1.pdf](Ref/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1.pdf)
- [SAFEAI_Full_Report.pdf](Ref/SAFEAI_Full_Report.pdf)

[`Ref/NVIDIA/`](Ref/NVIDIA/)：

- [NVIDIA_Academy_Courses_Catalog.pdf](Ref/NVIDIA/NVIDIA_Academy_Courses_Catalog.pdf)
- [Unit 01 - AI Transformation Across Industries - Summary.pdf](Ref/NVIDIA/Unit%2001%20-%20AI%20Transformation%20Across%20Industries%20-%20Summary.pdf)
- [Unit 02 - Introduction to Artificial Inteligence - Summary.pdf](Ref/NVIDIA/Unit%2002%20-%20Introduction%20to%20Artificial%20Inteligence%20-%20Summary.pdf)
- [Unit 03 - Generative AI and Beyond - Summary V2.pdf](Ref/NVIDIA/Unit%2003%20-%20Generative%20AI%20and%20Beyond%20-%20Summary%20V2.pdf)
- [Unit 04 - Accelerating AI with GPUs - Summary.pdf](Ref/NVIDIA/Unit%2004%20-%20Accelerating%20AI%20with%20GPUs%20-%20Summary.pdf)
- [Unit 05 - AI Software Ecosystem - Summary.pdf](Ref/NVIDIA/Unit%2005%20-%20AI%20Software%20Ecosystem%20-%20Summary.pdf)
- [Unit 06 - Data Center and Cloud Computing - Summary.pdf](Ref/NVIDIA/Unit%2006%20-%20Data%20Center%20and%20Cloud%20Computing%20-%20Summary.pdf)
- [Unit 07 - Compute Platforms for AI - Summary.pdf](Ref/NVIDIA/Unit%2007%20-%20Compute%20Platforms%20for%20AI%20-%20Summary.pdf)
- [Unit 08 - Networking for AI - Summary.pdf](Ref/NVIDIA/Unit%2008%20-%20Networking%20for%20AI%20-%20Summary.pdf)
- [Unit 09 - Storage for AI - Summary.pdf](Ref/NVIDIA/Unit%2009%20-%20Storage%20for%20AI%20-%20Summary.pdf)
- [Unit 10 - Energy Efficient Computing - Summary.pdf](Ref/NVIDIA/Unit%2010%20-%20Energy%20Efficient%20Computing%20-%20Summary.pdf)
- [Unit 11 - Reference Architectures - Summary.pdf](Ref/NVIDIA/Unit%2011%20-%20Reference%20Architectures%20-%20Summary.pdf)
- [Unit 12 - AI in the Cloud - Original Whole Unit - Summary.pdf](Ref/NVIDIA/Unit%2012%20-%20AI%20in%20the%20Cloud%20-%20Original%20Whole%20Unit%20-%20Summary.pdf)
- [Unit 13 - Provisioning Monitoring and Management - Summary.pdf](Ref/NVIDIA/Unit%2013%20-%20Provisioning%20Monitoring%20and%20Management%20-%20Summary.pdf)
- [Unit 14 - Orchestration and Job Scheduling - Summary .pdf](Ref/NVIDIA/Unit%2014%20-%20Orchestration%20and%20Job%20Scheduling%20-%20Summary%20.pdf)

</details>

## 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE)。

本仓库由 `yurkingw` 与 AI 共同完成，起草过程中由人工负责方向把关、审阅与最终决策。

引用说明：可将本仓库记为 AISecGuide，Version 0.1，05/30/2026，`https://github.com/yurkingw/AISecGuide`。目前没有配套论文或 arXiv 记录。

<p align="center">
  姊妹仓库：<a href="https://github.com/yurkingw/enterprise-ai-security-course">enterprise-ai-security-course</a><br>
  MIT License · Copyright (c) 2026 yurkingw
</p>
