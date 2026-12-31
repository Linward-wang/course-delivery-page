# 《新媒体技术应用》期末实操考核 · 个人交付页

## 一、目录结构

```
new-chat/
├── index.html              # 交付页（所有文字、预览图、下载链接都在这一个文件里）
├── README.md               # 本说明
└── assets/
    ├── screenshots/        # 过程截图 + 抽题凭条（JPG / PNG）
    ├── media/              # 在线预览用的图片 / 视频（主图 PNG、舞蹈 MP4）
    └── files/              # 下载用成品（DOCX / XLSX）
```

## 二、本地预览

- **方式 1**：直接双击 `index.html`，用浏览器打开。
- **方式 2（推荐，效果与线上一致）**：本目录打开终端运行 `npx serve .`，按提示打开本地地址。

## 三、要挂的成品清单（与页面一一对应）

### assets/screenshots/（过程截图 / 凭条）
| 文件名 | 对应位置 |
| --- | --- |
| ticket.png | 抽题凭条截图 |
| 3a-tool.png | 3A 生成工具界面截图（可见提示词与结果） |
| 8a-mmd.png | 8A MMD 工程界面截图（四件套配置与导出） |
| 11a-formula.png | 11A 公式编辑截图（SUMIF / 透视表，可选） |

### assets/media/（在线预览）
| 文件名 | 对应位置 |
| --- | --- |
| 3a-main.png | 3A 产品主图（≥1024×1024，JPG/PNG） |
| 8a-dance.mp4 | 8A 舞蹈视频（10–15 秒，标题/角色名含本人姓名两字） |

### assets/files/（下载成品）
| 文件名 | 对应位置 |
| --- | --- |
| 3a-prompt.docx | 3A 完整提示词原文（四段结构） |
| 3a-reason.docx | 3A 50 字选图理由 |
| 8a-material.docx | 8A 100 字素材选择说明 |
| 11a-data.xlsx | 11A Excel 原文件（保留公式、图表、条件格式） |
| 12a-plan.docx | 12A 活动策划简案 |
| 12a-brand.docx | 12A 100 字品牌关联点说明 |

> 文件下载时的显示名已按「班级-姓名-学号-题号-内容说明」写好，见 `index.html` 中各 `download` 属性。
> 提示词、选图理由、素材说明、品牌关联说明等文字成品，可先直接粘贴到页面对应浅色文本框内，文档同时放入 `files/` 供下载。

## 四、替换步骤

1. 把文件按上表放进对应文件夹，文件名保持一致（或改 `index.html` 里的 `src` 与 `download`）。
2. 核对封面姓名、学号、班级；把页面 `［ ］` 占位文字替换为真实内容。
3. 本地打开确认：图片/视频能预览，DOCX/XLSX 按钮能下载。

## 五、部署到公开平台（Vercel / GitHub Pages / Netlify）

### 方式 A：Vercel + GitHub（课堂常用）
1. 本目录初始化并推送 GitHub：

```powershell
git init
git add .
git commit -m "期末考核交付页"
git branch -M main
git remote add origin https://github.com/<你的账号>/<仓库名>.git
git push -u origin main
```

2. https://vercel.com → Add New → Project → 选中仓库 → 框架预设 Other → Deploy。
3. 得到 `https://<项目名>.vercel.app` 公开链接。

### 方式 B：Vercel CLI
```powershell
npm install -g vercel
vercel login
vercel --prod
```

### 方式 C：Netlify Drop（无需 Git）
打开 https://app.netlify.com/drop ，把本目录文件夹直接拖入，即生成公开链接。

### 更新内容
替换物料后重新提交：Git 方式 `git push` 自动重新部署；CLI 方式再跑一次 `vercel --prod`；Netlify 重新拖入文件夹即可。

## 六、提交前检查

- [ ] 凭条、过程截图全部正常显示，无占位块
- [ ] 主图、视频可在线预览；所有 DOCX/XLSX 可一键下载
- [ ] 文字成品已粘贴到页面，无 `［ ］` 残留
- [ ] 公开链接在无痕浏览器可访问
