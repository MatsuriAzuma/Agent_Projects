<div align="center">

# 星屑幸存者

**Stardust Survivor**

*在被淹没之前，把自己变成一场风暴。*

[![在线试玩](https://img.shields.io/badge/%E2%96%B6_%E5%9C%A8%E7%BA%BF%E8%AF%95%E7%8E%A9-GitHub%20Pages-4FE3C1?style=for-the-badge)](https://MatsuriAzuma.github.io/Agent_Projects/stardust-survivor/)

<img src="https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white" alt="HTML5 Canvas" />
<img src="https://img.shields.io/badge/dependencies-0-brightgreen" alt="Zero Dependencies" />
<img src="https://img.shields.io/badge/build-none-blue" alt="No Build" />
<img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" />

</div>

---

## 这是什么

《星屑幸存者》是一款**单文件、零依赖**的星海生存射击游戏。整个游戏只有一个 `index.html`——8910 行代码、312 KB，双击就能玩，丢到任何静态托管上就能分享。

移动躲避，武器自动开火，捡经验升级，每次升级三选一。26 张强化卡可以堆出弹幕、近身绞杀、力场灼烧、召唤随从等完全不同的流派。

**集齐技能不是终点，而是战争的开始。** 集齐全部技能后，敌人会换装成正规军，接着是特种部队，最后是倾巢出动的狂潮——撑满 90 秒才算通关。

---

## 截图

<div align="center">

<img src="assets/screenshots/menu.png" width="49%" alt="主菜单" />
<img src="assets/screenshots/combat.png" width="49%" alt="95 秒实战" />

<img src="assets/screenshots/army.png" width="49%" alt="正规军阶段" />
<img src="assets/screenshots/onslaught.png" width="49%" alt="狂潮阶段" />

<img src="assets/screenshots/levelup.png" width="60%" alt="升级三选一" />

</div>

---

## 特性

| | |
|---|---|
| **26 张强化卡** | 弹幕、轨道刃、力场、陨蚀弹舱、星弧、坍缩核，外加 9 张随从强化 |
| **28 种敌人** | 低等兵 → 正规军 → 特种部队 → 黑火精英 → 噬星者 Boss，五个层级 |
| **三阶段终局** | 正规军（指挥链）→ 特种部队（协同）→ 狂潮（全类型混编，每秒掉血） |
| **20 种星象事件** | 最多同时叠加 5 个；狂潮阶段只出现对玩家不利的六个 |
| **最多 3 个随从** | 随阶段解锁，可暴击、减速、分裂弹、三只齐射 |
| **三档音效** | 舒缓 / 干脆 / 爆爽，爆爽是 150 BPM hardstyle + 金属打击泛音 |
| **实机演示** | 升级卡里是一个会跑逻辑的迷你战场：敌人有血条、会被击退、死亡重生 |
| **4 档难度 + 无尽** | 站撸必死；通关后可继承本局直接进入无尽 |
| **触屏支持** | 手机横屏可玩：左下角虚拟摇杆，升级卡直接点按 |
| **性能** | 600 敌人 + 96 只精英同屏，稳定 100 FPS 以上 |

---

## 怎么玩

| 操作 | 按键 |
|---|---|
| 移动（键盘） | `WASD` / `方向键` |
| 移动（手机） | 左下角虚拟摇杆，按住拖动 |
| 选择强化 | 鼠标点击卡片 |
| 调整速度 | 右下角 `1.0× – 3.0×` |
| 静音 | `M` |
| 重新开始 | `R` |
| 继续 / 确认 | `Enter` / `Space` |

**核心思路**：宝石不会自动飞过来，必须自己走过去捡——成长速度和走位风险是同一件事。

**手机**：请横屏，左半屏下方按住即出现摇杆，松手回中；竖屏会提示旋转。

---

## 运行

### 在线

打开 [GitHub Pages](https://MatsuriAzuma.github.io/Agent_Projects/stardust-survivor/) 直接玩。桌面用键盘，手机横屏用虚拟摇杆；推荐 Chrome / Edge / Safari 最新版。

### 本地

```bash
git clone https://github.com/MatsuriAzuma/Agent_Projects.git
cd Agent_Projects/stardust-survivor
```

直接双击 `index.html` 即可。或者起一个本地服务器：

```bash
python -m http.server 8080
# 打开 http://localhost:8080
```

无需安装依赖，无需构建。

---

## 技术

全部代码在一个 HTML 文件里，没有任何框架、图片或音频资源。

- **渲染**：Canvas 2D，全 Canvas UI（菜单、HUD、升级卡、结算面板都是手绘，无 DOM 覆盖层）
- **音频**：WebAudio 实时合成，音效与 BGM 全部由振荡器和噪声生成，零音频文件
- **实体管理**：对象池 + 空间网格，支撑 600 敌人同屏
- **阶段系统**：统一的 `phase` 状态驱动敌人换装、刷怪倍率、星象池与 UI 色调
- **难度设计**：包围惩罚、精锐穿甲、阶段缩短无敌帧，让"站着不动"成为真正的死因

---

## 测试

改动不是靠"感觉好了"验收的：

- **309 项**无头断言（Node 环境直接跑游戏逻辑）
- **30+** 个真实浏览器场景（含 95 秒自动游玩）
- **4 难度 × 2 种打法**的平衡测试（站撸必死、走位可通关）
- **600 敌人 + 96 精英**的性能压测

---

## 目录结构

```
stardust-survivor/
├── index.html              # 整个游戏
├── README.md
└── assets/
    └── screenshots/        # README 截图
```

> 这个仓库之后还会加入其他与 Agent 协作完成的项目，届时游戏会移入独立子目录。

---

## 许可

[MIT](LICENSE) © 2026 MatsuriAzuma

---

<div align="center">

如果这个项目让你觉得有意思，点个 ⭐ 就是最大的鼓励。

</div>
