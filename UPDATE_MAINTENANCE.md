# ice-cream 更新维护说明 / Update and Maintenance Guide

**[简体中文](#简体中文) | [English](#english)**

## 简体中文

版本：**0.6.17** · 更新日期：**2026-12-22**

### 下载与核验

- [下载 ice-cream-0.6.17.xpi](https://raw.githubusercontent.com/ice-cream-cpu/Zotero-Plugin-Paper-Reading/main/release-assets/ice-cream-0.6.17.xpi)
- 文件大小：648,417 字节。
- SHA-256：`5858140af74ffa9aaec2059dfb270a21a967b024999a3efa6ebc338dd0ce626d`
- [中文使用说明](README.md) · [版本更新记录](CHANGELOG.md)

下载后应得到 `.xpi` 文件，不要解压。若从 GitHub Releases 下载，请选择版本对应的 XPI，不是页面自动生成的 Source code 压缩包。本文件的直链独立于是否建立了对应 Release。

### 0.6.17 更新内容

- 新增 **Page range**，可按 PDF 物理页码或正文印刷页码指定章节，保留原始 PDF 不变。
- 修复 Qwen4-Max 图片参数错误，支持直接发送 PDF；DeepSeek 通过文件接口解析并引用 PDF。
- 请求失败时分步尝试其他发送方式。回复下方显示实际使用的方式和页码。
- 精简重复提示和重叠正文，保留对话历史、引用与公式排版要求。

### 如何升级

1. 保存当前未发送的问题，必要时备份 Zotero 数据和偏好设置。
2. 下载本页提供的 `ice-cream-0.6.17.xpi`。
3. 在 Zotero 打开“工具 → 插件”，点击齿轮，选择“从文件安装插件 / Install Add-on From File”。
4. 选中 XPI 并确认覆盖安装，然后正常重启 Zotero。不必先卸载旧版，也不必删除会话。
5. 在插件管理器确认版本为 `0.6.17`。打开 ice-cream，确认原有模型设置和历史会话仍在。
6. 先用 Settings 中的 API 测试验证纯文本，再用一份短小、允许上传的 PDF 测试论文问答。

插件自带更新地址，Zotero 可以通过 [updates.json](updates.json) 检查更新；是否立即发现更新取决于客户端检查时间。手动覆盖安装同样可用。

### DeepSeek 配置与 PDF 使用

- 官方接口示例：Provider 选择 DeepSeek，Endpoint 填 `https://api.deepseek.com`，填写自己的 API 密钥。
- Model 使用账户实际支持的模型 ID；本次真实连通性验证使用 `deepseek-flash`。可点击 Refresh 读取可用模型，服务商可能更新模型名称与能力。
- 在 Zotero 选中文献，按需勾选 Full text、PDF，再点击 Use Selection，然后发送问题。
- Use Selection 决定本轮是否显式附带论文；后续直接追问会携带文本对话历史及本地检索证据，不会默认重新上传整份 PDF。
- 若 PDF 请求失败，查看状态中是“上传/解析失败”还是“模型请求失败”，再检查错误内容、账户权限、余额和网络。不要把更换 API 密钥作为所有错误的通用解决方式。

### 如何指定章节

勾选 **Page range**，在 **From** 和 **To** 输入起止页，包含首尾两页。默认从 PDF 第一张（包括封面）算起。若按正文页码选择，请勾选 **Printed pages**，填入一对对应页码。例如正文第 1 页是 PDF 第 13 页，输入 30 到 40 就会发送 PDF 第 42 到 52 页。

**只发指定章节**：保持 **Try whole paper first** 关闭。新附带的正文、PDF 和页面图像都会限制在该范围内。勾选它则允许先发送整篇，后续图片重试也可能包含全部页面。多篇论文共用同一范围；页码对应关系不同或正文重新编号时，请分别选取或使用物理页码。

### PDF 和页面图片何时发送

点击 **Use Selection** 并启用 **PDF** 后，插件依次尝试：整篇 PDF → 指定范围 PDF → 正文和全部页面图像 → 仅全部页面图像 → 指定页图像。成功即停止。若仅允许指定范围，所有步骤都遵守该范围；未指定时，插件会为选页步骤自动检索相关页。关闭 **Full text** 会跳过附带提取正文的步骤。

- 在回复下方查看实际发送方式和物理页码。例如 `2/5 PDF range · S1:p42-52` 表示第一篇论文的第 42 至 52 页通过第二种方式发送成功。
- 未再次点击 Use Selection 时，追问会带上文字历史并检索已加入的论文。启用 PDF 且涉及图、表或公式时，可附带相关页图片，单篇最多 6 页，多篇合计最多 12 页。
- [Qwen 原生 PDF](https://help.aliyun.com/zh/model-studio/pdf-understanding) 和 [DeepSeek 文件解析](https://api-docs.deepseek.com/zh-cn/guides/document_parsing/) 的单文件页数上限分别为 256 和 1,000。文件大小、编码后请求体或模型上下文可能更早达到上限。大论文建议先选一个章节。
- 已知无法发送、重复或未授权的步骤会跳过。停止、认证失败、余额不足、权限或限流错误会终止重试。其他错误在可用方式都失败后汇总。重试可能额外计费。

### 费用与隐私

- PDF 解析、模型输入、输出和图片可能产生 API 费用；费用由所选提供方收取。
- DeepSeek 上传请求设置一小时自动过期，不要求永久保存文件。这不等于删除服务商日志，仍须遵守其数据政策。
- 点击 Stop 可中止客户端等待和后续发送，但服务端已经开始的解析可能继续并计费。请避免连续重复点击重试长论文。
- Clear 删除当前会话的本地文本历史，不是删除提供方数据的按钮，也不会删除 Zotero 中的原论文。
- 不要上传不允许外传的论文、未公开数据或敏感附件。API 密钥由用户自行填写，本仓库不附带密钥。

### 反馈与维护信息

请通过[公开仓库 Issues](https://github.com/ice-cream-cpu/Zotero-Plugin-Paper-Reading/issues)反馈问题。建议提供插件版本、Zotero 版本、操作系统、提供方、模型 ID、Endpoint 主机及接口路径、复现步骤和完整错误文字。涉及图片问题时，可说明 Full text/PDF 的勾选状态、是否点击 Use Selection、论文页数和提问示例。

提交前请遮挡 API 密钥、私人对话、个人路径和保密论文内容。优先使用可公开的小型示例，不要直接提交个人 Zotero 偏好设置或完整日志文件。新版本的变化会记录在 CHANGELOG，安装和使用方式以中英文 README 为入口。

## English

Version: **0.6.17** · Updated: **2026-12-22**

### Download and Verification

- [Download ice-cream-0.6.17.xpi](https://raw.githubusercontent.com/ice-cream-cpu/Zotero-Plugin-Paper-Reading/main/release-assets/ice-cream-0.6.17.xpi)
- Size: 648,417 bytes.
- SHA-256: `5858140af74ffa9aaec2059dfb270a21a967b024999a3efa6ebc338dd0ce626d`
- [English usage guide](README_EN.md) · [Changelog](CHANGELOG.md)

Keep the downloaded `.xpi` intact. When downloading from GitHub Releases, choose the versioned XPI rather than GitHub's automatically generated Source code archives. The direct link above works independently of whether a matching Release entry exists.

### What Changed

- **Page range** selects a chapter by physical PDF pages or printed page numbers without modifying the original.
- Fixed image requests for Qwen4-Max and enabled direct PDF input. DeepSeek uses the Files API for PDF parsing.
- Failed requests can retry with a different format. The reply shows which method and pages worked.
- Shorter instructions and deduplicated excerpts retain conversation history, citations and math formatting.

### Updating

1. Save unsent input and back up Zotero data and preferences as needed.
2. Download `ice-cream-0.6.17.xpi` above.
3. Open Zotero's Tools → Plugins, click the gear, and choose Install Add-on From File.
4. Select the XPI, confirm replacement, and restart Zotero normally. You do not need to uninstall or delete conversations first.
5. Check version `0.6.17` in the plugin manager and confirm your saved settings and history remain available.
6. Test text-only connectivity in Settings, then try a short PDF that you are allowed to upload.

The built-in update URL lets Zotero check [updates.json](updates.json). Discovery depends on the client's update-check timing; manual installation remains available.

### DeepSeek Setup and Paper Evidence

Select DeepSeek, use `https://api.deepseek.com` for the official endpoint, and enter your own API key. Choose an ID supported by your account; the live test for this build used `deepseek-flash`. Refresh retrieves the endpoint's catalog; names and capabilities may change.

Select a paper in Zotero, enable Full text and/or PDF as appropriate, click Use Selection, and ask your question. Use Selection explicitly attaches paper evidence for that turn. Follow-ups include text history and locally retrieved evidence without automatically uploading the whole PDF again.

For failures, distinguish upload/parsing errors from chat errors, then check the error text, permissions, balance, and network. Replacing the API key is not a universal remedy.

### Choosing a Chapter

Enable **Page range** and enter **From** and **To**, inclusive. Physical page 1 is the first page of the PDF, including the cover. For printed numbering, check **Printed pages** and enter a matching pair. If printed page 1 is PDF page 13, selecting 30 to 40 sends PDF pages 42 to 52.

**To send only a chapter**, leave **Try whole paper first** off. This restricts new text excerpts, PDF pages and images. Turning it on permits the entire paper, including all-page image retries. The range applies to every selected PDF. Use physical numbers or attach papers separately if numbering restarts or offsets differ.

### PDF and Page-Image Delivery

With **Use Selection** and **PDF** enabled, ice-cream tries the whole PDF, a PDF excerpt, text plus all page images, all images alone, then selected images. It stops at the first success. A range-only choice restricts every step. Without a range, the plugin selects relevant pages for the excerpt steps. Disabling **Full text** excludes extracted text.

- The reply shows the successful method and physical page numbers. For example, `2/5 PDF range · S1:p42-52` means the second method sent pages 42 through 52 of the first paper.
- Without another Use Selection, follow-ups use text history and locally retrieved evidence. With PDF enabled, questions about figures, tables or equations may include up to 6 images for one paper or 12 total for several papers.
- [Qwen PDF input](https://help.aliyun.com/zh/model-studio/pdf-understanding) and [DeepSeek parsing](https://api-docs.deepseek.com/zh-cn/guides/document_parsing/) allow up to 256 and 1,000 pages per file respectively. Size, encoded request body or context limits may apply sooner. Try a chapter first for a long thesis.
- Unavailable, duplicate and disabled methods are skipped. Stop, authentication, billing, permission and rate-limit errors halt retries. Other failures are summarized after all available methods fail. Retries can cost extra.

### Cost and Privacy

Providers may charge for PDF parsing, input/output tokens, and images. DeepSeek uploads request a one-hour expiry rather than permanent file retention; this does not erase provider logs or override its data policy. Stop cancels client-side waiting and subsequent sending, but server-side parsing may continue and incur charges. Avoid repeatedly retrying long papers.

Clear removes the current local conversation's text history, not provider-held data or the original Zotero PDF. Only upload material you are authorized to share. This repository contains no API keys.

### Reporting Issues

Use [Issues](https://github.com/ice-cream-cpu/Zotero-Plugin-Paper-Reading/issues). Include the plugin, Zotero and OS versions; provider and model ID; endpoint host/path; steps; and error text. For visual questions, include Full text/PDF state, Use Selection actions, page count, and an example question.

Redact credentials, private conversation content, personal paths, and confidential paper content. Prefer a small public example; do not attach your preferences file or unreviewed full logs. Version changes are recorded in CHANGELOG; the Chinese and English README files remain the main installation and usage guides.
