---
name: assessment-website-builder
description: Design questionnaire-based assessment websites from a topic, create consistent development documents and coding-agent prompts, or build and test static HTML websites from approved specifications. Use for relationship, self-reflection, career and other non-diagnostic quizzes, including Chinese requests such as 测评网站、题库、评分规则、建设性结果、Codex开发提示词.
---
# 测评网站生产工作流

## 输入与模式
接收选题、目标用户、已有文档及可选品牌要求。默认简体中文、电脑端与手机端通用（同一网址、同一套响应式页面）、静态 HTML/CSS/JS，无登录、支付、数据库、运行时 AI API；不调用外部服务。明确标记默认假设，允许用户覆盖。不得将未经验证的测评称为科学量表。
- Design：从选题生成完整开发资料，等待确认。
- Prompt：读取已有资料，检查一致性后生成通用编程助手提示词。
- Full（默认）：Design → 用户确认 → Prompt → Build → 测试 → CloudBase 静态托管文件夹及 ZIP。不得在确认前自行进入开发；确认后直接完成网站，不停留在提示词。
- Build：在 Full 模式确认后自动执行，或用户明确要求开发时，读取已确认资料并实现、测试网站；环境不支持文件或代码执行时说明限制，交付可用文档而非声称已开发。

## 阶段一：产品与测评设计
默认仅制作12–16题标准测评（默认14题，通常3–4维度）；根据主题选择评分模型，结果末尾必须提供综合选择建议。
1. 明确测评核心问题、适用对象、非适用对象、使用情境、用户价值。仅在缺少关键信息时提问。
2. 阅读 [assessment-design.md](references/assessment-design.md)，设计维度、题目、计分和结果。先确定测量对象与评分规则，再写题目和结果。
3. 阅读 [deliverables.md](references/deliverables.md)，生成 01–09 文件。使用独立项目目录，不修改 Skill 本身。所有文件内容必须完整，不能只给提纲。
4. 逐项核对题目、维度、评分、结果 ID 和电脑端及手机端页面行为；用极端、临界及混合答案验证。报告未解决的问题。
5. 展示核心设计、完整题库、结果类型、评分依据、综合选择建议及假设，等待用户确认。修改时同步所有受影响文件并重新检查。

## 阶段二：开发提示词与交付
1. 读取所有已确认文件；Prompt 模式也必须先检查文件缺失或冲突，不得猜测核心计分逻辑。
2. 按 [deliverables.md](references/deliverables.md) 生成 10_Development_Prompt.md，使用平台无关的指令，可直接发给 Codex、Claude Code 或其他编程助手。
3. 打包项目资料为独立 ZIP（如 assessment-project.zip），提供文件清单、开发提示词及未验证事项。无打包能力时提供逐文件内容并说明限制。

## Build 模式
阅读 [build-and-test.md](references/build-and-test.md)。以批准的 JSON 数据和规则为唯一事实来源，不擅自改题、改分或改结果。实现静态网站并测试；仅在真实执行后报告测试通过。不得自动部署或收集用户数据。输出可直接上传腾讯云 CloudBase 静态网站托管的独立 website/ 文件夹及 website.zip，并另存开发资料、运行方法、测试结果及已知限制。只交付文件，不登录云平台、不部署、不生成虚假网址。
