# 🗳️ 生财 6 月 Codex 沙龙投票 · Codex Salon Vote

<p align="center">
  <img src="https://img.shields.io/badge/Stack-HTML%20%2B%20CSS%20%2B%20JS-38bdf8.svg" alt="Stack">
  <img src="https://img.shields.io/badge/Deploy-Static%20%2F%20Zero--backend-22c55e.svg" alt="Deploy">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">
  <img src="https://img.shields.io/github/last-commit/hope0719/codex-salon-vote" alt="Last Commit">
</p>

一个**纯前端、零后端**的现场投票页面，专为线下沙龙 / 活动投票场景设计。打开即投，每人一票，实时查看结果柱状图。

A **pure front-end, zero-backend** live voting page designed for offline salons / events. Open and vote instantly, one vote per person, with a real-time bar-chart result view.

---

## ✨ 功能特性 · Features

- 🗳️ **单选投票**：6 个候选项目，点击即选，提交即计票
- 🔒 **防重复投票**：基于 `localStorage` 记录投票状态，同一浏览器每人仅能投一票
- 📊 **结果可视化**：投票后展示动态柱状图，按票数排序并换算百分比
- 📱 **移动端友好**：响应式卡片布局，手机扫码即可投
- 📦 **零依赖**：单文件 HTML，无需任何构建工具或服务器

---

## 🚀 快速开始 · Quick Start

直接双击 `index.html` 即可运行，或启动本地静态服务器：

```bash
python3 -m http.server 8080
# 访问 http://localhost:8080
```

适合用二维码生成工具把部署后的地址转成二维码，活动现场扫码投票。

---

## 📌 注意事项 · Notes

> ⚠️ 本投票页使用浏览器 `localStorage` 存储票数，**票数仅保存在投票者各自浏览器本地**，并非汇总到统一服务器。因此它适合「现场展示 / demo / 教学」场景，每位观众看到的是自己浏览器内的累计结果。
>
> 若需要**真实跨设备汇总票数**，需接入后端（如 Supabase / 云函数 / 自建 API）。本仓库定位为轻量前端原型，欢迎基于此扩展。

⚠️ Votes are stored in each visitor's `localStorage` — they are **not aggregated to a central server**. This makes the page perfect for live demos / teaching, but not for authoritative cross-device tallies. To collect real aggregated votes, wire it to a backend (Supabase, cloud function, or your own API).

---

## 🛠 自定义 · Customization

打开 `index.html`，修改以下部分即可适配你的活动：

- 投票标题 / 副标题：`<h1>` 与 `.subtitle`
- 候选项：`<div class="option" data-value="选项N">` 的 `data-value` 与显示文字
- 选项数量：同步修改 JS 中 `for (let i = 1; i <= 6; i++)` 的循环上限

---

## 📄 许可证 · License

[MIT](LICENSE) © hope0719
