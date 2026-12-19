<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="AISecGuide: structured, auditable enterprise AI security guidance for LLM, RAG, and Agent systems. Three-layer architecture for chapters 01-10, mapped to OWASP LLM, OWASP Agentic, and MITRE ATLAS." src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#documents"><img alt="Version 0.1" src="https://img.shields.io/badge/version-0.1-1E4D8C?style=flat-square&labelColor=1F2937"></a>
  <a href="#framework-overview"><img alt="Scope: 10 chapters and 5 appendices" src="https://img.shields.io/badge/scope-10%20Chapters%20%2B%205%20Appendices-1D6F63?style=flat-square&labelColor=1F2937"></a>
  <a href="#standards--mappings"><img alt="Mappings: OWASP and MITRE ATLAS" src="https://img.shields.io/badge/mappings-OWASP%20%C2%B7%20MITRE%20ATLAS-2E667A?style=flat-square&labelColor=1F2937"></a>
  <a href="#documents"><img alt="Formats: Markdown and PDF" src="https://img.shields.io/badge/formats-Markdown%20%C2%B7%20PDF-B4691E?style=flat-square&labelColor=1F2937"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-4B5563?style=flat-square&labelColor=1F2937"></a>
</p>

<p align="center">
  <a href="#documents"><b>Documents</b></a>&nbsp;·&nbsp;
  <a href="#framework-overview">Framework</a>&nbsp;·&nbsp;
  <a href="#standards--mappings">Mappings</a>&nbsp;·&nbsp;
  <a href="#references">References</a>&nbsp;·&nbsp;
  <a href="#license">License</a>&nbsp;·&nbsp;
  <a href="README_CN.md">中文</a>
</p>

---

## Documents

AISecGuide is a structured, auditable security framework for organizational use of LLM, RAG, and Agent systems. Version `0.1`, dated `05/30/2026`.

| File | Language | Format | Role |
| --- | --- | --- | --- |
| [Enterprise-AI-Security-Guidance.md](Enterprise-AI-Security-Guidance.md) | EN + ZH | Markdown | Bilingual master |
| [Enterprise-AI-Security-Guidance.en.md](Enterprise-AI-Security-Guidance.en.md) | EN | Markdown | English edition |
| [Enterprise-AI-Security-Guidance.zh.md](Enterprise-AI-Security-Guidance.zh.md) | ZH | Markdown | Chinese edition |
| [Enterprise-AI-Security-Guidance.en.pdf](Enterprise-AI-Security-Guidance.en.pdf) | EN | PDF | English print edition |
| [Enterprise-AI-Security-Guidance.zh.pdf](Enterprise-AI-Security-Guidance.zh.pdf) | ZH | PDF | Chinese print edition |

Figures used by the guidance live in [`Enterprise-AI-Security-Guidance.assets/`](Enterprise-AI-Security-Guidance.assets/). Drafting sources live in [`Ref/`](Ref/).

## Framework overview

The guidance is written for large enterprises, with a financial-sector overlay in Chapter 10. Controls apply after use-case classification, impact grading, and a documented applicability decision.

| Layer | Chapters | Coverage |
| --- | --- | --- |
| Foundation | 01–05 | Introduction, scope, governance, data and knowledge, model and supply chain |
| Runtime | 06–07 | Application, prompt, context, output, agents, tools, and actions |
| Assurance | 08–10 | Identity and infrastructure, observability and response, financial overlay |

Read Chapters 1–2 for scope and taxonomy, Chapters 3–9 for domain controls, and Chapter 10 when customer, market, or prudential impact is material.

<details>
<summary>Full table of contents: 10 chapters and Appendices A–E</summary>

