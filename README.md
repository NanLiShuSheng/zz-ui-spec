# zz-ui-spec

一个用于把 Pixso / Figma UI 交付数据、截图和设计标注转换为页面代码的 Agent Skill。它重点处理设计尺寸提取、rem 换算、宿主 UI 边界、组件复用和移动端兼容样式。

## 适用场景

- 把 Pixso / Figma 设计稿或导出数据转换为项目页面代码。
- 需要按 `style.fontSize`、`lineHeight`、颜色和边界还原设计值。
- 移动 H5 页面嵌入原生 App 或 WebView，需要区分宿主导航与 H5 业务 UI。
- 需要在 Codex、Claude Code 等 Agent 中统一 UI 还原和尺寸换算规范。

## 核心约束

- 先确认设计稿来源、画板尺寸、目标页面、运行宿主和 rem 基准。
- 写页面前先建立“宿主提供 / H5 提供”清单，避免重复实现原生状态栏、导航标题和返回按钮。
- 字号、行高、颜色和间距以设计节点数据为准，不根据截图目测。
- 优先复用项目已有组件、全局样式和工具类，不重复新增同类工具类。
- 非工程化项目需要手写必要的 `-webkit-` 兼容前缀。

## CC Switch 安装

在 CC Switch 的 Skill 仓库管理中添加：

| 字段 | 值 |
| --- | --- |
| Owner | `NanLiShuSheng` |
| Repository | `zz-ui-spec` |
| Branch | `main` |
| Subdirectory | `skills` |

添加仓库后，在仓库技能列表中选择 `zz-ui-spec` 安装，并启用需要同步的客户端。

## Skills CLI 安装

```bash
npx skills add NanLiShuSheng/zz-ui-spec
```

安装前可以先查看仓库中的技能：

```bash
npx skills add NanLiShuSheng/zz-ui-spec --list
```

## 仓库结构

```text
zz-ui-spec/
├── README.md
├── skills.sh.json
└── skills/
    └── zz-ui-spec/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

`skills` 目录允许仓库后续继续增加其他技能，同时保持每个技能独立、可单独安装。

## 搜索收录

CC Switch 的在线 Skill 搜索使用 `skills.sh` 索引。新 GitHub 仓库不会仅凭创建仓库就自动进入公开搜索；发布后需要被 skills.sh 抓取或产生有效的安装记录。若暂时搜索不到，可以直接通过上面的仓库参数安装，或使用 `npx skills add` 完成首次安装。

技能页面：

```text
https://skills.sh/nanlishusheng/zz-ui-spec
```
