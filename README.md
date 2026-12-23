# 徐志祥 · AI 应用与工业软件开发

我做智能体应用、语音交互和 CAD 自动化。最近关注两个问题：怎样让 AI 助手在多次对话后仍能记住用户的需求，以及怎样让工程师从一张图纸出发，找到相似设计、生成模型并完成出图。

[个人网站](https://xzx9353.github.io/xzx01/) · [视频与截图](https://xzx9353.github.io/xzx01/#showcase) · [项目经历](https://xzx9353.github.io/xzx01/#projects)

## 个人作品

### Java AI · 智能对话与长期记忆

用户可以在不同页面继续和同一个数字人交谈。助手会记住偏好，并保留对应的原始消息。遇到新旧说法冲突时，用户可以核对来源、确认更新或恢复历史版本。

- 用 Spring Boot 和 React 实现流式对话，支持本地及云端模型。智能体通过 MCP 调用工具，用户可以查看审批记录和执行结果。
- 用 WebRTC 接入实时数字人。本机使用 Gemma 4 E4B 进行的 15 次测试中，首字响应中位数为 **0.79 秒**，首次出声中位数为 **2.17 秒**。

[功能截图](https://xzx9353.github.io/xzx01/java-ai.html) · [数字人演示](https://xzx9353.github.io/xzx01/java-ai.html#companion) · [测试条件与记录](https://xzx9353.github.io/xzx01/java-ai.html#bench)

[![Java AI 按类别展示长期记忆及来源](https://xzx9353.github.io/xzx01/assets/java-ai/layers.jpg)](https://xzx9353.github.io/xzx01/assets/java-ai/layers.jpg)

### 蓝莓花朵与花苞计数

在自建数据集上分别训练 YOLOv8-seg 和 Mask R-CNN，比较两种模型对单朵花和花苞的分割、计数表现。Mask R-CNN 的检测框 mAP@50 为 **0.872**，掩膜 mAP@50 为 **0.865**。

[![蓝莓花朵与花苞的实例分割预测结果](https://xzx9353.github.io/xzx01/assets/yolo-seg-pred.jpg)](https://xzx9353.github.io/xzx01/assets/yolo-seg-pred.jpg)

### 个人简历与作品展示网站

把项目经历、演示视频、功能截图和测试记录整理成可浏览的作品集，方便访客从项目概览进入具体的交互演示。

## 企业项目经历

### 工程设计与产品管理

| 项目 | 解决的问题 |
| --- | --- |
| 工程图纸多模态检索 | 工程师可以用文字、参考图或两者组合查找相似图纸，并直接定位到原始 PDF 的对应页和图块。 |
| 二维图纸转三维模型 | 从 PDF 工程图发起建模任务，在 SOLIDWORKS 中生成可继续编辑的原生模型，供工程师复核。 |
| SOLIDWORKS 出图插件 | 自动创建工程图、筛选尺寸、同步技术要求和属性，减少导出 CAD 与 PDF 前的重复操作。 |
| CAD 资源管理平台 | 集中管理企业 CAD 设计资源，支持多个组织分别管理各自的资源空间。 |
| PLM 项目看板 | 自动汇总并定期刷新产品生命周期管理系统中的项目数据，方便团队集中查看进度。 |

### 智能体与语音交互

- **智引飞轮 · 企业智能体平台**。负责智能体调度、工具权限和会话记忆，让智能体能根据任务选择工具、检索知识库并执行后续步骤。
- **实时数字人交互系统**。独立完成从语音识别、模型回答到语音合成的交互流程，参与一体机部署和界面定制。
- **多语言语音识别服务**。基于 Whisper、FunASR 和 SenseVoice 封装转写服务，支持长音频处理与印尼语识别。截至 2025 年底，累计完成超过 **14.9 万小时**音频转写。
- **华为昇腾大模型应用**。参与国产算力环境中的模型部署与应用验证，参赛项目获二等奖。
- **AI 平台定制与本地部署**。基于 Dify、MaxKB 调整界面与功能，用 Ollama、Xinference 部署模型，并开展领域微调实验。

[![实时数字人交互界面与功能菜单](https://xzx9353.github.io/xzx01/assets/digital-human-arch-poster.jpg)](https://xzx9353.github.io/xzx01/assets/digital-human-arch-poster.jpg)

## 原型与开源项目实践

| 项目 | 实践内容 |
| --- | --- |
| AI 对话平台 | 使用 React 和 TypeScript 开发登录与聊天页面，在对话中展示大模型工具调用结果。 |
| 自然语言驱动 CAD 绘图 | 将 CAD 绘图操作封装成 MCP 工具，让模型根据文字需求调用绘图功能。 |
| 智能家具设计原型 | 演示如何用大模型根据家居设计需求生成家具设计方案。 |
| 语音合成评测 | 对比多种 TTS 模型的合成效果，为数字人助手选择发声方案。 |
| Cascadia PLM 二次开发 | 在现有 PLM 系统上调整本地化页面路由，整理部署与恢复文档。 |
| LobeHub 部署实践 | 使用开源项目的 Vercel 模板初始化智能体工作空间。 |

[![左侧为自然语言绘图指令，右侧为 CAD 绘图结果](https://xzx9353.github.io/xzx01/assets/cad-mcp.jpg)](https://xzx9353.github.io/xzx01/assets/cad-mcp.jpg)

这里只展示项目功能和公开演示。企业项目省略内部实现、业务数据和源代码。
