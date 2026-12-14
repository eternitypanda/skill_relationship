# 项目交付文件规范

| 文件 | 必备内容 |
|---|---|
| 01_Product_Requirements.md | 定位、目标用户、核心问题、范围、非目标、假设、用户价值 |
| 02_Assessment_Framework.md | 维度 ID、定义、权重、题量、逐题蓝图、题目审查、设计依据与局限 |
| 03_Question_Bank.json | 完整题库、稳定 ID、维度、选项及实际分值 |
| 04_Scoring_Logic.md | 模型选择理由、公式、权重、区间、未知与缺答处理、舍入、优先规则、并列与兜底、可复算示例 |
| 05_Result_Content.json | 完整结果类型与文案、维度文案、综合选择建议、安全提示（如适用） |
| 06_UI_Design.md | 视觉主题、色彩、字体、间距、组件状态、电脑端与手机端响应式布局、断点及触控/鼠标/键盘交互 |
| 07_Interaction_Flow.md | 首页、答题、返回修改、进度、结果、重测及异常状态 |
| 08_Technical_Requirements.md | 同一网址及响应式静态架构、数据加载、隐私、运行与部署要求 |
| 09_Acceptance_Criteria.md | 可执行验收用例、输入、预期分数及结果 ID、交互和双端响应式测试（首页、答题、结果、重测） |
| 10_Development_Prompt.md | 阶段二生成的可直接发送给编程助手的完整指令 |

## 数据契约
03 JSON 示例（仅示意结构，交付时填满所有题目）：
```json
{"dimensions":[{"id":"d1","label":"维度名称","weight":1}],"questions":[{"id":"q1","dimensionId":"d1","text":"题干","options":[{"id":"a","label":"选项一","score":0},{"id":"b","label":"选项二","score":4}]}]}
```
05 JSON 示例：
```json
{"profiles":[{"id":"p1","min":0,"max":50,"title":"结果标题","summary":"核心结论","strengths":[],"risks":[],"advice":[],"reflectionQuestions":[],"actionPlan":[],"choiceRecommendation":{"direction":"优先方向","rationale":"依据","conditions":[],"alternatives":[],"reassessWhen":[],"nextSteps":[]}}],"dimensionFeedback":[{"dimensionId":"d1","bands":[{"min":0,"max":100,"text":"维度解读","advice":"建议"}]}],"disclaimer":"探索性自评，不是诊断。"}
```
示例仅适用于连续区间模型，区间不是完整规则。使用区间时必须覆盖 0–100 且无重叠；最后区间包含 100。每个连续维度也必须覆盖全区间。类型或条件模型改用明确的贡献向量或有序规则，不强制使用 min/max。每个主结果（含信息不足及安全分支）必须有完整 choiceRecommendation，禁止空数组或占位文案。权重为正数，计算时除以权重总和。所有 ID 唯一且引用存在；每个计分维度至少三题且可能分数范围非零。默认所有题必答。若另设类型规则或安全触发，扩展 JSON 并在 04 明确优先级和算法。JSON 必须合法，无注释、无占位符。

## 开发提示词结构
明确项目目标、文件清单和读取顺序、技术限制、页面与交互、数据契约、评分实现、UI、测试、交付及运行方式。要求先报告冲突，再实现；题库与结果 JSON 为内容来源，04 为评分语义来源，冲突时停止并询问，不得擅自修改。要求执行验收用例，列出实际测试与未执行项。禁止自动部署和未经授权的网络请求。提示词不依赖任何平台专属命令或 API。

开发提示词必须明确电脑端和手机端均为正式支持对象，采用同一网址、同一代码和评分规则；要求按 build-and-test.md 的双端规范验收，不得只实现手机端或将手机界面简单拉伸。

## 最终网站交付
Full 与 Build 模式必须交付独立 website/ 及 website.zip（ZIP 根部为 index.html），而非仅交付开发文档。08、09、10 必须写入 build-and-test.md 的 CloudBase 静态托管目录、相对路径、免构建、根路径/子路径测试及打包要求。开发资料 ZIP 与网站 ZIP 分开；用户仅需上传解压后的网站文件，不上传开发资料。不得声称已部署或已生成公网网址。
