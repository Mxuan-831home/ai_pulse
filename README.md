# 🫀 AI News Pulse

> AI 行业脉搏 — 多平台深度调研 → 杂志级可视化网页 → 一键部署上线

自动化的 AI 行业新闻聚合与可视化工具。跨平台采集最新动态，生成精美单页 HTML，部署到 Vercel 公开访问，并自动产出模块级截图用于宣传。

---

## ✨ 特性

- **多平台调研**：Exa / Reddit / YouTube / Jina Reader / RSS / 小红书 / 微博等 16+ 渠道
- **杂志级可视化**：Feature Cards · Timeline · Heatmap · Animated Stats · Investment Insights
- **一键部署**：Vercel CLI 部署，秒级上线
- **自动截图**：全页截图 + PIL 像素级裁剪，产出各模块独立宣传图
- **定时执行**：支持 Cron 定时任务，每日自动更新

## 🔄 四阶段工作流

```
Phase 1: Research  →  Phase 2: Visualize  →  Phase 3: Deploy  →  Phase 4: Screenshots
   多平台调研         生成 HTML 页面          Vercel 部署           模块截图产出
```

### Phase 1 — 多平台调研
- 通过 Exa 语义搜索（支持中文查询）
- Reddit / YouTube / Jina Reader / RSS 等辅助渠道
- 48-72h 新鲜度过滤，去重+验证事件日期
- 按发布/争议/区域/指标/时间线分类整理

### Phase 2 — 生成可视化网页
- 基于 `assets/template/index.html` 模板
- 模块：Hero · Featured Cards · Timeline · Heatmap · Stats · Investment Insights
- 4列表格结构（平台 | 核心动态 | 热度 | 趋势）
- 响应式设计，深色主题

### Phase 3 — Vercel 部署
- `npx vercel --token <TOKEN> --yes`
- 支持真实版 + 脱敏版双部署

### Phase 4 — 模块截图
- 全页截图 + Python PIL 像素级裁剪
- 6 张独立模块图：Hero / Cards / Timeline / Heatmap / Stats / Invest
- 自动质量检查：无模块渗入、无多余空白、内容完整

## 📁 项目结构

```
ai-news-pulse/
├── SKILL.md                    # 技能定义（完整工作流 + 规范 + 故障排查）
├── ai-news-pulse.skill         # 技能打包文件
├── assets/
│   └── template/
│       └── index.html          # 网页模板（杂志级单文件 HTML）
└── references/
    └── workflow.md             # 详细工作流参考文档
```

## 🚀 快速开始

1. 确保 Agent-Reach + mcporter + Exa 已安装
2. 运行 `agent-reach doctor` 检查可用渠道
3. 触发关键词：`AI新闻` / `AI news` / `AI脉搏` / `生成新闻网页`

## 🔗 相关项目

- [NLPGM/DOP](https://github.com/NLPGM/DOP) — Dynamic Open-book Prompt for Conversational Recommender System (EMNLP 2023)
- [NLPGM/CATUS](https://github.com/NLPGM/CATUS) — Pre-Training Across Different Cities for Next POI Recommendation (TWeb 2023)
- [NLPGM/IDS4NR](https://github.com/NLPGM/IDS4NR) — Intent Disentanglement and Feature Self-supervision for Novel Recommendation (TKDE 2022)

## 📄 License

MIT
