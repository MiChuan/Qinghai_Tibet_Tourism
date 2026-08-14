# 青藏新疆大环线 · 旅行助手

[![HTML](https://img.shields.io/badge/HTML-5-E34F26.svg)](https://developer.mozilla.org/zh-CN/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6.svg)](https://developer.mozilla.org/zh-CN/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-yellow.svg)](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.4.8-ff6384.svg)](https://www.chartjs.org/)
[![GitHub Pages](https://img.shields.io/badge/Hosting-GitHub%20Pages-222222.svg)](https://pages.github.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/MiChuan/Qinghai_Tibet_Tourism?style=social)](https://github.com/MiChuan/Qinghai_Tibet_Tourism/stargazers)

本项目基于 MIT License 开源发布，欢迎在遵守许可证条款的前提下自由使用、修改与再发布。

## 目录导航

- [项目简介](#introduction)
- [项目亮点](#highlights)
- [功能模块](#features)
- [技术架构](#architecture)
- [项目结构](#structure)
- [环境要求](#requirements)
- [本地预览](#quick-start)
- [部署到 GitHub Pages](#deploy)
- [数据维护](#data-maintenance)
- [路线概览](#route-overview)
- [常见问题](#faq)
- [开源声明与版权归属](#open-source-statement--copyright)
- [其他说明](#notes)

<a id="introduction"></a>
## 项目简介

本项目是一个面向「青藏新疆 15 天大环线」的旅行助手网站，以纯静态页面提供行前规划与途中查询所需的核心工具。网站托管于 GitHub Pages，无需后端服务与数据库，打开即用。

项目共包含 **路书**、**物资准备清单**、**西域食志**、**特产文创**、**沿途天气** 与 **海拔变化** 六个功能模块，覆盖行程规划、装备准备、沿途攻略、天气预判与高原风险评估等完整旅行场景。

**在线访问**：https://michuan.github.io/Qinghai_Tibet_Tourism/

<a id="highlights"></a>
## 项目亮点

- **纯静态部署**：零构建步骤、零后端依赖，可直接托管于 GitHub Pages，也可本地一键启动。
- **数据驱动**：行程、清单、天气坐标与海拔数据均以 JSON 集中管理，页面与数据解耦，便于维护。
- **实用工具化**：物资清单支持本地持久化、进度统计与打印；海拔图支持风险分级与点位联动高亮。
- **免费数据源**：沿途天气接入 Open-Meteo 开放接口，无需申请 API Key。
- **响应式设计**：适配桌面与移动端，支持打印输出，适合行程中随时查阅。

<a id="features"></a>
## 功能模块

### 1. 路书

- 15 天全程时间线概览
- 逐日详情：途经站点、当日说明、注意事项
- 外部参考：[圆周旅迹](https://www.pitravel.cn/plan/journey/4T2a3SawM-qVKh61gNO6ShmjabsRb0mm) · [高德地图路书](https://ditu.amap.com/roadbook/6a31d8397fb5715815718c6c)
- 支持 `#dayN` 锚点直达某一天

### 2. 物资准备清单

- 7 大类 64 项装备 Todo 清单（证件、衣物、高原防护、药品、电子设备、日用洗漱、食物补给）
- 勾选进度条与统计（总数 / 已准备 / 完成度 / 核心物品）
- 勾选状态保存在浏览器 `localStorage`，刷新不丢失
- 支持展开 / 收起、重置、打印

### 3. 西域食志

- 青海、西藏、新疆、甘肃四个美食板块
- 每个板块带图片展示与省份跳转入口
- 点击可快速进入对应省份美食内容

### 4. 特产文创

- 青海、西藏、新疆、甘肃四地的特色物产与文创好物合集
- 每个省份分「特色物产」与「文创好物」两类，物品卡片带图片、简介与标签
- 左侧省份导航 + 省份速览卡片，支持 `#省份` 锚点直达
- 右下角浮动「返回顶部 / 返回首页」快捷按钮

### 5. 沿途天气

- 16 个途经地区实时天气与未来 7 天预报
- 展示温度、体感、湿度、风速、风向及降水概率
- 数据来自 [Open-Meteo](https://open-meteo.com/)，无需 API Key
- 左侧地区导航 + 一键刷新

### 6. 海拔变化

- 全程 26 个关键节点海拔折线图（基于 Chart.js 4.4.8）
- 海拔风险三级分级：安全（＜3000m）、注意（3000–4000m）、高反风险（＞4000m）
- 统计卡片展示最高 / 最低海拔与高反风险路段数
- 途经点详情列表，点击可高亮图表对应数据点
- 响应式布局，支持打印

<a id="architecture"></a>
## 技术架构

项目为无构建步骤的纯静态站点，页面间通过原生 HTML 链接组织，交互逻辑以原生 JavaScript 实现，数据以本地 JSON 文件集中管理：

- **页面层**：多页面 HTML（首页 + 6 个功能页），统一使用 `css/style.css`
- **交互层**：原生 JavaScript 模块，按页面职责拆分至 `js/` 目录
- **数据层**：`data/` 目录下的 JSON 文件（行程、清单、天气坐标、海拔节点）
- **外部依赖**：Chart.js 4.4.8（CDN）绘制海拔折线图；Open-Meteo 开放接口提供天气数据
- **部署**：GitHub Pages（支持静态分支与 GitHub Actions 两种方式）

<a id="structure"></a>
## 项目结构

```text
Qinghai_Tibet_Tourism/
├── index.html              # 首页（模块入口）
├── routebook.html          # 路书页面
├── checklist.html          # 物资清单页面
├── food.html               # 西域食志页面
├── specialty.html          # 特产文创页面
├── weather.html            # 沿途天气页面
├── elevation.html          # 海拔变化页面
├── serve.ps1               # Windows 本地预览脚本（无需 Node/Python）
├── css/
│   └── style.css           # 统一样式
├── js/
│   ├── routebook.js        # 路书交互逻辑
│   ├── checklist.js        # 清单交互 + 本地存储
│   ├── food.js             # 食志 / 特产省份导航 + 浮动按钮
│   ├── floatnav.js         # 通用「返回顶部 / 首页」浮动按钮
│   ├── weather.js          # 天气数据加载与展示
│   └── elevation.js        # 海拔折线图（Chart.js）
├── data/
│   ├── itinerary.json      # 行程数据
│   ├── checklist.json      # 清单数据
│   ├── weather-locations.json  # 天气地区坐标配置
│   └── elevation.json      # 海拔变化节点数据
└── .github/
    └── workflows/pages.yml # GitHub Pages 自动部署
```

<a id="requirements"></a>
## 环境要求

- 现代浏览器（Chrome / Edge / Firefox / Safari 等）
- 本地预览可选：Node.js、Python 3，或 Windows PowerShell（均非必需，任选其一即可）

<a id="quick-start"></a>
## 本地预览

项目无需构建，但**需要通过 HTTP 访问**（天气模块需加载 JSON 与外部 API，不能直接双击 HTML 打开）。

```bash
# Node.js
npx serve . -l 3000

# Python
python -m http.server 3000

# Windows PowerShell（无需安装 Node/Python）
powershell -ExecutionPolicy Bypass -File serve.ps1
```

然后访问 `http://localhost:3000`（或 `serve.ps1` 默认的 `8080` 端口）。

<a id="deploy"></a>
## 部署到 GitHub Pages

> **首次部署必须先启用 Pages**，否则 Actions 会报 `Get Pages site failed / Not Found`。

### 方式一：静态分支（最简单，推荐）

1. 打开 [仓库 Pages 设置](https://github.com/MiChuan/Qinghai_Tibet_Tourism/settings/pages)
2. **Build and deployment → Source** 选择 **Deploy from a branch**
3. **Branch** 选 `main`，**Folder** 选 `/ (root)`，保存
4. 等待 1–2 分钟，访问 **https://michuan.github.io/Qinghai_Tibet_Tourism/**

无需 GitHub Actions，静态文件可直接发布。

### 方式二：GitHub Actions

1. **先** 打开 [仓库 Pages 设置](https://github.com/MiChuan/Qinghai_Tibet_Tourism/settings/pages)
2. **Build and deployment → Source** 选择 **GitHub Actions**
3. 推送代码到 `main`，或在 **Actions** 页重新运行 **Deploy GitHub Pages** workflow

### 故障排查

| 报错 | 原因 | 处理 |
|------|------|------|
| `Get Pages site failed` / `Not Found` | 未在 Settings 启用 Pages | 按上面方式一或方式二先启用 |
| 页面 404 | 刚启用，还在构建 | 等 1–2 分钟后刷新 |
| Actions 成功但打不开 | Source 不是 GitHub Actions | Settings → Pages 改为 GitHub Actions |

<a id="data-maintenance"></a>
## 数据维护

- 修改行程：编辑 `data/itinerary.json`（同时可更新 `路书.txt` 作为备份）
- 修改清单：编辑 `data/checklist.json`
- 修改天气地区：编辑 `data/weather-locations.json`（调整名称、坐标、海拔、备注）
- 修改海拔节点：编辑 `data/elevation.json`（调整名称、海拔、天数、备注）
- 原始 HTML 清单备份：`青藏新疆大环线_旅行装备Checklist.html`

<a id="route-overview"></a>
## 路线概览

| 天数 | 路线 |
|------|------|
| Day 1 | 贵阳 → 西宁 |
| Day 2 | 西宁 → 青海湖 → 茶卡盐湖 → 格尔木 |
| Day 3 | 格尔木 → 拉萨 |
| Day 4 | 拉萨市区（博物馆、药王山、布达拉宫、大昭寺） |
| Day 5 | 拉萨 → 雅鲁藏布大峡谷 → 米林 |
| Day 6 | 米林 → 巴松措 → 羊湖 → 卡若拉冰川 → 日喀则 |
| Day 7 | 日喀则 → 珠峰大本营 |
| Day 8 | 珠峰 → 加乌拉山 → 纳木措 → 拉萨 |
| Day 9 | 拉萨 → 格尔木 |
| Day 10 | 格尔木 → 莫高窟 → 鸣沙山 → 玉门 |
| Day 11 | 玉门 → 乌鲁木齐 → 天山大峡谷 |
| Day 12 | 乌鲁木齐 → 赛里木湖 → 伊宁 |
| Day 13 | 伊宁 → 巴音布鲁克 → 乌鲁木齐 |
| Day 14 | 乌鲁木齐 → 兰州 |
| Day 15 | 兰州 → 贵阳 |

<a id="faq"></a>
## 常见问题

### 1. 页面 404 或无法访问

GitHub Pages 刚启用时仍在构建，请等待 1–2 分钟后刷新；若仍无法访问，请确认 Pages 部署源（Source）已正确选择。

### 2. 本地打开 HTML 天气模块不显示

天气模块依赖 JSON 与外部 API，必须通过 HTTP 访问（如 `npx serve`、`python -m http.server` 或 `serve.ps1`），不能直接双击 HTML 文件。

### 3. 天气数据加载失败

请检查网络连接；Open-Meteo 为免费开放接口，无需 API Key，如持续失败可稍后重试或点击"一键刷新"。

### 4. 物资清单勾选状态丢失

清单状态保存在浏览器 `localStorage` 中，请勿开启无痕模式或清除站点数据；更换浏览器或设备后状态不会同步。

### 5. Actions 部署成功但页面未更新

请确认仓库 Pages 设置中的 Source 已切换为 GitHub Actions，否则 workflow 产物不会生效。

<a id="open-source-statement--copyright"></a>
## 开源声明与版权归属

本项目基于 MIT License 开源发布（详见 [LICENSE](LICENSE)）。在保留原始署名与许可证声明的前提下，使用者可以自由复制、修改、分发、再发布，或用于个人学习与二次开发。

若将本项目代码用于课程设计、毕业设计展示或商业项目，建议保留原作者信息、仓库地址及许可说明，以尊重原始创作贡献。

<a id="notes"></a>
## 其他说明

- 项目所有静态资源与数据均托管于仓库内，外部依赖仅为 Chart.js CDN 与 Open-Meteo 接口。
- 天气与海拔数据用于行程参考，实际出行请以当地实时气象与交通信息为准。
- 路线与清单内容基于 15 天青藏新疆大环线规划整理，可根据个人行程直接编辑 JSON 调整。
