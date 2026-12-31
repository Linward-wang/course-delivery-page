# 《新媒体技术应用》期末实操考核・个人交付页

## 线上地址（GitHub Pages，已公开可访问）

[https://linward-wang.github.io/course-delivery-page/](https://linward-wang.github.io/course-delivery-page/)



* 源码仓库：[https://github.com/Linward-wang/course-delivery-page](https://github.com/Linward-wang/course-delivery-page)

* 平台：GitHub Pages（题目允许 Vercel / GitHub Pages / Netlify 任一）；如需改用 Vercel，见文末备选步骤。

## 一、目录结构



```
new-chat/
├── index.html              # 交付页（文字、预览图、下载链接都在这一个文件里）
├── README.md
└── assets/
    ├── screenshots/        # 过程截图 + 抽题凭条（JPG / PNG）
    ├── media/              # 在线预览图 / 视频（主图 PNG、舞蹈 MP4）
    └── files/              # 下载成品（DOCX / XLSX）
```

## 二、已挂网成品（线上可预览 / 下载）



| 文件                          | 位置                            | 状态                                  |
| --------------------------- | ----------------------------- | ----------------------------------- |
| screenshots/ticket.png      | 抽题凭条截图                        | ✅ 已挂网                               |
| screenshots/3a-tool.png     | 3A 即梦工具界面截图（提示词 + 结果）         | ✅ 已挂网                               |
| media/3a-main.png           | 3A 产品主图（2048×2048）            | ✅ 已挂网                               |
| files/3a-reason.docx         | 3A 50 字选图理由                  | ✅ 已挂网                               |
| files/3a-prompt.docx         | 3A 完整提示词原文（四段结构）          | ✅ 已挂网                               |
| screenshots/11a-formula.png | 11A 公式编辑截图（=C3\*D3）           | ✅ 已挂网                               |
| files/11a-data.xlsx         | 11A Excel 原文件（公式 / 图表 / 条件格式） | ✅ 已挂网                               |
| files/8a-material.docx      | 8A 100 字素材选择说明（含来源链接）        | ✅ 已挂网                               |
| screenshots/8a-mmd.png      | 8A MMD 工程界面截图（四件套配置）          | ✅ 已挂网                               |
| media/8a-dance.mp4          | 8A 舞蹈视频                       | ✅ 已挂网（⚠ 时长 23 秒，题目要求 10–15 秒，需自行剪辑） |
| files/12a-plan.docx         | 12A 活动策划简案                    | ✅ 已挂网                               |

## 三、待你自行补充的占位位

把对应文件放进 `assets/` 对应文件夹，并在 `index.html` 里登记文件名即可；页面占位块会自动替换。



| 待补文件                   | 对应位置                    | 命名规则                        |
| ---------------------- | ----------------------- | --------------------------- |
| files/12a-brand.docx   | 12A 100 字品牌关联点说明        | 班级 - 姓名 - 学号 - 12A - 品牌关联说明 |

> 提示词、理由、说明等文字成品，可先直接粘贴到页面对应浅色文本框内，文档同时放入 
>
> `files/`
>
>  供下载。

## 四、本地预览



* 双击 `index.html` 用浏览器打开；或本目录运行 `npx serve .`。

## 五、更新上线（改完物料后）

GitHub Pages 跟随仓库 `main` 分支自动重建：



```
git add .
git commit -m "补充成品"
git push
```

推送后等待约 1 分钟，刷新线上链接即可看到更新。

## 六、备选：改用 Vercel 部署



1. 打开 [https://vercel.com](https://vercel.com) → 用 GitHub 账号登录 → **Add New → Project**。

2. 选择仓库 `course-delivery-page`，框架预设 **Other**，输出目录默认根目录，点 **Deploy**。

3. 得到 `https://course-delivery-page.vercel.app` 一类公开链接，替换超星提交地址即可。

## 七、提交前自查



* [ ] 过程截图全部挂网，无占位块（凭条、MMD 截图已挂网）

* [ ] 主图、视频可在线预览；DOCX/XLSX 可一键下载

* [ ] 视频时长 10–15 秒，标题或角色名含本人姓名两字

* [ ] 文字成品已粘贴，无 `［ ］` 残留

* [ ] 无痕浏览器打开线上链接正常