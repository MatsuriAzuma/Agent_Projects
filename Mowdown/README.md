<div align="center">

# 割不完 · Mowdown

**一刀一格，割光整片草地。**

单文件、零依赖的 Canvas 割草解压游戏，支持同屏双人分屏。

[![Play now](https://img.shields.io/badge/%E2%96%B6_Play_Now-matsuriauzuma.github.io-2f9e3d?style=for-the-badge)](https://matsuriauzuma.github.io/vibe-scythe/)

![HTML5](https://img.shields.io/badge/HTML5-Canvas%202D-e34c26?logo=html5&logoColor=white)
![Single file](https://img.shields.io/badge/single--file-index.html-brightgreen)
![No deps](https://img.shields.io/badge/dependencies-0-success)
![Local co-op](https://img.shields.io/badge/local%20co--op-split%20screen-3f8ee0)
![MIT](https://img.shields.io/badge/license-MIT-blue)

![游戏截图](preview.png)

</div>

---

## 在线试玩

**https://matsuriauzuma.github.io/vibe-scythe/**

不想看网页也行：把仓库里的 `index.html` 下载下来，双击就能玩，不需要联网、不需要服务器。

---

## 这是什么

一个「割草 → 赚钱 → 变强 → 割更多草」的正循环小游戏。

名字叫「割不完」，是因为草总会长回来 —— 你清掉一片，它从边上又冒出来；
你砍穿一坨硬草，它下次长得更厚。**Mowdown** 是 mow（割）和 showdown（对决）的合体。

你是个拿镰刀的小农夫，站在一片会自己生长的草地上。走过的地方草被割掉，割草掉金币，
金币在杂货铺里换成更宽的刀、更快的刀、更硬的刀。而草地不会认输：它会蔓延、会堆厚、
会长出要砍好几下的顽固杂草、会长出一层保护壳、还会冒出戴皇冠的「草王」。

目标只有一个：**在草把自己淹没之前，把整块田割到一格不剩。**

一局 3 到 30 分钟，地图随局时长变大，适合随手开一局。

---

## 玩法亮点

| | |
|---|---|
| **草会反扑** | 每秒最多 300 次蔓延动作。你割得多快，它就长得多凶；清到只剩最后几格时它会停下来，不至于卡死 |
| **越密越硬** | 一片区域里草越密，新草越容易直接「堆厚」而不是占地盘；血厚到一定程度会变色，颜色就是血量 |
| **保护壳** | 任意草都有机会长壳，先破壳才能割草，壳还能套娃 |
| **草王** | 戴皇冠的单格草，血厚、掉免费升级，而且喜欢长在别的草王旁边 |
| **天气只变坏** | 雨和风各自 0~100，线性放大草的蔓延速度，两者叠加最高 ×4；天气一旦开始就不会好转 |
| **生长潮** | 每 15 秒来一次，5 秒内蔓延 ×2.5 |
| **商店 + 无底洞** | 8 件有限升级 + 3 件永不售罄的无限强化，价格指数上涨 |
| **熔金** | 把存款当炸弹：烧掉 30% 金币，炸出一发全屏伤害，钱越多炸得越狠 |
| **同屏双人** | 两人各一把刀，靠近时合并成一个镜头，拉开距离自动左右分屏 |
| **全手绘** | 所有美术都是 Canvas 路径现画的，没有 emoji、没有图片素材、没有外部字体 |
| **程序化音效** | 割草、连击、买货、熔金、雷声全部用 Web Audio 振荡器合成，零音频文件 |

---

## 操作

| | 移动 | 熔金 | 商店 |
|---|---|---|---|
| **P1** | `W` `A` `S` `D` | `Q` | `B` |
| **P2** | `↑` `↓` `←` `→` | `.` | `,` |

- 开始页按 `Tab` 或点击切换单人 / 双人
- 开始页按 `1`~`6` 直接选时长
- 商店里按 `1`~`8` 买对应商品，`Esc` 继续
- `R` 重开一局

> 割草是自动的：站进草里就会按节拍挥刀，移动时挥得更快。

> 键盘操作，建议在桌面浏览器里玩；手机上没有虚拟摇杆。

---

## 本地运行

不需要构建，两种方式：

```bash
# 方式一：直接双击 index.html

# 方式二：起个静态服务（避免个别浏览器的本地文件限制）
python -m http.server 8000
# 然后打开 http://localhost:8000
```

---

## 技术实现

全部代码在一个 `index.html` 里，约 150 KB，没有构建步骤、没有第三方库。

- **渲染**：Canvas 2D。场景按视口裁剪，只画屏幕内的格子；草和道具全部预渲染到离屏
  画布，运行时只做 `drawImage`，避免每帧上千次路径绘制。
- **血量染色**：草画成上亮下暗的灰度剪影，再用 `globalCompositeOperation = 'color'`
  把色相/饱和度刷上去，最后用 `destination-in` 按蒙版裁回形状 —— 同一套贴图能出 8 档颜色。
- **随机性**：每个格子用 32 位哈希（`Math.imul` 实现，避免浮点溢出）一次拆出
  形态、镜像、偏移、缩放四个独立随机数，看起来毫无规律，但每帧只算一次。
- **生长预算**：蔓延额度分三份（扩张 / 堆厚 / 长壳），扩张另有每秒硬上限 ——
  否则后期草速上千，玩家再强也清不完。
- **双人镜头**：合并时按两人包围盒自动推拉；距离超过阈值切成左右两块视口，
  各自一套相机；回到阈值内再合起来，中间带滞回防止抖。
- **音效**：`OscillatorNode` + 白噪声 + 滤波器，按事件实时合成，带并发限流。

---

## 项目结构

```
vibe-scythe/
├── index.html    # 游戏全部内容（HTML + CSS + JS）
├── preview.png   # 截图
├── README.md
└── LICENSE
```

---

## 部署到 GitHub Pages

1. 新建仓库，把 `index.html`、`preview.png`、`README.md` 放在**仓库根目录**
   （Pages 只认根目录或 `/docs` 下的 `index.html`）
2. 仓库 **Settings → Pages**
3. **Source** 选 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存
4. 等一两分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`

> README 顶部的试玩链接默认写的是 `matsuriauzuma.github.io/vibe-scythe/`，
> 仓库名不一样的话记得改成实际地址。

---

## 想改手感？

参数都集中在 `index.html` 顶部的 `CONFIG` 里：

| 位置 | 管什么 |
|---|---|
| `CONFIG.growth` | 蔓延速度、堆厚概率、壳的比例、生长潮间隔、扩张上限 |
| `CONFIG.sink` | 熔金的扣费比例、伤害换算、冷却 |
| `CONFIG.camera` | 镜头阻尼、推拉范围、分屏/合并距离 |
| `CONFIG.balance` | 地图面积随时长的缩放 |
| `SHOP` / `SHOP_ENDLESS` | 商品价格、成长率、上限 |

---

## English

**Mowdown** (割不完) is a single-file, zero-dependency canvas game about mowing an endless
lawn that grows back faster than you can cut it. Cut grass → earn coins → buy a wider,
faster, sharper scythe → cut more grass. Grass thickens, grows shells, spawns crowned
"grass kings"; weather only gets worse.

Local co-op is supported on one keyboard, with a camera that merges when players are
close and splits the screen when they drift apart. All art is drawn with canvas paths
(no emoji, no image assets); all sound is synthesized with Web Audio.

Open `index.html` and play.

---

## License

MIT © 2026 [MatsuriAzuma](https://github.com/MatsuriAzuma)
