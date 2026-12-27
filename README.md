<div align="center">

<img src="./assets/matchday.png" width="100%" alt="mosikedeye · Football · Software · Visualization — From campus pitches to the South Stand.">

**用代码把对足球的热爱，做成真正能用的产品。**

[![南看台 Android](https://img.shields.io/badge/FEATURED-SOUTH%201900-B91C2C?style=for-the-badge)](https://github.com/mosikedeye/south1900-android)
[![红色主场 Web](https://img.shields.io/badge/WEB-BAYERN%20FAN%20HUB-334155?style=for-the-badge)](https://github.com/mosikedeye/bayern-red-home)

</div>

## 01 / 南看台 · SOUTH 1900

**我正在打磨「南看台」，一款为拜仁球迷打造的 Android 应用。**

赛前，选一场想看的比赛，设好开赛提醒。赛后，打开球员雷达图，看看同位置的两名球员在射门、助攻和跑动距离上有什么不同。

| 比赛中心 | 球员与数据 | 我的看台 |
| :---: | :---: | :---: |
| ![赛程与赛果，可切换北京和德国时间](./assets/fixtures.png) | ![凯恩与奥利塞的同位置技术雷达图](./assets/comparison.png) | ![关注比赛、收藏球员和设置通知](./assets/stand.png) |
| 赛程、积分榜、赛后复盘 | 球员档案、数据对比、历史阵容 | 比赛提醒、球员收藏、球迷素材 |

<p align="center"><sub>南看台 v3.3.1 · 移动端前端预览，使用应用内置数据</sub></p>

### 技术实现

用 Java 和 Android WebView 连接网页与手机系统。前端负责展示赛程、阵容和数据，原生端负责本地比赛提醒与增量内容更新。

- **离线浏览**　没有网络时，也能查看已缓存的内容。
- **阵容信息**　区分官方消息与赛前预测，方便核对球员状态。
- **内容更新**　先验证更新包签名，再加载新内容。

[南看台 · Android 源码备份 →](https://github.com/mosikedeye/south1900-android)　·　[红色主场 · 配套网站源码 →](https://github.com/mosikedeye/bayern-red-home)

> 南看台是独立球迷项目，与 FC Bayern 官方无隶属关系。项目仍在迭代。Android 仓库仅保存从 v3.3.1 安装包恢复的源码，未包含完整的原始工程，尚未验证能否重新编译。

## 02 / 其他项目 · Experiments

| 项目 | 简介 | 进度 |
| :--- | :--- | :--- |
| [Stadium Atlas](https://github.com/mosikedeye/stadium-atlas) | 在交互式世界地图上探索 33 座传奇球场 | 可浏览原型 |
| [振兴杯球场巡礼](https://github.com/mosikedeye/whu-football-viz) | 武汉大学校园足球与 3D 球场 · [在线体验 ↗](https://mosikedeye.github.io/whu-football-viz/) | 早期实验，尚未完成 |
| [3D 球场实验](https://github.com/mosikedeye/-3d) | 探索如何搭建球场的 3D 场景 | 实验阶段 |

<details>
<summary>展开查看 Stadium Atlas · 世界球场地图</summary>

[![Stadium Atlas 项目预览](https://raw.githubusercontent.com/mosikedeye/stadium-atlas/main/shots/desktop.png)](https://github.com/mosikedeye/stadium-atlas)

</details>

## 03 / 技术与方向

`JavaScript`　`HTML`　`CSS`　`Java`　`Android`　`地图与 3D 可视化`

我关心球迷打开应用时最先想知道的事。下一场几点踢？两名球员的特点差在哪？球场在城市的什么位置？这些问题决定了我怎么选数据、画图表和设计界面。
