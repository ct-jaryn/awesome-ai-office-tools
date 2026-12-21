# Awesome AI Office Tools · AI 办公工具导航

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

面向中文用户的 AI Agent（AI 智能体）、AI 办公助手和效率工具导航：按工作场景收录办公工作台、文档、调研、会议和自动化工具，欢迎社区推荐与纠错。

[English](README.en.md) · [隐私与选型](docs/privacy-and-selection.md#选择-ai-办公工具隐私与实用检查) · [推荐工具](https://github.com/ct-jaryn/awesome-ai-office-tools/issues/new/choose) · [贡献指南](CONTRIBUTING.md)

寻找适合工作场景的工具，推荐新产品，或帮助更新现有信息。不懂代码也可以通过[推荐工具或纠错](https://github.com/ct-jaryn/awesome-ai-office-tools/issues/new/choose)参与。这里同时收录开源和商业产品；本导航开放共享，所列产品各自适用其许可和使用条款。

## 项目简介

本仓库是一份面向中文用户的 AI 办公工具导航，条目按知识工作任务组织：从委派多步骤工作的 AI 工作台与智能体，到文档、调研、会议和工作流自动化工具。条目描述以公开的官方产品或源码资料为依据；收录同时包含开源与商业产品，分类只反映主要用途，不代表排名、实测或认证。

- **形式：** 单个 Markdown 列表；`README.md` 为中文主版本，`README.en.md` 为英文版本
- **核验：** 离线校验脚本 `scripts/check_directory.py`，需要时在 CI 中手动运行
- **许可：** 原创内容采用 [MIT + NO CLAUDE License（MITNC-1.0）](LICENSE)（排除 Anthropic 及其关联方/模型）；所列产品适用各自的许可与条款

## 目录

- [从工作任务开始](#从工作任务开始)
- [实用选型指南](#实用选型指南)
- [常见选型问题](#常见选型问题)
- [AI 工作台与智能体](#ai-工作台与智能体)
- [写作、文档与演示](#写作文档与演示)
- [调研与知识管理](#调研与知识管理)
- [会议与协作](#会议与协作)
- [工作流自动化](#工作流自动化)
- [快速开始](#快速开始)
- [校验](#校验)
- [生产部署](#生产部署)
- [收录与排序说明](#收录与排序说明)
- [参与贡献](#参与贡献)
- [许可](#许可)

## 从工作任务开始

- **委派多步骤工作：** [AI 工作台与智能体](#ai-工作台与智能体)，包括 WorkBuddy 一类助手。
- **制作交付物：** [写作、文档与演示](#写作文档与演示)。
- **调研资料或搜索工作知识：** [调研与知识管理](#调研与知识管理)。
- **记录讨论：** [会议与协作](#会议与协作)。
- **连接工具与流程：** [工作流自动化](#工作流自动化)。

选择工具前，可查看[隐私与选型指南](docs/privacy-and-selection.md#选择-ai-办公工具隐私与实用检查)，了解数据处理、权限和会议录制等考虑。分类仅反映主要用途，并非产品排名；许多工具同时覆盖多个类别。

## 实用选型指南

- [WorkBuddy、百智办公和 DeepSeek Harness 怎么选？](docs/guides/workbuddy-baizhi-dsh.md)
- [AI 文档、表格与 PPT 工具怎么选？](docs/guides/office-documents-slides.md)
- [AI 会议纪要：录音、摘要和隐私检查](docs/guides/meeting-notes.md)

指南依据公开官方资料整理，不代表独立实测；欢迎提供公开来源帮助更新。

## 常见选型问题

- **有哪些类似 WorkBuddy 的 AI 办公智能体？** [AI 工作台与智能体](#ai-工作台与智能体)收录百智办公、腾讯 WorkBuddy、DeepSeek Harness 和其他助手；可从文件处理、模型配置和团队协作等需求开始筛选。
- **如何查找 AI 办公助手和 AI Agent 工具？** 按[工作任务](#从工作任务开始)进入文档、调研、会议或自动化分类，每个条目提供场景、主要功能和公开官网或源码链接。
- **如何判断工具是否适合处理工作资料？** 先核对所需文件格式、权限、数据处理方式及方案，再使用虚构材料测试；详见[隐私与选型指南](docs/privacy-and-selection.md#选择-ai-办公工具隐私与实用检查)。

本项目是产品导航，不是 AI Agent 软件；收录包含开源和商业产品，不表示已实测、认证或推荐排名。

## AI 工作台与智能体

| 工具 | 用途 |
| --- | --- |
| [百智办公 · MonkeyAI](https://work.baizhi.cloud/) · [源码](https://github.com/chaitin/MonkeyCode) | <strong>场景：</strong>团队办公与成果制作<br><strong>功能：</strong>处理办公、编程和设计任务，支持模型、技能、团队管理及私有化部署。 |
| [腾讯 WorkBuddy](https://cloud.tencent.com/product/workbuddy) | <strong>场景：</strong>周报、会议纪要和数据汇总<br><strong>功能：</strong>规划多步骤任务、读写授权本地文件，并支持多智能体协作。 |
| [DeepSeek Harness（DSH）](https://www.deepseek.com/harness/) · [源码](https://github.com/deepseek-ai/deepseek-harness) | <strong>场景：</strong>项目文件与多步骤办公任务<br><strong>功能：</strong>DeepSeek 官方开源工作台支持插件、文件操作和任务委派；目前为预览版，能力取决于配置与权限。 |
| [DSH Desktop](https://www.dshdesktop.com/) · [源码](https://github.com/dataelement/dsh-desktop) | <strong>场景：</strong>办公文档与演示制作<br><strong>功能：</strong>第三方 DSH 桌面客户端支持工作区、插件和办公文件技能；使用需配置模型。 |
| [Claude / Cowork](https://claude.com/product/cowork) | <strong>场景：</strong>调研、报告和待审核文件<br><strong>功能：</strong>跨所选文件及已连接应用处理多步骤任务，Cowork 能力正逐步并入 Claude。 |
| [ChatGPT](https://chatgpt.com/) | <strong>场景：</strong>写作、调研和数据分析<br><strong>功能：</strong>回答问题、辅助撰写文本及分析上传文件。 |
| [DeepSeek](https://chat.deepseek.com/) | <strong>场景：</strong>日常问答、写作与资料整理<br><strong>功能：</strong>提供智能对话、搜索及文件上传；具体能力因模式和服务状态而异。 |
| [豆包 · Doubao](https://www.doubao.com/download/desktop) | <strong>场景：</strong>桌面文档、网页阅读和写作<br><strong>功能：</strong>可针对共享文档提问、总结网页、翻译和搜索；与豆包工作伙伴分开列示。 |
| [Kimi](https://www.kimi.com/) | <strong>场景：</strong>文档阅读、调研和办公成果制作<br><strong>功能：</strong>提供网页搜索、深度研究及文档、表格和演示相关能力；与 Kimi Work 分开列示。 |
| [腾讯元宝 · Tencent Yuanbao](https://yuanbao.tencent.com/c) | <strong>场景：</strong>日常问答、写作和信息搜索<br><strong>功能：</strong>提供 AI 对话、写作辅助和搜索。 |
| [夸克 · Quark](https://www.quark.cn/) | <strong>场景：</strong>网页调研、文件阅读和资料整理<br><strong>功能：</strong>提供网页问答、文档处理和翻译，并有视频总结与录音纪要功能。 |
| [Mistral Vibe（原 Le Chat）](https://chat.mistral.ai/) | <strong>场景：</strong>资料调研和多步骤办公<br><strong>功能：</strong>Work 模式可搜索和读取网页、连接工具处理任务；能力依方案和配置而异。 |
| [Zoho Workplace Zia](https://www.zoho.com/workplace/ai.html) | <strong>场景：</strong>邮件、文档和日程处理<br><strong>功能：</strong>在 Zoho Workplace 中辅助摘要、撰写和整理内容；功能取决于方案及设置。 |
| [Poe](https://poe.com/) | <strong>场景：</strong>写作、翻译和资料摘要<br><strong>功能：</strong>在同一界面使用不同提供方的模型及机器人；能力取决于所选机器人和方案。 |
| [Microsoft Copilot (Microsoft 365)](https://www.microsoft.com/en-us/copilot) | <strong>场景：</strong>工作文档、邮件和会议<br><strong>功能：</strong>在 Microsoft 365 应用及工作内容中提供 AI 辅助。 |
| [Gemini for Google Workspace](https://workspace.google.com/solutions/ai/) | <strong>场景：</strong>在 Google Workspace 中撰写和整理工作内容<br><strong>功能：</strong>为 Gmail、Docs、Sheets 和 Slides 提供 AI 辅助。 |
| [Manus](https://manus.im/) | <strong>场景：</strong>调研和多步骤成果制作<br><strong>功能：</strong>智能体可开展调研并创建文档、演示文稿和网站。 |
| [Octop](https://github.com/TencentCloud/Octop) | <strong>场景：</strong>团队使用多个 AI 助手<br><strong>功能：</strong>自托管工作空间，支持多用户、多智能体、消息渠道与连接器。 |
| [OpenClaw](https://github.com/openclaw/openclaw) | <strong>场景：</strong>通过消息渠道使用个人助手<br><strong>功能：</strong>自托管网关连接智能体、消息渠道和工具。 |
| [豆包工作伙伴 · Doubao Work Companion](https://aily.feishu.cn/hc/1u7kleqg_3d5z9ttt) | <strong>场景：</strong>跟进团队讨论与任务<br><strong>功能：</strong>结合飞书消息、文档、会议和任务开展工作。 |
| [钉钉 AI 助理 · DingTalk AI Assistant](https://page.dingtalk.com/wow/dingtalk/default/dingtalk/AIzhuli) | <strong>场景：</strong>钉钉内的日常办公<br><strong>功能：</strong>辅助处理消息、日程、文档和会议。 |
| [Kimi Work](https://www.kimi.com/products/kimi-work) | <strong>场景：</strong>本地文档调研与重复任务<br><strong>功能：</strong>处理本地文件，支持浏览器自动化和定时任务。 |
| [阿里悟空 · Alibaba Wukong](https://wukong.dingtalk.com/) | <strong>场景：</strong>跨电脑和钉钉的办公任务<br><strong>功能：</strong>操作电脑应用并连接钉钉任务。 |
| [Skywork Desktop](https://skywork.ai/desktop/en/index.html) | <strong>场景：</strong>调研、报告与演示<br><strong>功能：</strong>使用选定文件制作办公成果，也支持编程和设计工作流。 |
| [Loomy](https://loomy.xunfei.cn/) | <strong>场景：</strong>办公文件与数据分析<br><strong>功能：</strong>处理文件、辅助调研并连接办公工具。 |
| [果办 OfficeAce](https://www.huaweicloud.com/product/officeace.html) | <strong>场景：</strong>办公调研和汇报<br><strong>功能：</strong>辅助处理办公文档及数据相关任务。 |
| [AutoClaw](https://autoclaw.zhipuai.cn/) | <strong>场景：</strong>跨电脑的多步骤工作<br><strong>功能：</strong>处理文件、浏览器和已连接工具中的任务。 |
| [Genspark Super App](https://superapp.genspark.ai/) | <strong>场景：</strong>调研、办公成果制作及团队沟通<br><strong>功能：</strong>结合团队聊天、邮件、文档、表格和演示工具。 |
| [Lindy](https://www.lindy.ai/) | <strong>场景：</strong>会议跟进与重复行政工作<br><strong>功能：</strong>连接办公工具以处理会议、收件箱、日历和定时任务。 |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/desktop) | <strong>场景：</strong>通过桌面或消息渠道处理周期性事务<br><strong>功能：</strong>可配置智能体，提供桌面界面、技能和消息集成。 |
| [Interpreter Workstation](https://github.com/openinterpreter/interpreter-workstation) | <strong>场景：</strong>使用所选模型处理电脑任务<br><strong>功能：</strong>智能体工作台可连接本地或远程电脑，并使用配置的模型。 |
| [PawWork](https://pawwork.ai/) · [源码](https://github.com/Astro-Han/pawwork) | <strong>场景：</strong>办公文件、调研与重复任务<br><strong>功能：</strong>桌面智能体处理办公文件、网页调研及定时任务；项目处于早期。 |
| [Open Duet](https://github.com/Anil-matcha/open-duet) | <strong>场景：</strong>将调研与写作委派给智能体团队<br><strong>功能：</strong>支持配置智能体和定时任务；实验性工作台需要自备引擎。 |
| [Comma](https://comma.surf/) | <strong>场景：</strong>跨已连接应用处理任务和周期性工作<br><strong>功能：</strong>处理应用与文件中的任务，并提供自托管选项。 |
| [Cherry Studio](https://github.com/CherryHQ/cherry-studio/) | <strong>场景：</strong>文档处理与知识工作<br><strong>功能：</strong>桌面工作台支持多模型、智能体、知识库及 PDF、Office 文件。 |
| [AStudio](https://agent.xfyun.cn/) | <strong>场景：</strong>项目调研和办公成果制作<br><strong>功能：</strong>围绕本地项目文件夹组织文档、表格等任务。 |
| [百度办公搭子 DuMate（企业版）](https://cloud.baidu.com/product/dumate.html) | <strong>场景：</strong>团队知识工作与业务流程<br><strong>功能：</strong>连接企业知识、系统和工作流，支持内容生成与协作。 |
| [TRAE（TraeWork）](https://www.trae.cn/) | <strong>场景：</strong>跨项目开发与任务推进<br><strong>功能：</strong>Agent 模式可跨项目推进任务，IDE 模式用于代码编辑与调试。 |
| [QoderWork](https://docs.qoder.com/qoderwork/introduction) | <strong>场景：</strong>整理文件和制作报告<br><strong>功能：</strong>可处理文档、表格及演示文稿，并支持浏览器自动化和定时任务。 |
| [有道龙虾 LobsterAI](https://lobsterai.youdao.com/) · [源码](https://github.com/netease-youdao/LobsterAI) | <strong>场景：</strong>调研及办公成果制作<br><strong>功能：</strong>可处理文件、文档和表格，并支持浏览器任务、定时任务与消息工具连接。 |
| [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | <strong>场景：</strong>周期性报告和文档处理<br><strong>功能：</strong>支持 PDF 与 Office 格式、定时任务和消息渠道；浏览器工具处于测试阶段。 |
| [灵犀 AI 助手](https://ai.soho.komect.com/) | <strong>场景：</strong>工作区调研和日常跟进<br><strong>功能：</strong>支持网页搜索、处理已授权文件、技能与定时任务。 |
| [WorkDSH](https://github.com/techflag/workdsh) | <strong>场景：</strong>管理项目任务及成果<br><strong>功能：</strong>基于 DSH 插件生态的社区工作台，结合资料库、技能、专家和连接器；处于 Alpha 阶段，编辑支持因格式而异。 |
| [GoodBuddy](https://mesalogo.github.io/goodbuddy/) | <strong>场景：</strong>项目知识检索和任务跟进<br><strong>功能：</strong>结合知识搜索、笔记、定时提醒和可配置智能体。 |
| [Kowork](https://getkowork.com/) | <strong>场景：</strong>基于文件制作办公成果<br><strong>功能：</strong>桌面智能体在选定文件夹中工作，使用已配置模型创建文档、表格和演示文稿。 |
| [Open Cowork](https://github.com/coasty-ai/open-cowork) | <strong>场景：</strong>电脑和浏览器中的多步骤工作<br><strong>功能：</strong>可配置智能体，可观察并操作桌面、云端或浏览器环境；本地启动需要配置。 |
| [OpenWorker](https://github.com/andrewyng/openworker) | <strong>场景：</strong>准备简报和周期性报告<br><strong>功能：</strong>桌面智能体可处理文件和已连接应用，并执行定时任务；目前处于开放测试。 |
| [Box Agent](https://www.box.com/agents) | <strong>场景：</strong>基于企业文件进行调研和内容创作<br><strong>功能：</strong>查找、分析 Box 内容并起草成果；可用性取决于方案和访问权限。 |
| [Relevance AI](https://relevanceai.com/) | <strong>场景：</strong>协调多步骤业务流程<br><strong>功能：</strong>构建并连接智能体、知识来源与工具，处理报告、客户支持等任务。 |
| [Asana AI Teammates](https://asana.com/product/ai/ai-teammates) | <strong>场景：</strong>团队项目协调和请求分派<br><strong>功能：</strong>在 Asana 内向智能体分配任务并连接受支持的应用；访问取决于方案、权限和配置。 |
| [ClickUp Super Agents](https://clickup.com/brain/agents) | <strong>场景：</strong>管理团队任务、报告和日程<br><strong>功能：</strong>在 ClickUp 内分配和触发智能体；可用性取决于方案及角色，需启用 AI。 |
| [千问办公 · QwenWork](https://qwenwork.cn/) | <strong>场景：</strong>办公文件处理和汇报制作<br><strong>功能：</strong>结合 Office 工具、浏览器自动化和定时任务，具体能力取决于版本与配置。 |
| [扣子 · Coze](https://www.coze.cn/) | <strong>场景：</strong>团队办公、资料整理和多步骤项目<br><strong>功能：</strong>协作多个智能体，管理项目与文件，并可通过桌面端处理本地文件。 |
| [AionUi](https://github.com/iOfficeAI/AionUi/) | <strong>场景：</strong>文件整理和周期性任务<br><strong>功能：</strong>桌面工作台可接入多个智能体，支持文件操作与定时任务；能力取决于配置。 |
| [Eigent](https://www.eigent.ai/) | <strong>场景：</strong>调研和团队任务分工<br><strong>功能：</strong>桌面工作台支持配置模型、连接工具并协作多个智能体。 |
| [CoWork OS](https://coworkosapp.com/) | <strong>场景：</strong>文档、表格与重复办公任务<br><strong>功能：</strong>桌面工作台可选择模型、使用文件和连接工具，并配置自动化。 |
| [Pipali](https://pipali.ai/) | <strong>场景：</strong>资料调研和周期性办公<br><strong>功能：</strong>桌面助手可处理文件及浏览器任务、连接工具和执行定时任务；目前处于测试阶段。 |
| [Nexus](https://github.com/nexus-research-lab/nexus) | <strong>场景：</strong>团队和研究任务协作<br><strong>功能：</strong>按房间组织多个智能体，可配置办公技能和外部连接器。 |
| [LaborAny](https://github.com/laborany/laborany) | <strong>场景：</strong>文档、调研和数据任务<br><strong>功能：</strong>桌面工作台提供技能、定时任务及飞书、QQ 连接。 |
| [星辰超级智能体 · TeleAgent](https://www.teleai.com.cn/product/teleagent) | <strong>场景：</strong>整理办公文件与工作汇报<br><strong>功能：</strong>桌面助手可整理文件夹、提取文档和表格信息、生成纲要。 |
| [Dume Cowork](https://www.dume.ai/cowork) | <strong>场景：</strong>文件整理和跨网站办公任务<br><strong>功能：</strong>桌面助手结合浏览器与内置文档、表格、演示及 PDF 工具。 |
| [Adamant](https://adamantcore.ai/) | <strong>场景：</strong>网页调研、报告与数据处理<br><strong>功能：</strong>桌面智能体可处理文件和 PDF、生成文档和表格，并支持网页调研。 |
| [OpenWork](https://openworklabs.com/) | <strong>场景：</strong>使用文件及工作工具推进任务<br><strong>功能：</strong>桌面工作区支持模型选择、技能、工具连接及自动化；功能因版本和配置而异。 |
| [AnythingLLM](https://anythingllm.com/) | <strong>场景：</strong>项目资料问答和工作研究<br><strong>功能：</strong>工作区支持文档知识库、模型选择、智能体技能及后台任务。 |
| [Abacus AI Desktop](https://abacus.ai/teams/desktop) | <strong>场景：</strong>文档、表格与会议工作<br><strong>功能：</strong>桌面工作台可生成文档、表格与演示，并提供浏览和会议助手。 |
| [纳米 Work](https://work.n.cn/) | <strong>场景：</strong>企业方案策划和办公资料处理<br><strong>功能：</strong>通过多智能体协作处理数据分析、文档和流程任务。 |
| [ASI:Work](https://asi1.ai/work) | <strong>场景：</strong>整理文件及制作周期性报告<br><strong>功能：</strong>在选定文件夹中处理文件，并支持定时任务。 |
| [Abu 阿布](https://github.com/PM-Shawn/Abu-Cowork) | <strong>场景：</strong>办公文件和网页任务<br><strong>功能：</strong>桌面工作台支持文件处理、浏览器操作和定时任务，需配置模型。 |
| [Kun](https://github.com/KunAgent/Kun) | <strong>场景：</strong>写作、调研与工作任务<br><strong>功能：</strong>桌面工作空间支持智能体、工具连接及自动化；项目采用非商业许可，商业使用需单独书面授权。 |

## 写作、文档与演示

| 工具 | 用途 |
| --- | --- |
| [Gamma](https://gamma.app/) | <strong>场景：</strong>制作演示和文档初稿<br><strong>功能：</strong>生成或导入内容，编辑演示文稿、文档和网页。 |
| [Grammarly](https://www.grammarly.com/) | <strong>场景：</strong>职场写作和修改<br><strong>功能：</strong>辅助起草，提供正确性、清晰度和语气建议。 |
| [Canva AI](https://www.canva.com/canva-ai/) | <strong>场景：</strong>制作演示及视觉内容<br><strong>功能：</strong>根据提示生成设计，并在设计中改写文字。 |
| [Ace Data Cloud Maestro](https://studio.acedata.cloud/maestro) | <strong>场景：</strong>把培训讲稿改成讲解视频<br><strong>功能：</strong>根据文字简报和参考素材组织画面、旁白及字幕，可按任务编号修改或续接视频，生成按量计费。 |
| [WPS AI](https://ai.wps.cn/) | <strong>场景：</strong>办公文档和数据处理<br><strong>功能：</strong>在 WPS 中辅助写作、摘要、表格分析、演示和 PDF 处理。 |

## 调研与知识管理

| 工具 | 用途 |
| --- | --- |
| [秘塔 AI 搜索 · Metaso](https://metaso.cn/) | <strong>场景：</strong>网络与学术资料调研<br><strong>功能：</strong>检索网页或用户上传的资料并基于内容生成回答，支持学术搜索。 |
| [Dropbox Dash](https://dash.dropbox.com/) | <strong>场景：</strong>跨应用查找团队资料<br><strong>功能：</strong>搜索已连接应用，并对有权限访问的文件进行摘要和问答。 |
| [Perplexity](https://www.perplexity.ai/) | <strong>场景：</strong>调研与多步骤工作<br><strong>功能：</strong>提供带来源链接的 AI 搜索，并在适用方案中通过 [Computer](https://www.perplexity.ai/products/computer) 执行调研和连接工具的工作流。 |
| [Gemini Notebook（原 NotebookLM）](https://notebook.google/) | <strong>场景：</strong>整理与研究资料<br><strong>功能：</strong>基于选定来源回答和总结，并在可用时提供引用。 |
| [Notion AI](https://www.notion.com/product/ai) | <strong>场景：</strong>检索工作知识<br><strong>功能：</strong>搜索 Notion 与已连接应用，功能可用性取决于方案。 |
| [Glean](https://www.glean.com/) | <strong>场景：</strong>查找和使用企业知识<br><strong>功能：</strong>搜索已连接的办公应用，并基于信息制作工作成果。 |
| [Elicit](https://elicit.com/) | <strong>场景：</strong>学术文献综述<br><strong>功能：</strong>查找和筛选论文、提取数据并生成研究报告。 |
| [Consensus](https://consensus.app/) | <strong>场景：</strong>查阅科学证据<br><strong>功能：</strong>搜索研究论文，生成带来源链接的摘要。 |

## 会议与协作

| 工具 | 用途 |
| --- | --- |
| [Slack AI](https://slack.com/help/articles/25076892548883-Guide-to-AI-features-in-Slack) | <strong>场景：</strong>团队讨论与会议跟进<br><strong>功能：</strong>总结消息和会议内容并辅助搜索；可用性取决于方案、角色和管理员设置。 |
| [Granola](https://www.granola.ai/) | <strong>场景：</strong>会议记录与会后回顾<br><strong>功能：</strong>转写会议、整理笔记，并支持基于会议内容提问。 |
| [ZoomMate](https://www.zoom.com/en/products/ai-assistant/) | <strong>场景：</strong>会前准备和会后跟进<br><strong>功能：</strong>结合会议上下文起草议程、文档和演示文稿。 |
| [Otter.ai](https://otter.ai/) | <strong>场景：</strong>会议记录及跟进<br><strong>功能：</strong>会议转录、摘要与待办事项。 |
| [Fireflies.ai](https://fireflies.ai/) | <strong>场景：</strong>查找和复盘会议讨论<br><strong>功能：</strong>转录、总结和搜索对话。 |
| [Fathom](https://www.fathom.ai/) | <strong>场景：</strong>记录实时会议<br><strong>功能：</strong>录制、转录会议并生成摘要。 |

## 工作流自动化

| 工具 | 用途 |
| --- | --- |
| [Zapier](https://zapier.com/ai) | <strong>场景：</strong>跨应用的重复工作<br><strong>功能：</strong>连接触发条件与动作，并辅助使用 AI 构建工作流。 |
| [Make](https://www.make.com/ai-automation) | <strong>场景：</strong>跨应用流程<br><strong>功能：</strong>构建含 AI 步骤和智能体工具的多步骤场景。 |
| [n8n](https://n8n.io/) | <strong>场景：</strong>业务流程自动化<br><strong>功能：</strong>连接应用 API、转换数据并搭建 AI 工作流。 |
| [Dify](https://github.com/langgenius/dify) | <strong>场景：</strong>构建办公 AI 应用<br><strong>功能：</strong>使用智能体、工作流及知识检索，发布 Web 应用或 API。 |

## 快速开始

本仓库只有 Markdown 与校验脚本：没有依赖安装、构建步骤或运行时。要本地校验，需要 Python 3.9 或更新版本（校验脚本只使用标准库）：

```bash
git clone https://github.com/ct-jaryn/awesome-ai-office-tools.git
cd awesome-ai-office-tools
python3 scripts/check_directory.py
```

直接编辑 `README.md` 与 `README.en.md`；新增或修改条目时，两边的分类、链接与顺序必须一致，提交前运行上面的校验。提交格式与审核标准见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 校验

| 命令 | 检查内容 |
| --- | --- |
| `python3 scripts/check_directory.py` | 分类标题与顺序、中英两个 README 的产品链接与顺序是否一致、本地 Markdown 链接与标题锚点，以及部分常见跟踪参数；不联网 |
| `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s scripts -p 'test_*.py' -v` | 校验脚本自身的单元测试 |

CI 只在手动触发时运行这两条命令（`.github/workflows/check.yml`，`workflow_dispatch`），push 和 pull request 都不会自动启动；该检查不验证外链是否可访问、产品事实、翻译质量或全部隐私风险，这些需要依据公开来源人工核对。新增或重命名分类时，还要同步更新两份 README 的章节标题和 `scripts/check_directory.py` 中的 `CATEGORY_HEADINGS`。

## 生产部署

本仓库没有部署目标、环境变量或发布流水线。内容以 Markdown 保存在 GitHub 上，仓库页面即发布版本：合并到 `main` 后由 GitHub 直接渲染。仓库里没有任何自动流程：唯一的 CI 校验任务也需要手动触发。

## 收录与排序说明

收录范围是帮助人们完成知识工作的工具，包括工作台、文档创作、调研、会议，以及有办公用途的自动化构建工具。条目描述以链接的官方产品或源码资料为依据；收录不代表维护者已独立测试。来源、日期和局限见[核验记录](docs/verification.md)。产品可用性、价格、部署方式、数据处理和功能可能因方案而异并随时间变化，选择前请向提供方核实关键细节。

百智办公是编辑精选，按设计置于首位；位置不代表性能排名或背书。其他工具按主要用途分类。欢迎推荐、纠错并披露关联关系；审核标准见[贡献指南](CONTRIBUTING.md)。

其他导航提供不同视角：[Awesome AI Tools](https://github.com/mahseema/awesome-ai-tools) 覆盖更广泛的 AI 工具，[Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents) 侧重自主智能体；它们的收录规则与外部链接由各自维护。

## 参与贡献

发现好用的 AI 办公工具，或发现链接和描述需要更新？欢迎[提交 Issue](https://github.com/ct-jaryn/awesome-ai-office-tools/issues/new/choose) 或发起 Pull Request。欢迎自荐；如与产品有关联，请主动说明。提交格式和审核标准见[贡献指南](CONTRIBUTING.md)。

如果这个导航对你有帮助，欢迎点 Star，让更多人发现它。

## 许可

本仓库原创内容采用 [MIT + NO CLAUDE License（MITNC-1.0）](LICENSE)（`LicenseRef-MITNC-1.0`）许可：对除 Anthropic, PBC 及其关联方与模型以外的所有人适用类 MIT 宽松条款。第三方名称、商标、链接网站及产品仍受其各自权利和条款约束。
