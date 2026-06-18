# 青藏新疆大环线 · 旅行助手

15 天青藏新疆大环线旅行规划网站，托管于 GitHub Pages，包含 **路书** 与 **物资准备清单** 两个模块。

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

## 项目结构

```
├── index.html          # 首页（模块入口）
├── routebook.html      # 路书页面
├── checklist.html      # 物资清单页面
├── css/style.css       # 统一样式
├── js/
│   ├── routebook.js    # 路书交互逻辑
│   └── checklist.js    # 清单交互 + 本地存储
├── data/
│   ├── itinerary.json  # 行程数据
│   └── checklist.json  # 清单数据
└── .github/workflows/pages.yml  # GitHub Pages 自动部署
```

## 本地预览

无需构建步骤，直接用浏览器打开或使用本地服务器：

```bash
# Python
python -m http.server 8080

# Node.js (npx)
npx serve .
```

然后访问 `http://localhost:8080`

## 部署到 GitHub Pages

### 方式一：GitHub Actions（推荐，已配置）

1. 将代码推送到 `main` 分支
2. 在仓库 **Settings → Pages** 中，Source 选择 **GitHub Actions**
3. 推送后 workflow 自动构建部署

### 方式二：静态分支

在 **Settings → Pages** 中，Source 选择 **Deploy from a branch**，Branch 选 `main`，Folder 选 `/ (root)`。

## 数据维护

- 修改行程：编辑 `data/itinerary.json`（同时可更新 `路书.txt` 作为备份）
- 修改清单：编辑 `data/checklist.json`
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
