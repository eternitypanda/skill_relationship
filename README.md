# Assessment Website Builder | 通用测评网站生产助手

版本：2.2.0 · GitHub Ready

面向婚恋、自我探索、职业倾向等非诊断性测评，输入主题，经过设计确认后生成可上传腾讯云 CloudBase 静态托管的响应式网站。

## 功能

- 标准测评：12–16题，默认14题，通常3–4维度。
- 情境化题目、按主题选择评分模型、建设性结果及综合选择建议。
- 生成10份开发资料，确认后开发、测试并打包网站。
- 同一网址适配电脑、手机和平板；原生 HTML/CSS/JS，无运行时 AI、登录、支付或数据库。

## 安装与调用

将本仓库克隆或解压至本地，保留 SKILL.md、agents/、references/ 的相对位置。对于支持用户级 Skills 的 Codex 版本，可将整个目录放入 `~/.agents/skills/assessment-website-builder/`，重新启动后尝试调用 `$assessment-website-builder`。具体安装位置及自动发现能力取决于客户端版本。

通用备用方式：将本目录放进项目，让编程助手读取 `SKILL.md` 及其引用文件并执行。支持上传 Skill ZIP 的客户端可使用完整 `skill.zip`。

示例指令：

```text
$assessment-website-builder
制作一个「我是否适合进入婚姻」的测评网站。
先展示完整测评设计供我确认，确认后开发并测试，交付 CloudBase 静态托管文件夹及 ZIP。
```

更多示例见 `examples/`。支持 Design、Prompt、Full（默认）、Build 四种模式，详见 SKILL.md。

## 最终交付与部署

```text
website/
  index.html
  css/style.css
  js/assessment-data.js
  js/scoring.js
  js/app.js
  assets/ (按需)
```

`website.zip` 解压后根部直接包含 index.html、css/、js/ 等文件。将这些内容上传到 CloudBase 静态托管目标目录，使用托管环境提供的网址。无需 npm install 或构建。开发文档和测试报告不上传。Skill 不登录云平台、不自动部署、不保证免费额度或网址可用性。

## 隐私与限制

默认不上传或持久化答题数据。测评为自我探索和决策辅助，不是经验证的心理量表或临床诊断，不替代专业意见。静态链接可能被转发，不具备付费访问控制。小红书交付应遵守平台规则。

## 维护

建议私有仓库，默认分支 main，版本标签 v2.2.0。更新时同步检查核心指令、引用文件和示例，记录 CHANGELOG.md。不要提交账号密钥、用户答案或真实客户数据。

当前未授予开源许可证；公开分发前由权利人决定授权方式。各客户端与 CloudBase 实际部署兼容性仍需验证。
