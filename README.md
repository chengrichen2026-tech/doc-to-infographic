# doc-to-infographic

`doc-to-infographic` 是一个独立 Codex Skill，用于把文档、报告、SOP、研究笔记、会议摘要和教程转换成可编辑的 HTML 信息图与高分辨率 JPG。

它默认提供现代编辑纸张风格，并保留真实 DOM 文字、实时编辑、平移缩放、本地自动保存、另存 HTML 和自定义尺寸 JPG 导出。

## 安装到 Codex

克隆仓库：

```bash
git clone https://github.com/chengrichen2026-tech/doc-to-infographic.git
cd doc-to-infographic
```

macOS / Linux：

```bash
mkdir -p ~/.codex/skills/doc-to-infographic
cp -R skill/. ~/.codex/skills/doc-to-infographic/
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills\doc-to-infographic" | Out-Null
Copy-Item -Recurse -Force "skill\*" "$env:USERPROFILE\.codex\skills\doc-to-infographic\"
```

安装后新建 Codex 任务，并使用 `$doc-to-infographic`。

## 运行要求

- Python 3：模板构建、静态 PNG 渲染和文字清单校验。
- Chrome 或 Chromium：本地 HTML 渲染。
- Node.js 与 Playwright：交互式编辑、保存 HTML 和 JPG 导出的完整浏览器 QA。

Skill 会优先使用本地模板和 `skill/assets/editorial-template/vendor/html2canvas.min.js`，生成产物无需外部网络依赖。

## 快速验证

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py skill
node --test tests/package.test.mjs
```

`tests/package.test.mjs` 会检查完整文件拓扑、相对资源、第三方许可头，并用中性 outline 生成 HTML 包和验证所需文字。

## 目录

- `skill/SKILL.md`：Codex 工作流与交付门禁。
- `skill/scripts/`：构建、渲染、文字校验和浏览器 QA。
- `skill/references/`：内容契约、视觉系统和交互导出参考。
- `skill/assets/editorial-template/`：中性模板、outline 和离线 vendor。
- `skill/agents/openai.yaml`：Skill 列表中的 UI 元数据。

## 许可状态

本仓库尚未获得发布者对 Skill 主体许可证的明确选择，因此当前不包含项目级 `LICENSE`。公开可见不等于授予复制、修改或再分发许可；待发布者选择许可证后再补充。

内置 html2canvas 1.4.1 使用 MIT License，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
