# 三维模型展厅

一组用 WorkBuddy 制作的三维模型，全部为**自包含的单文件 HTML**（three.js 已内联，不依赖任何外部资源）。下载后双击即可在浏览器中打开，无需服务器、无需构建。

在线展厅：<https://lizhiyuan198.github.io/3d-models/>

## 目录

```
index.html            展厅首页（GitHub Pages 入口）
models/               模型文件
thumbs/               展厅缩略图
.nojekyll             关闭 Jekyll 处理，保证文件原样发布
```

## 模型清单

| 文件 | 说明 | 大小 |
|---|---|---|
| `models/hkue-campus-3d-panorama.html` | 海口经济学院 · 3D 全景校园，54 个全景场景漫游 | 31.0 MB |
| `models/hkue-block-campus-3d.html` | 海口经济学院 · 方块校园 3D（体素风格） | 0.7 MB |
| `models/dongyuan-canteen-f1-space.html` | 东苑食堂一层 · 3D 空间模型，23 档口 / 551 座位 | 1.7 MB |
| `models/dongyuan-canteen-f1-designer.html` | 东苑食堂一层 · 三维设计器（可编辑布局） | 2.4 MB |
| `models/dongyuan-canteen-3d-model.html` | 东苑食堂 · 整栋三维模型 | 1.9 MB |
| `models/dongyuan-canteen-f1-model.html` | 东苑食堂一层 · 三维模型 | 0.8 MB |
| `models/dongyuan-canteen-f1-3d.html` | 东苑食堂一层 · 3D | 0.9 MB |
| `models/dongyuan-canteen-f1-3d-model.html` | 东苑食堂一层 · 3D 模型（早期轻量版） | 0.7 MB |
| `models/tiananmen-gate.html` | 天安门城楼 · 单文件版，约 18 万顶点 | 7.8 MB |
| `models/nanyang-street-3d.html` | 南阳街 · 三维模型，南侧 23 间 / 北侧 24 间共 14 栋三层骑楼，招牌门牌全部建模 | 6.9 MB |
| `models/dongyuan-canteen-step-top.png` | 东苑食堂 · chili3d STEP 俯视渲染图（PNG，非交互） | 112 KB |
| `models/house-plan-designer-doc.html` | house-plan-designer 说明文档页（配套资料，非模型） | 23 KB |

## 使用方式

- **在线看**：打开展厅首页，点击卡片。
- **本地看**：下载 `models/` 下的任意 `.html`，双击用 Chrome / Edge 打开。
- **嵌入**：单个文件可直接用 `<iframe src="models/xxx.html">` 引入，或直接把文件当作静态资源部署到任意静态服务器。

## 说明

- 文件名使用了英文短横线命名，便于 URL 引用；原始中文名见上表说明列。
- `house-plan-designer-doc.html` 原本名为 `index.html`，为避免与 Pages 首页冲突已改名；该页引用了第三方仓库 `github.com/ZWD11/house-plan-designer`。
- 模型体积较大（最大 31 MB），首次加载需要几秒，属正常现象。
