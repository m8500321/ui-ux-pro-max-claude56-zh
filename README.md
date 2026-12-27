# UI UX Pro Max · Claude Opus 5.6 / Sonnet 5.6 中文前端与视觉设计增强版

> 基于 17.3 万★ MIT 爆款开源设计技能库 [`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)（内置 **80 种可检索 UI 风格、194 条设计推理规则、完整字体配色与组件体系**），保留全部上游源码、脚本与 MIT 许可，专门针对 **2026 年 12 月发布的 Claude Opus 5.6 / Sonnet 5.6 空间视觉与前端生成升级** 提供中文导览、5.6 提示词配方与 **[在线交互式前端风格与 Prompt 生成器](https://m8500321.github.io/ui-ux-pro-max-claude56-zh/)**。

[![CI](https://github.com/m8500321/ui-ux-pro-max-claude56-zh/actions/workflows/ci.yml/badge.svg)](https://github.com/m8500321/ui-ux-pro-max-claude56-zh/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![在线风格生成器](https://img.shields.io/badge/在线生成器-GitHub_Pages-38bdf8.svg)](https://m8500321.github.io/ui-ux-pro-max-claude56-zh/)
[![Claude Opus 5.6](https://img.shields.io/badge/Claude_Opus_5.6-Visual_&_3D_Ready-a855f7.svg)](https://m8500321.github.io/ui-ux-pro-max-claude56-zh/)

**简体中文** · [English Upstream README](README.en.md) · [在线前端风格与 5.6 Prompt 生成器](https://m8500321.github.io/ui-ux-pro-max-claude56-zh/)

---

## 为什么把 UI UX Pro Max 与 Claude Opus 5.6 / Sonnet 5.6 搭配？

2026 年 12 月 21 日发布的 **Claude Opus 5.6** 将空间推理、前端视觉排版与 3D 交互作为核心升级，但裸写“帮我做一个好看的页面”仍容易掉进千篇一律的紫色渐变模板。接入本仓库的 194 条设计规则与 80 套风格词典后，Claude 5.6 会在动代码前先锁定**色板、字距层次、留白节奏、微交互与反 AI 味约束**，一次产出生产级界面。

## 快速安装（Claude Code `2.1.358+` / Cursor / Windsurf / Antigravity）

```bash
# 方式一：通过 CLI 快速初始化到当前项目
npx ui-ux-pro-max-cli init

# 方式二：克隆本中文 5.6 适配仓直接作为 Claude Code 插件加载（免 SSH Key）
git clone https://github.com/m8500321/ui-ux-pro-max-claude56-zh.git
claude --plugin-dir ./ui-ux-pro-max-claude56-zh
```

## 5 套高频 Claude Opus 5.6 前端 / 视觉设计配方

> 点击打开 **[在线交互式前端风格生成器](https://m8500321.github.io/ui-ux-pro-max-claude56-zh/)**，选择行业与技术栈（Next.js / React / Tailwind / 纯 HTML / Three.js 3D），一键复制可直接投喂 Claude Opus 5.6 的完整指令。

| 产品类型 | 推荐风格方向 | 推荐 5.6 模型与 Effort | 关键避坑点 |
| --- | --- | --- | --- |
| **AI / 开发者工具站** | 深海工程终端风 / Bento Grid | `claude-opus-5-6` (`medium`) | 固定单会话 effort 保住 512-token 95% 缓存 |
| **金融 / SaaS 数据看板** | Swiss Precision 瑞士网格 + 暖纸浅色 | `claude-sonnet-5-6` (`medium`) | 等宽数字对齐（`tabular-nums`） |
| **独立产品落地页 / 官网** | 编辑杂志风（Editorial）+ 真实交互 Demo | `claude-opus-5-6` (`high`) | 禁用俗套紫色渐变与空洞图标卡片 |
| **3D 产品展示 / 交互原型** | WebGL / SVG 空间动效 + Claude 3D Builds | `claude-opus-5-6` (`high`) | 明确帧率、相机视角与移动端降级 |
| **移动端微工具 / 小程序** | 极简高对比触控优先（44px 触控靶） | `claude-sonnet-5-6` (`low`) | 首屏 1 秒直达核心交互，零弹窗干扰 |

## Claude 5.6 设计与省钱实测参考

- **Claude Opus 5.6 / Sonnet 5.6 前端与视觉能力实测**：[Opus 5.6 & Sonnet 5.6 全面深度指南](https://cchello.com/docs/claude-opus-5-6-sonnet-5-6?utm_source=github&utm_medium=oss&utm_campaign=uiux_promax_zh&utm_content=readme_56_guide)
- **官方验签原版 Claude Desktop `20.3155.1` + `Code 2.1.358` 5 折按量体验**：[2026 Claude 定价对比与免费体验入口](https://cchello.com/docs/claude-api-pricing-2026?utm_source=github&utm_medium=oss&utm_campaign=uiux_promax_zh&utm_content=readme_pricing)（前端改稿多轮迭代时，原生 512-token 缓存读低至 5% 成本，支付宝按量不绑海外卡）
- **同系列开源工具**：[`claude-5-6-toolkit`](https://github.com/m8500321/claude-5-6-toolkit)（5.6 状态栏、自动迁移与安全网） · [`agent-skills-zh`](https://github.com/m8500321/agent-skills-zh)（Addy Osmani 26 套工程 Skill 中文版）

## 上游致谢与协议

本项目基于 [`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)（`Copyright (c) 2024 Next Level Builder`，MIT License）适配整理，完整保留上游目录、脚本与 [MIT 协议](LICENSE)。
