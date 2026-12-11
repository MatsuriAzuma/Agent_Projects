<div align="center">

# 割不完 · Mowdown

**一刀一格，割光整片草地。**

单文件、零依赖的 Canvas 割草小游戏 · 支持同屏双人分屏

[![PLAY NOW](https://img.shields.io/badge/%E2%96%B6_PLAY_NOW-matsuriauzuma.github.io-2f9e3d?style=for-the-badge)](https://MatsuriAzuma.github.io/Agent_Projects/Mowdown/)

![HTML5](https://img.shields.io/badge/HTML5-Canvas%202D-e34c26?logo=html5&logoColor=white)
![Single file](https://img.shields.io/badge/single--file-index.html-brightgreen)
![No dependencies](https://img.shields.io/badge/dependencies-0-success)
![MIT](https://img.shields.io/badge/license-MIT-blue)

![游戏截图](assets/preview.png)

</div>

## 🎮 玩法

走进草地会自动割草，割草掉金币，金币在商店里换更宽、更快、更硬的刀。

- 🌱 **草会反扑** — 每秒最多 300 次蔓延，你割得多快它就长得多凶
- 🧱 **越密越硬** — 草越密越容易直接堆厚，血越厚颜色越红，颜色就是血量
- 🛡️ **保护壳** — 任意草都可能长壳，先破壳才能割到本体
- 👑 **草王** — 戴皇冠的单格草，血厚、掉免费升级
- ⛈️ **天气只变坏** — 雨和风叠加最高让蔓延 ×4，开局之后不会好转
- 💥 **熔金** — 烧掉 30% 存款，换一发全屏伤害，钱越多炸得越狠
- 👥 **同屏双人** — 靠近合并成一个镜头，拉开距离自动左右分屏

一局 3–30 分钟，地图大小随目标时长自动生成。

## 📷 截图

| 开始页 | 割草中 |
| :---: | :---: |
| ![开始页](assets/shot-start.png) | ![割草中](assets/shot-play.png) |

| 杂货铺 | 结算 |
| :---: | :---: |
| ![杂货铺](assets/shot-shop.png) | ![结算](assets/shot-result.png) |

## 🕹️ 操作

| | 移动 | 熔金 | 商店 |
|---|---|---|---|
| **P1** | `W` `A` `S` `D` | `Q` | `B` |
| **P2** | `↑` `↓` `←` `→` | `.` | `,` |

`Tab` 切换单人 / 双人 · `1`–`6` 选时长 · 商店内 `1`–`8` 购买 · `Esc` 继续 · `R` 重开

割草是自动的，站进草里就按节拍挥刀，移动时挥得更快。建议用桌面浏览器游玩。

## ⚙️ 技术实现

- **渲染**：Canvas 2D，按视口裁剪，只画屏幕内的格子
- **精灵**：草与道具预渲染到离屏画布，运行时只做 `drawImage`
- **染色**：草画成灰度剪影，用 `'color'` 混合上色，再用蒙版裁回形状
- **镜头**：双人合并时自动推拉，拉开后切成左右两块视口，带滞回防抖
- **音效**：`OscillatorNode` + 白噪声实时合成，零音频文件

画面全部用 Canvas 路径手绘，不含图片素材、emoji 或外部字体。

## 📄 许可证

[MIT](LICENSE) © 2026 MatsuriAzuma
