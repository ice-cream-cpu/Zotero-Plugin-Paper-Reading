# Changelog

## 0.6.17 - 2026-12-22

### 简体中文

- 新增 **Page range**，可按 PDF 物理页码或正文印刷页码指定章节，保留原始 PDF 不变。
- 修复 Qwen4-Max 图片参数错误，支持直接发送 PDF；DeepSeek 通过文件接口解析并引用 PDF。
- 请求失败时分步尝试其他发送方式。回复下方显示实际使用的方式和页码。
- 精简重复提示和重叠正文，保留对话历史、引用与公式排版要求。

### English

- **Page range** selects a chapter by physical PDF pages or printed page numbers without modifying the original.
- Fixed image requests for Qwen4-Max and enabled direct PDF input. DeepSeek uses the Files API for PDF parsing.
- Failed requests can retry with a different format. The reply shows which method and pages worked.
- Shorter instructions and deduplicated excerpts retain conversation history, citations and math formatting.

## 0.6.16 - 2026-12-04

### 简体中文

- 修复 DeepSeek PDF 请求中 `file_data only accepts images` 错误：先通过 Files API 上传完整 PDF，使用文字与图表解析，再通过 `file_id` 引用。
- 上传使用一小时自动过期；上传、解析状态可见；失败不自动重复解析，不静默替换成少量页面图片。
- 保持用户选择的 DeepSeek 模型，不再强制切换旧视觉模型。
- 保留已有会话与配置；其他模型提供方的原有发送格式不变。
- 更新中英文用户文档、自动更新清单，并新增更新维护说明。

### English

- Fixed DeepSeek's `file_data only accepts images` PDF error by uploading the complete PDF through the Files API with text-and-figure parsing, then referencing `file_id` in chat.
- Requested one-hour file expiry and exposed upload/parsing progress. Upload failures do not automatically retry paid parsing or silently substitute a small page-image sample.
- Retained the selected DeepSeek model instead of forcing a legacy vision model.
- Preserved conversations, settings, and the existing wire formats of other providers.
- Updated bilingual user guides and the update manifest; added an update and maintenance guide.

## 0.6.15 - 2026-10-27

### 简体中文

- 更新插件管理器和右下角固定入口的专属图片图标；悬停时仅轮廓发光，不显示矩形背景。
- Settings 展开时为绿色，收起时为灰色。
- 修复 Provider 切换；Model 菜单按当前提供方与 Endpoint 展示对应厂家的模型。
- 自动记忆各提供方的 Endpoint、密钥和模型配置。
- 为长对话加入每轮提问的快速导航。
- 改善历史会话中的 Markdown、表格和数学公式显示；公式仅在实际溢出时显示横向滑动控件。
- 更新中英文安装、配置和使用说明。

### English

- Added custom plugin-manager artwork and a fixed bottom-right image launcher with a contour-only hover glow.
- Settings is green while expanded and gray while collapsed.
- Fixed Provider switching and filtered Model choices by the selected provider and endpoint.
- Remembered provider-specific endpoints, keys, and models locally.
- Added question-by-question navigation for long conversations.
- Improved restored Markdown, table, and equation rendering, with equation controls only on actual overflow.
- Updated the Chinese and English installation, configuration, and usage guides.

This release includes the user-facing improvements since 0.6.4. Existing conversation history and API preferences are preserved when updating.

## 0.6.4 - 2026-10-25

- Expanded the Zotero compatibility ceiling to `99.0.*`, preventing future major-version bumps from disabling the plugin solely because of its version range.
- Retained Zotero 9.0 as the minimum supported version and verified installation on Zotero 10.0.6.
- Replaced the Zotero-major-specific package name with `ice-cream-0.6.4.xpi`.
- Corrected the development manifest to use the public GitHub homepage and update manifest.

## 0.6.3 - 2026-08-25

- Added permanent per-conversation deletion controls.
- Preserved the active conversation when deleting another history entry.
- Automatically loads the newest remaining conversation after deleting the active entry.
- Creates one empty conversation when no saved conversations remain.

See `README.md` for the complete feature and usage documentation.
