# 许公子的工具包 · 做这个 App 的复盘

12 章 macOS 风格故事站点。从痛点起源到方法论，记录我用 Claude Code,3 天从 0 做到学员能装的 macOS App 的全过程。

## 给谁看

- **学员**：看故事会觉得「这是为我用心做的」
- **CC（Claude Code）用户**：每章带「🎓 CC 用户可借鉴」灰色 box，可抽出方法论套到自己项目

## 本地预览

```bash
npm install
npm run dev
# 打开 http://localhost:4321
```

## 部署

部署到 Vercel：见 [DEPLOY.md](./DEPLOY.md)

## 章节

```
00 欢迎页
01 痛点起源 · 一个发不出去的 Raycast 命令
02 为什么是 Tauri
03 MVP · 第一天跑通灵感提取
04 复用 · 80% 不是写新代码
05 第一次崩 · 抖音 cookie 战争
06 第二次崩 · 繁体字 + 全角括号
07 WebView 登录 · 抓整个号
08 评论抓取的连环坑
09 学员侧 · venv-py311 一键装
10 品牌化 · 水印 + 主题
11 方法论 · 给 CC 用户
```

## 技术栈

- Astro 6.3.1（静态站点生成）
- 纯 CSS（macOS 风格 + 响应式）
- 0 JS 依赖（构建后 HTML/CSS）
- 部署体积约 200KB
