# 青藏新疆大环线 · 旅行助手

15 天青藏新疆大环线旅行规划网站，托管于 GitHub Pages，包含 **路书**、**物资准备清单**、**西域食志**、**特产文创**、**沿途天气** 与 **海拔变化** 六个模块。

## 在线访问

部署完成后访问：**https://michuan.github.io/Qinghai_Tibet_Tourism/**

## 功能模块

### 1. 路书

- 15 天全程时间线概览
- 逐日详情：途经站点、当日说明、注意事项
- 外链：[圆周旅迹](https://www.pitravel.cn/plan/journey/4T2a3SawM-qVKh61gNO6ShmjabsRb0mm) · [高德地图路书](https://ditu.amap.com/roadbook/6a31d8397fb5715815718c6c)
- 支持 `#dayN` 锚点直达某一天

### 2. 物资准备清单

- 7 大类 64 项装备 Todo 清单（证件、衣物、高原防护、药品、电子设备、日用洗漱、食物补给）
- 勾选进度条与统计（总数 / 已准备 / 完成度 / 核心物品）
- 勾选状态保存在浏览器 `localStorage`，刷新不丢失
- 支持展开/收起、重置、打印

### 3. 西域食志

- 青海、西藏、新疆、甘肃四个美食板块
- 每个板块带图片展示与省份跳转入口
- 点击可快速进入对应省份美食内容

### 4. 特产文创

- 青海、西藏、新疆、甘肃四地的**特色物产**与**文创好物**合集
- 每个省份分「特色物产」与「文创好物」两类，物品卡片带图片、简介与标签
- 左侧省份导航 + 省份速览卡片，支持 `#省份` 锚点直达
- 右下角浮动「返回顶部 / 返回首页」快捷按钮

### 5. 沿途天气

- 16 个途经地区实时天气与未来 7 天预报
- 展示温度、体感、湿度、风速、风向及降水概率
- 数据来自 [Open-Meteo](https://open-meteo.com/)，无需 API Key
- 左侧地区导航 + 一键刷新

### 6. 海拔变化

- 全程 26 个关键节点海拔折线图（基于 Chart.js）
- 海拔风险三级分级：安全（＜3000m）、注意（3000–4000m）、高反风险（＞4000m）
- 统计卡片展示最高/最低海拔与高反风险路段数
- 途经点详情列表，点击可高亮图表对应数据点
- 响应式布局，支持打印

## 项目结构

```
├── index.html              # 首页（模块入口）
├── routebook.html          # 路书页面
├── checklist.html          # 物资清单页面
├── food.html               # 西域食志页面
├── specialty.html          # 特产文创页面
├── weather.html            # 沿途天气页面
├── elevation.html          # 海拔变化页面
├── serve.ps1               # Windows 本地预览脚本（无需 Node/Python）
├── css/style.css           # 统一样式
├── js/
│   ├── routebook.js        # 路书交互逻辑
│   ├── checklist.js        # 清单交互 + 本地存储
│   ├── food.js             # 食志/特产省份导航 + 浮动按钮
│   ├── floatnav.js         # 通用「返回顶部/首页」浮动按钮
│   ├── weather.js          # 天气数据加载与展示
│   └── elevation.js        # 海拔折线图（Chart.js）
├── data/
│   ├── itinerary.json      # 行程数据
│   ├── checklist.json      # 清单数据
│   ├── weather-locations.json  # 天气地区坐标配置
│   └── elevation.json      # 海拔变化节点数据
└── .github/workflows/pages.yml  # GitHub Pages 自动部署
```

## 本地预览

无需构建步骤，但**需要通过 HTTP 访问**（天气模块需加载 JSON 与外部 API，不能直接双击 HTML 打开）。

```bash
# Node.js
npx serve . -l 3000

# Python
python -m http.server 3000

# Windows PowerShell（无需安装 Node/Python）
powershell -ExecutionPolicy Bypass -File serve.ps1
```

然后访问 `http://localhost:3000`（或 `serve.ps1` 默认的 `8080` 端口）。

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

## 数据维护

- 修改行程：编辑 `data/itinerary.json`（同时可更新 `路书.txt` 作为备份）
- 修改清单：编辑 `data/checklist.json`
- 修改天气地区：编辑 `data/weather-locations.json`（调整名称、坐标、海拔、备注）
- 修改海拔节点：编辑 `data/elevation.json`（调整名称、海拔、天数、备注）
- 原始 HTML 清单备份：`青藏新疆大环线_旅行装备Checklist.html`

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

## License

See [LICENSE](LICENSE).
