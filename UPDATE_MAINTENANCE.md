# ice-cream 更新维护说明 / Update and Maintenance Guide

**[简体中文](#简体中文) | [English](#english)**

## 简体中文

版本：**0.6.16** · 更新日期：**2026-12-04**

### 下载与核验

- [下载 ice-cream-0.6.16.xpi](https://raw.githubusercontent.com/ice-cream-cpu/Zotero-Plugin-Paper-Reading/main/release-assets/ice-cream-0.6.16.xpi)
- 文件大小：440,007 字节。
- SHA-256：`bd595e49db9199a3f1c263ebac9b47a3e0be7d6c5bde61614965932f5ba871be`
- [中文使用说明](README.md) · [版本更新记录](CHANGELOG.md)

下载后应得到 `.xpi` 文件，不要解压。若从 GitHub Releases 下载，请选择版本对应的 XPI，不是页面自动生成的 Source code 压缩包。本文件的直链独立于是否建立了对应 Release。

### 0.6.16 修复了什么

修复 DeepSeek 附带论文 PDF 时出现的 `file_data only accepts images` 错误。旧发送方式把 PDF 放进了只接受内嵌图片的字段；新版采用完整文件上传、文字与图表解析，再引用文件 ID 进行问答。

上传和解析阶段会在对话状态中显示。针对图表的追问不再自动改用旧版 DeepSeek 视觉模型，发送时保留用户选择的模型。其他厂家原有发送格式、已保存的会话、API 密钥和设置不变。

DeepSeek 文件上传或解析失败时会直接报错，不会悄悄改成少量页面截图。服务端解析包含其识别到的文字与图表，不代表每张图、每个公式都能无误识别。

### 如何升级

1. 保存当前未发送的问题，必要时备份 Zotero 数据和偏好设置。
2. 下载本页提供的 `ice-cream-0.6.16.xpi`。
3. 在 Zotero 打开“工具 → 插件”，点击齿轮，选择“从文件安装插件 / Install Add-on From File”。
4. 选中 XPI 并确认覆盖安装，然后正常重启 Zotero。不必先卸载旧版，也不必删除会话。
5. 在插件管理器确认版本为 `0.6.16`。打开 ice-cream，确认原有模型设置和历史会话仍在。
6. 先用 Settings 中的 API 测试验证纯文本，再用一份短小、允许上传的 PDF 测试论文问答。

插件自带更新地址，Zotero 可以通过 [updates.json](updates.json) 检查更新；是否立即发现更新取决于客户端检查时间。手动覆盖安装同样可用。

### DeepSeek 配置与 PDF 使用

- 官方接口示例：Provider 选择 DeepSeek，Endpoint 填 `https://api.deepseek.com`，填写自己的 API 密钥。
- Model 使用账户实际支持的模型 ID；本次真实连通性验证使用 `deepseek-flash`。可点击 Refresh 读取可用模型，服务商可能更新模型名称与能力。
- 在 Zotero 选中文献，按需勾选 Full text、PDF，再点击 Use Selection，然后发送问题。
- Use Selection 决定本轮是否显式附带论文；后续直接追问会携带文本对话历史及本地检索证据，不会默认重新上传整份 PDF。
- 若 PDF 请求失败，查看状态中是“上传/解析失败”还是“模型请求失败”，再检查错误内容、账户权限、余额和网络。不要把更换 API 密钥作为所有错误的通用解决方式。

### 页面图片什么时候发送

| 情况 | 实际行为 |
| --- | --- |
| 后续未点击 Use Selection，但会话已有论文、PDF 仍勾选，问题包含图、表格、公式等关键词 | 自动筛选相关页面图片；单篇最多 6 页，多篇合计最多 12 页 |
| Use Selection 加 PDF，且使用插件判定需页面图片的 Qwen 模型 | 按相关性渲染页面，合计最多 48 页 |
| 已附加 PDF，模型请求错误被识别为不支持 PDF | 尝试相关页面图片重试，合计最多 32 页；DeepSeek 文件上传/解析失败不进入此重试 |
| 没有取得可附带的 PDF | 尝试读取当前打开的 PDF 页截图；能否发送取决于是否取得页面图像 |

以上为插件的选择规则，不是服务商额度。当前没有“强制全部页面逐页发送”的手动开关；相关页图片不等于完整论文。Full text 控制提取文本，PDF 控制文件或页面图像，两者并非同一个选项。

### 费用、文件与隐私

- PDF 解析、模型输入、输出和图片可能产生 API 费用；费用由所选提供方收取。
- DeepSeek 上传请求设置一小时自动过期，不要求永久保存文件。这不等于删除服务商日志，仍须遵守其数据政策。
- 点击 Stop 可中止客户端等待和后续发送，但服务端已经开始的解析可能继续并计费。请避免连续重复点击重试长论文。
- Clear 删除当前会话的本地文本历史，不是删除提供方数据的按钮，也不会删除 Zotero 中的原论文。
- 不要上传不允许外传的论文、未公开数据或敏感附件。API 密钥由用户自行填写，本仓库不附带密钥。

### 反馈与维护信息

请通过[公开仓库 Issues](https://github.com/ice-cream-cpu/Zotero-Plugin-Paper-Reading/issues)反馈问题。建议提供插件版本、Zotero 版本、操作系统、提供方、模型 ID、Endpoint 主机及接口路径、复现步骤和完整错误文字。涉及图片问题时，可说明 Full text/PDF 的勾选状态、是否点击 Use Selection、论文页数和提问示例。

提交前请遮挡 API 密钥、私人对话、个人路径和保密论文内容。优先使用可公开的小型示例，不要直接提交个人 Zotero 偏好设置或完整日志文件。新版本的变化会记录在 CHANGELOG，安装和使用方式以中英文 README 为入口。

## English

Version: **0.6.16** · Updated: **2026-12-04**

### Download and Verification

- [Download ice-cream-0.6.16.xpi](https://raw.githubusercontent.com/ice-cream-cpu/Zotero-Plugin-Paper-Reading/main/release-assets/ice-cream-0.6.16.xpi)
- Size: 440,007 bytes.
- SHA-256: `bd595e49db9199a3f1c263ebac9b47a3e0be7d6c5bde61614965932f5ba871be`
- [English usage guide](README_EN.md) · [Changelog](CHANGELOG.md)

Keep the downloaded `.xpi` intact. When downloading from GitHub Releases, choose the versioned XPI rather than GitHub's automatically generated Source code archives. The direct link above works independently of whether a matching Release entry exists.

### What Changed

DeepSeek PDF requests no longer place PDF bytes in the image-only `file_data` field. They upload the complete original PDF using text-and-figure parsing, then reference the returned file ID in chat. Progress distinguishes upload/parsing from waiting for an answer. Visual follow-ups retain the selected model instead of forcing a legacy vision model.

Upload/parsing failures are reported directly rather than silently substituting a small screenshot sample. Server-side recognition includes detected text and figures, not a guarantee that every figure or equation is recognized correctly. Other providers' existing transports, conversations, and saved settings are preserved.

### Updating

1. Save unsent input and back up Zotero data and preferences as needed.
2. Download `ice-cream-0.6.16.xpi` above.
3. Open Zotero's Tools → Plugins, click the gear, and choose Install Add-on From File.
4. Select the XPI, confirm replacement, and restart Zotero normally. You do not need to uninstall or delete conversations first.
5. Check version `0.6.16` in the plugin manager and confirm your saved settings and history remain available.
6. Test text-only connectivity in Settings, then try a short PDF that you are allowed to upload.

The built-in update URL lets Zotero check [updates.json](updates.json). Discovery depends on the client's update-check timing; manual installation remains available.

### DeepSeek Setup and Paper Evidence

Select DeepSeek, use `https://api.deepseek.com` for the official endpoint, and enter your own API key. Choose an ID supported by your account; the live test for this build used `deepseek-flash`. Refresh retrieves the endpoint's catalog; names and capabilities may change.

Select a paper in Zotero, enable Full text and/or PDF as appropriate, click Use Selection, and ask your question. Use Selection explicitly attaches paper evidence for that turn. Follow-ups include text history and locally retrieved evidence without automatically uploading the whole PDF again.

For failures, distinguish upload/parsing errors from chat errors, then check the error text, permissions, balance, and network. Replacing the API key is not a universal remedy.

### Page-Image Triggers

| Situation | Behavior |
| --- | --- |
| Follow-up without Use Selection, with remembered papers, PDF enabled, and figure/table/equation keywords | Relevant page images: up to 6 for one source and 12 total for multiple sources |
| Use Selection with PDF enabled on Qwen models routed to page images by the plugin | Relevant pages, up to 48 total |
| An attached-PDF chat error recognized as unsupported PDF | Page-image retry, up to 32 total; DeepSeek upload/parsing failures do not enter this retry |
| No attachable PDF was obtained | Attempt to capture the currently open PDF page, if accessible |

These are plugin selection rules, not provider quotas. There is no manual force-all-pages image switch in this build. Selected page images are not the entire paper. Full text controls extracted text; PDF controls original-file or page-image evidence.

### Cost and Privacy

Providers may charge for PDF parsing, input/output tokens, and images. DeepSeek uploads request a one-hour expiry rather than permanent file retention; this does not erase provider logs or override its data policy. Stop cancels client-side waiting and subsequent sending, but server-side parsing may continue and incur charges. Avoid repeatedly retrying long papers.

Clear removes the current local conversation's text history, not provider-held data or the original Zotero PDF. Only upload material you are authorized to share. This repository contains no API keys.

### Reporting Issues

Use [Issues](https://github.com/ice-cream-cpu/Zotero-Plugin-Paper-Reading/issues). Include the plugin, Zotero and OS versions; provider and model ID; endpoint host/path; steps; and error text. For visual questions, include Full text/PDF state, Use Selection actions, page count, and an example question.

Redact credentials, private conversation content, personal paths, and confidential paper content. Prefer a small public example; do not attach your preferences file or unreviewed full logs. Version changes are recorded in CHANGELOG; the Chinese and English README files remain the main installation and usage guides.
