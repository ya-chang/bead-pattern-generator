<p align="center">
  <img src="favicon.svg" width="72" height="72" alt="拼豆图纸生成器图标">
</p>

<h1 align="center">拼豆图纸生成器</h1>

<p align="center">
  <b>纯前端</b> · 把任意图片一键转成 <b>Perler / Hama 拼豆像素图案</b><br>
  内置 MARD 221 色板 · 智能去背景 · 色号合并 · 导出 SVG / PNG / CSV
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License">
  <img src="https://img.shields.io/badge/stack-HTML%2FCanvas%2FJS-orange.svg" alt="Stack">
  <img src="https://img.shields.io/badge/dependencies-0-brightgreen.svg" alt="Zero dependencies">
  <img src="https://img.shields.io/badge/theme-light%20%2F%20dark-9cf.svg" alt="Theme">
  <a href="https://ya-chang.github.io/bead-pattern-generator/"><img src="https://img.shields.io/badge/在线演示-Live%20Demo-E11D74.svg" alt="Live demo"></a>
</p>

<p align="center">
  <a href="https://ya-chang.github.io/bead-pattern-generator/">
    <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><path d="M3 8a5 5 0 0 1 9-3l1 1M13 8a5 5 0 0 1-9 3l-1-1" fill="none" stroke="#0A84FF" stroke-width="1.4" stroke-linecap="round"/><circle cx="13" cy="4" r="1.3" fill="#E11D74"/><circle cx="3" cy="12" r="1.3" fill="#E11D74"/></svg>
    <b>在线演示 / Live demo</b>：https://ya-chang.github.io/bead-pattern-generator/
  </a>
</p>

---

## 是什么

拼豆图纸生成器（Bead Pattern Generator）是一个**零依赖、纯前端**的工具：把一张图片转换成拼豆（Perler Bead / Hama Bead / 熔珠）的像素图纸。
所有计算都在浏览器本地完成，图片不会上传到任何服务器。

- 在线体验：克隆后直接用浏览器打开 `index.html` 即可，无需构建、无需后端。
- 关键词：拼豆 · Perler · Hama · 像素图 · 图纸生成器 · bead pattern · pixel art · image to pixel · MARD 221 · 去背景 · SVG 导出

## 功能特性

<p>
  <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><rect width="16" height="16" rx="4" fill="#E11D74"/></svg>
  <b>智能降采样</b>：均值 / 主色 / 智能（边缘保主色）/ 像素图四种模式，按图选材。
</p>

<p>
  <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><rect width="16" height="16" rx="4" fill="#0A84FF"/></svg>
  <b>感知级配色</b>：以 CIEDE2000 色差在 MARD 221 色板里就近取色，还原更准。
</p>

<p>
  <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><rect width="16" height="16" rx="4" fill="#E11D74"/></svg>
  <b>自动去背景</b>：角落采样 + 洪水填充 + Sobel 边缘保护，去掉纯色底。
</p>

<p>
  <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><rect width="16" height="16" rx="4" fill="#0A84FF"/></svg>
  <b>色号合并</b>：相似度合并 / K-Means 聚类 / 去杂点，减少用豆种类。
</p>

<p>
  <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><rect width="16" height="16" rx="4" fill="#E11D74"/></svg>
  <b>画布编辑</b>：画笔 / 橡皮 / 吸管 / 填充，5 秒撤销，逐格微调。
</p>

<p>
  <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><rect width="16" height="16" rx="4" fill="#0A84FF"/></svg>
  <b>三种导出</b>：图纸 PNG、像素图 PNG、矢量 SVG，以及色号清单 CSV。
</p>

<p>
  <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><rect width="16" height="16" rx="4" fill="#E11D74"/></svg>
  <b>高列数不崩</b>：水平格数可拉到 600 列仍清晰渲染、清晰导出。
</p>

<p>
  <svg width="16" height="16" viewBox="0 0 16 16" style="vertical-align:-2px"><rect width="16" height="16" rx="4" fill="#0A84FF"/></svg>
  <b>明暗双主题</b>：白底 + 粉红/蓝强调，跟随系统并可手动切换。
</p>

## 使用说明

1. 打开 `index.html`（双击即可，或拖入浏览器）。
2. 点击「选择图片」或把图片拖进画布区。
3. 调节**水平格数**（16–600）、降采样模式、色差算法、是否去背景。
4. 点「生成图纸」。需要更干净的结果就「应用合并 / 去除杂色」。
5. 右上角按钮可切换**深色模式**。
6. 导出：图纸 PNG / 像素图 PNG / SVG / 清单 CSV。

> 卡通、Logo、色块分明的图效果最好；格数越高用豆越多（100 列约 1 万颗，600 列约 36 万颗）。

## 技术栈

- 纯 **HTML + CSS + 原生 JavaScript**，单文件 `index.html`，**零依赖、零构建**。
- 渲染：`Canvas`（`createImageData` 离屏位图 + 最近邻放大），高列数下不挤压、不截断。
- 颜色科学：sRGB → Lab → **CIEDE2000（ΔE00）** 感知色差；5-bit 缓存加速取色。
- 设计语言：8pt 栅格、玻璃拟态、`cubic-bezier(.25,.1,.25,1)` 弹簧缓动、系统字体栈（`-apple-system` / `PingFang SC`）。

## 目录结构

```text
perler/
├── index.html     # 应用本体（单文件，零依赖）
├── favicon.svg    # 项目图标（SVG）
├── LICENSE        # MIT
└── README.md      # 本文件
```

## 许可证

[MIT](LICENSE) —— 可自由用于个人与商业项目。