| Section | English | Chinese |
| --- | --- | --- |
| 1 | [Introduction and Purpose](Enterprise-AI-Security-Guidance.en.md#1-introduction-and-purpose) | [引言与目的](Enterprise-AI-Security-Guidance.zh.md#1-引言与目的) |
| 2 | [Scope Framework and Classification](Enterprise-AI-Security-Guidance.en.md#2-scope-framework-and-classification) | [范围框架与分类](Enterprise-AI-Security-Guidance.zh.md#2-范围框架与分类) |
| 3 | [Governance, Accountability, and Risk Acceptance](Enterprise-AI-Security-Guidance.en.md#3-governance-accountability-and-risk-acceptance) | [治理、问责与风险承受](Enterprise-AI-Security-Guidance.zh.md#3-治理问责与风险承受) |
| 4 | [Data, Privacy, and Knowledge Security](Enterprise-AI-Security-Guidance.en.md#4-data-privacy-and-knowledge-security) | [数据、隐私与知识安全](Enterprise-AI-Security-Guidance.zh.md#4-数据隐私与知识安全) |
| 5 | [Model, Component, and Supply Chain Security](Enterprise-AI-Security-Guidance.en.md#5-model-component-and-supply-chain-security) | [模型、组件与供应链安全](Enterprise-AI-Security-Guidance.zh.md#5-模型组件与供应链安全) |
| 6 | [Application, Prompt, Context, and Output Security](Enterprise-AI-Security-Guidance.en.md#6-application-prompt-context-and-output-security) | [应用、提示、上下文与输出安全](Enterprise-AI-Security-Guidance.zh.md#6-应用提示上下文与输出安全) |
| 7 | [Agent, Tool, and Action Security](Enterprise-AI-Security-Guidance.en.md#7-agent-tool-and-action-security) | [代理、工具与行动安全](Enterprise-AI-Security-Guidance.zh.md#7-代理工具与行动安全) |
| 8 | [Identity, Infrastructure, and Environment Security](Enterprise-AI-Security-Guidance.en.md#8-identity-infrastructure-and-environment-security) | [身份、基础设施与运行环境安全](Enterprise-AI-Security-Guidance.zh.md#8-身份基础设施与运行环境安全) |
| 9 | [Observability, Assurance, Resilience, and Incident Response](Enterprise-AI-Security-Guidance.en.md#9-observability-assurance-resilience-and-incident-response) | [可观测性、保证、韧性与事件响应](Enterprise-AI-Security-Guidance.zh.md#9-可观测性保证韧性与事件响应) |
| 10 | [Financial Sector Overlay](Enterprise-AI-Security-Guidance.en.md#10-financial-sector-overlay) | [金融行业强化要求](Enterprise-AI-Security-Guidance.zh.md#10-金融行业强化要求) |
| A | [Reference Mapping](Enterprise-AI-Security-Guidance.en.md#appendix-a-reference-mapping) | [参考标准映射](Enterprise-AI-Security-Guidance.zh.md#附录-a-参考标准映射) |
| B | [Scenario Risk and Control Profiles](Enterprise-AI-Security-Guidance.en.md#appendix-b-scenario-risk-and-control-profiles) | [场景风险与控制细则](Enterprise-AI-Security-Guidance.zh.md#附录-b-场景风险与控制细则) |
| C | [OWASP Top 10 for LLM Applications Mapping](Enterprise-AI-Security-Guidance.en.md#appendix-c-owasp-top-10-for-llm-applications-mapping) | [OWASP LLM 映射](Enterprise-AI-Security-Guidance.zh.md#附录-c-owasp-top-10-for-llm-applications-映射) |
| D | [OWASP Top 10 for Agentic Applications Mapping](Enterprise-AI-Security-Guidance.en.md#appendix-d-owasp-top-10-for-agentic-applications-mapping) | [OWASP Agentic 映射](Enterprise-AI-Security-Guidance.zh.md#附录-d-owasp-top-10-for-agentic-applications-映射) |
| E | [MITRE ATLAS Technique and Mitigation Matrix](Enterprise-AI-Security-Guidance.en.md#appendix-e-mitre-atlas-technique-and-mitigation-matrix) | [MITRE ATLAS 矩阵](Enterprise-AI-Security-Guidance.zh.md#附录-e-mitre-atlas-攻击技术与缓解控制矩阵) |

The bilingual master keeps the same chapter order in [`Enterprise-AI-Security-Guidance.md`](Enterprise-AI-Security-Guidance.md).

</details>

## Standards & mappings

Appendix A–E connect the chapter controls to public frameworks used during drafting and review.

| Appendix | Mapping | Primary use |
| --- | --- | --- |
| A | Reference Mapping | NIST AI RMF, NIST IR 8596, ISO/IEC 42001, ISO/IEC 23894, NCSC, NVIDIA AI Factory |
| B | Scenario Profiles | Twelve enterprise scenarios, from internal assistants to GPU clusters |
| C | OWASP LLM | OWASP Top 10 for LLM Applications 2025 |
| D | OWASP Agentic | OWASP Top 10 for Agentic Applications 2026 |
| E | MITRE ATLAS | Priority techniques and mitigations for threat-informed testing |

## References

`Ref/` holds the source materials cited while drafting. Filenames below match the files on disk, including spaces.

<details>
<summary>Reference inventory: root files and NVIDIA units</summary>

Root of [`Ref/`](Ref/):

- [atlas.xlsx](Ref/atlas.xlsx)
- [international-ai-safety-report-2026.pdf](Ref/international-ai-safety-report-2026.pdf)
- [LLMAll_en-US_FINAL.pdf](Ref/LLMAll_en-US_FINAL.pdf)
- [NIST.AI.100-1.pdf](Ref/NIST.AI.100-1.pdf)
- [NIST.IR.8596.iprd.pdf](Ref/NIST.IR.8596.iprd.pdf)
- [OWASP-Top-10-for-Agentic-Applications-2026-12.6-1.pdf](Ref/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1.pdf)
- [SAFEAI_Full_Report.pdf](Ref/SAFEAI_Full_Report.pdf)

[`Ref/NVIDIA/`](Ref/NVIDIA/):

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

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

This repository was jointly developed by `yurkingw` and AI, with human direction, review, and final decision-making applied throughout drafting.

Citation: refer to this repository as AISecGuide, Version 0.1, 05/30/2026, `https://github.com/yurkingw/AISecGuide`. No accompanying paper or arXiv record is published.

<p align="center">
  Sister repository: <a href="https://github.com/yurkingw/enterprise-ai-security-course">enterprise-ai-security-course</a><br>
  MIT License · Copyright (c) 2026 yurkingw
</p>
